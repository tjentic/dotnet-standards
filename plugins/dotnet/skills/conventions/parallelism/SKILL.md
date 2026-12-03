---
name: parallelism
description: Use when writing or reviewing C# that runs per-item work concurrently, such as Parallel.ForEachAsync, Task.WhenAll over a collection, or a batch of downstream calls.
---

# Bounded parallelism

Owns concurrency bounds, cancellation and outcome collection for independent per-item work.

Covers concurrency bounds, cancellation and outcome collection for independent per-item work.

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

## Choose and size the bound

- Independent per-item I/O over a collection whose size comes from data uses `Parallel.ForEachAsync` with an explicit positive `MaxDegreeOfParallelism`, chosen from downstream capacity and observed latency, with the reason beside the value. Count simultaneous batches, workers and replicas: a per-loop bound is neither a global service quota nor a requests-per-second limiter, so respect those separately when the downstream requires them.
- Run sequentially when items depend on earlier ones, side effects must happen in order, or the downstream requires one request at a time, stating that constraint beside the loop. Cheap work with measured negligible I/O may also stay sequential. Give each iteration its own resources rather than sharing a non-thread-safe collaborator.
- Use `Task.WhenAll` only for a small fixed set of independent operations whose combined demand fits the downstream budget; it joins tasks and supplies no throttle, so data-sized input uses the bounded loop. Await asynchronous I/O directly, not through `Task.Run`.

## Preserve cancellation and outcomes

- Build `ParallelOptions` per call with the caller's `CancellationToken`, as fresh options rather than shared static ones. Pass the body's token (not an outer one) to every awaited operation that accepts one, including waits and retries, because the loop can cancel that token independently of the caller.
- Use `Interlocked` for shared counters, and concurrent collections or independently owned slots for results (an ordinary `List<T>` takes no concurrent appends). After awaiting the loop, order reported results by a stable key or the original input position, with a tie-breaker when keys repeat, not by completion order.
- For a best-effort batch, handle unsuccessful responses and item exceptions inside the body and keep the item's identity, so one failure doesn't discard the successes. A broad catch belongs only at that isolation boundary. Let `OperationCanceledException` propagate when the body token is cancelled; an independent request timeout throws the same type without cancelling that token and is an item failure. If the operation needs atomic success, keep that failure contract instead of converting it to partial success.

## Review the volume and prove the limit

- Ask how long the work takes at production volume: estimate the waves from item count and degree, add downstream latency, retries and overhead, and compare with the host's execution budget and request timeouts. Where Azure Functions is used, check the configured invocation and activity limits and the hosting plan rather than assuming a default; a Durable activity timeout is a failure. Chunk or checkpoint the work when safe concurrency can't fit the budget.
- Where the bound protects capacity or completion time, test the real batch entry point with more items than the limit. Use a controlled asynchronous downstream that counts in-flight calls and holds the first wave until the limit is reached, and assert that the peak equals the limit and never exceeds it across later waves, using signals and a bounded test timeout, not sleeps or a barrier waiting for every item. Also prove that item failures and request timeouts keep the other outcomes, that caller cancellation reaches active work, and that reported order is stable with repeated keys. The test shape follows `testing`.

## Check

Check that the bound is explicit with its reason, the body token reaches every awaited call, and results are ordered by a stable key.
