# Cancellation and Thread Safety

Pathfinding is synchronous, but long-running searches can be canceled cooperatively. A `PathFinder` can also serve
concurrent callers when its providers support concurrent access.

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
    Console.WriteLine("The search was canceled.");
}
```

The token is checked before provider work begins and repeatedly while the graph is explored. Cancellation is not a
failed path result and therefore does not return `Path.Empty`; it raises `OperationCanceledException`.

`FindPath` is intentionally synchronous. Callers that need asynchronous scheduling may run it using the execution
model appropriate to their application, while retaining the cancellation token.

## `PathFinder` state

A `PathFinder` retains the map and optional providers supplied to its constructor, but it does not retain mutable
search data. Dictionaries, queues, and other search state are created inside each `FindPath` call and discarded when
that call ends.

The same `PathFinder` instance can therefore be reused sequentially without carrying data from one search into the
next. It can also be used concurrently when all configured providers are safe for concurrent use.

## Provider responsibility

Thread safety of the complete operation depends on:

- `INodeMap.ContainsNode`;
- `INodeMap.GetConnections`, including deferred enumeration;
- `IHeuristicProvider.GetHeuristic`;
- `ITieBreakerProvider.BreakTie`;
- any storage those methods access.

Synchronizing individual method calls is not sufficient if the observable graph can change between calls in the same
search. Observable topology, connections, and costs must remain stable throughout each `FindPath` execution, including
enumeration. Changing the observable map during the current A* search is unsupported and may produce invalid or
nonoptimal results. Procedural generation is supported, and maps may change between searches.

For the same node pair, the heuristic must return the same `double` value throughout each search. Estimates may be
cached and reused; the number and order of heuristic calls are not contractual. See [Heuristics](Heuristics).

Coordinate mutations with all active searches or expose a stable read-only snapshot for each search. AStar.net does
not lock provider objects because it cannot know their ownership or synchronization requirements.

## Immutable results

`Path` and its step collection are immutable. Once returned, the same result can be read by multiple callers without
additional synchronization.
