---
name: parallelism
description: Use when writing or reviewing C# that runs per-item work concurrently, such as Parallel.ForEachAsync, Task.WhenAll over a collection, or a batch of downstream calls.
---

# Bounded parallelism

Owns concurrency bounds, cancellation and outcome collection for independent per-item work.

```csharp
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
```

Five is an example budget, not a default.

## Choose and size the bound

- Run independent per-item I/O over a data-sized collection with `Parallel.ForEachAsync` and an explicit positive `MaxDegreeOfParallelism` chosen from downstream capacity and observed latency, its reason beside the value. Count simultaneous batches, workers and replicas, and respect any global quota or requests-per-second limit separately from the per-loop bound.
- Run sequentially when items depend on earlier ones, side effects must happen in order or the downstream takes one request at a time, stating that constraint beside the loop. Cheap work with measured negligible I/O may also stay sequential.
- Give each iteration its own resources, never a shared non-thread-safe collaborator.
- Use `Task.WhenAll` only for a small fixed set of independent operations whose combined demand fits the downstream budget. Await asynchronous I/O directly, not through `Task.Run`.

## Preserve cancellation and outcomes

- Build fresh `ParallelOptions` per call with the caller's `CancellationToken`. Pass the body's token to every awaited operation that accepts one, including waits and retries, since the loop can cancel it independently of the caller.
- Use `Interlocked` for shared counters and concurrent collections or independently owned slots for results. After the loop, order results by a stable key or input position, with a tie-breaker when keys repeat.
- In a best-effort batch, handle unsuccessful responses and item exceptions inside the body, keeping the item's identity, so one failure keeps the other outcomes; catch broadly only at that boundary. Let `OperationCanceledException` propagate when the body token is cancelled; a request timeout throws the same type without cancelling it and is an item failure. Where the operation needs atomic success, keep that failure contract.

## Prove the volume and the limit

- Estimate production run time from waves (item count over degree), downstream latency, retries and overhead, against the host's execution budget and request timeouts. Where Azure Functions is used, check the configured invocation and activity limits and hosting plan; a Durable activity timeout is a failure. Chunk or checkpoint when safe concurrency can't fit the budget.
- Where the bound protects capacity or completion time, test the real batch entry point with more items than the limit against a controlled asynchronous downstream that counts in-flight calls and holds the first wave until the limit is reached. Assert the peak equals the limit across later waves, with signals and a bounded test timeout rather than sleeps or an all-items barrier. Also prove that item failures and request timeouts keep the other outcomes, caller cancellation reaches active work, and order is stable with repeated keys. The test shape follows `testing`.

## Check

Check that the bound is explicit with its reason, the body token reaches every awaited call, and results are ordered by a stable key.
