---
name: parallelism
description: Use when writing or reviewing C# that runs per-item work concurrently, such as Parallel.ForEachAsync, Task.WhenAll over a collection, or a batch of downstream calls.
---

# Bounded parallelism

Owns concurrency bounds, cancellation and outcome collection for independent per-item work.

```csharp
public static async Task<DownloadSummary> DownloadFilesAsync(
    HttpClient httpClient, IReadOnlyList<int> fileIds, CancellationToken ct)
{
    var downloaded = 0;
    var failures = new ConcurrentBag<DownloadFailure>();
    var parallelOptions = new ParallelOptions
    {
        // The file server allows five concurrent downloads per client.
        MaxDegreeOfParallelism = 5,
        CancellationToken = ct
    };

    await Parallel.ForEachAsync(fileIds, parallelOptions, async (fileId, token) =>
    {
        try
        {
            using var response = await httpClient.GetAsync($"files/{fileId}", token).ConfigureAwait(false);
            if (response.IsSuccessStatusCode)
                Interlocked.Increment(ref downloaded);
            else
                failures.Add(new DownloadFailure(fileId, $"Download returned {(int)response.StatusCode}."));
        }
        catch (Exception exception) when (exception is not OperationCanceledException || !token.IsCancellationRequested)
        {
            failures.Add(new DownloadFailure(fileId, exception.Message));
        }
    }).ConfigureAwait(false);

    return new DownloadSummary(downloaded, failures
        .OrderBy(failure => failure.FileId)
        .ThenBy(failure => failure.Message, StringComparer.Ordinal)
        .ToList());
}
```

This best-effort batch records an outcome for each file, and cancellation still aborts the operation. Five is an example downstream budget, not a default.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:parallelism`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/parallelism/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Choose and size the bound

- Independent per-item I/O over a collection whose size comes from data uses bounded concurrency: `Parallel.ForEachAsync` with an explicit positive `MaxDegreeOfParallelism`. Choose the degree from downstream capacity and observed latency, and write the reason beside the value. Count simultaneous batches, workers and replicas, because a per-loop bound is neither a global service quota nor a requests-per-second limiter; respect those separately when the downstream requires them. Why: data growth must not turn one invocation into unlimited in-flight I/O. Source: Microsoft [`Parallel.ForEachAsync`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.foreachasync), [`MaxDegreeOfParallelism`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.paralleloptions.maxdegreeofparallelism).
- Run sequentially when items depend on earlier ones, side effects must happen in order, or the downstream requires one request at a time, and state that constraint beside the loop. Cheap work with measured negligible I/O may also stay sequential. Don't parallelize access to a shared non-thread-safe collaborator; give each iteration its own resources. Why: concurrency is useful only when the work is independent and its cost justifies it. Source: Microsoft [pitfalls in data and task parallelism](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-in-data-and-task-parallelism).
- Don't use an unbounded `Task.WhenAll(items.Select(...))` for data-sized input. `Task.WhenAll` is fine for a small fixed set of independent operations whose combined demand fits the downstream budget; it joins tasks and supplies no throttle. Await asynchronous I/O directly, not through `Task.Run`. Why: awaiting completion does not constrain how much work was started. Source: Microsoft [`Task.WhenAll`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.whenall), [async scenarios](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios).

### Preserve cancellation and outcomes

- Build `ParallelOptions` per call with the caller's `CancellationToken`. Pass the body's token to every awaited operation that accepts one, including waits and retries, because the loop can cancel that token independently of the caller. Never share static options, and never discard the body token for an outer one. Why: cancellation must stop active work as well as further scheduling. Source: Microsoft [`Parallel.ForEachAsync`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.foreachasync), [its implementation](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Threading.Tasks.Parallel/src/System/Threading/Tasks/Parallel.ForEachAsync.cs).
- Use `Interlocked` for shared counters, and concurrent collections or independently owned slots for results. After awaiting the loop, order reported results by a stable key or the original input position, with a tie-breaker when keys repeat. Never append concurrently to an ordinary `List<T>` or rely on completion order. Why: correct counts and repeatable reports must survive scheduling differences. Source: Microsoft [thread-safe collections](https://learn.microsoft.com/en-us/dotnet/standard/collections/thread-safe/), [`Interlocked`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.interlocked).
- For a best-effort batch, handle unsuccessful responses and item exceptions inside the body and keep the item's identity, so one failure doesn't discard the successes. A broad catch belongs only at that isolation boundary. Let `OperationCanceledException` propagate when the body token is cancelled; an independent request timeout throws the same type without cancelling that token and is an item failure. If the operation needs atomic success, keep that failure contract instead of converting it to partial success. Why: item rejection and cancellation have different meanings. Source: Microsoft [`Task.WhenAll`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.whenall), [task cancellation](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-cancellation), [`HttpClient.PostAsync` exceptions](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.postasync#exceptions).

### Review the volume and prove the limit

- Ask how long the work takes at production volume. Estimate the waves from item count and degree, add downstream latency, retries and overhead, and compare with the host's execution budget and request timeouts. Where Azure Functions is used, check the configured invocation and activity limits and the hosting plan rather than assuming a default; a Durable activity timeout is a failure. Chunk or checkpoint the work when safe concurrency can't fit the budget. Why: bounded work can still exceed its host's lifetime. Source: Microsoft [Functions timeouts](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale#timeout), [Durable performance](https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions-perf-and-scale#function-timeouts).
- Where the bound protects capacity or completion time, test the real batch entry point with more items than the limit. Use a controlled asynchronous downstream that counts in-flight calls and holds the first wave until the limit is reached, and assert that the peak equals the limit and never exceeds it across later waves. Use signals and a bounded test timeout, not sleeps or a barrier waiting for every item. Also prove that item failures and request timeouts keep the other outcomes, that caller cancellation reaches active work, and that reported order is stable with repeated keys. The test shape follows `testing`. Why: a test that merely inspects the configured number proves no execution bound.

## Check

For per-item concurrent work, check that the bound is explicit with its reason, that the body token reaches every awaited call, and that results are ordered by a stable key.
