# Cancellation and Thread Safety

Pathfinding is synchronous, but long-running searches support cooperative cancellation and safe concurrent use under
defined provider conditions.

## Cooperative cancellation

Pass a `CancellationToken` to `FindPath`:

```csharp
using CancellationTokenSource cancellationSource = new();

Path path = pathFinder.FindPath(
    startNodeId,
    destinationNodeId,
    cancellationSource.Token);
```

Cancellation can be requested from another thread, a timeout, a user action, or any other owner of the token source:

```csharp
using CancellationTokenSource cancellationSource = new(
    TimeSpan.FromSeconds(5));

try
{
    Path path = pathFinder.FindPath(
        startNodeId,
        destinationNodeId,
        cancellationSource.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("The search was cancelled.");
}
```

The token is checked before provider work begins and repeatedly while the graph is explored. Cancellation is not a
failed path result and therefore does not return `Path.Empty`; it raises `OperationCanceledException`.

`FindPath` is intentionally synchronous. Callers that need asynchronous scheduling may run it using the execution
model appropriate to their application, while retaining the cancellation token.

## `PathFinder` state

A `PathFinder` stores references to its node map and optional heuristic and tie-breaker providers. Mutable state used
by an individual search is created inside that `FindPath` invocation and is not shared with other searches.

Consequently, the same `PathFinder` instance can be used concurrently when all configured providers are safe for
concurrent use.

## Provider responsibility

Thread safety of the complete operation depends on:

- `INodeMap.ContainsNode`;
- `INodeMap.GetConnections`, including deferred enumeration;
- `IHeuristicProvider.GetHeuristic`;
- `ITieBreakerProvider.BreakTie`;
- any storage those methods access.

If a provider uses mutable collections, it must synchronize them or expose a stable read-only snapshot. AStar.net does
not lock provider objects because it cannot know their ownership or synchronization requirements.

## Immutable results

`Path` and its step collection are immutable. Once returned, the same result can be read by multiple callers without
additional synchronization.
