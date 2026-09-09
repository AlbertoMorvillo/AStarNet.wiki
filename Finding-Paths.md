# Finding Paths

`PathFinder` performs one least-cost A* search per `FindPath` call.

## Create a pathfinder

```csharp
INodeMap map = new MyNodeMap();
PathFinder pathFinder = new(nodeMap: map);
```

Supply an optional heuristic when the graph has a suitable estimate:

```csharp
PathFinder pathFinder = new(
    nodeMap: map,
    heuristicProvider: heuristic);
```

The configured providers are exposed by the read-only `NodeMap`, `HeuristicProvider`, and `TieBreakerProvider`
properties. The latter two are `null` when their optional behaviors were not configured.

## Search

```csharp
Path path = pathFinder.FindPath(
    startNodeId: 10,
    destinationNodeId: 25);
```

The result is:

- a non-empty `Path` when the destination is reached;
- the shared `Path.Empty` instance when no route exists.

If start and destination identify the same existing node, the result contains one step and has a total cost of zero.

## Least-cost behavior

AStar.net minimizes the sum of connection costs, not the number of nodes. A longer route may therefore be selected
when its total traversal cost is lower.

With every heuristic estimate set to zero, the search has Dijkstra's optimality behavior. With a custom heuristic, the
result is guaranteed to be optimal when that heuristic is admissible for the graph.

## Tie-breaking

An optional `ITieBreakerProvider` chooses between candidates that are equal under the main A* cost rules. It can
resolve equal-score queue entries and equal-cost parent alternatives, but it cannot give priority to a more expensive
route.

```csharp
PathFinder pathFinder = new(
    nodeMap: map,
    heuristicProvider: heuristic,
    tieBreakerProvider: tieBreaker);
```

> **Main article:** [Tie-Breaking](Tie-Breaking)

The dedicated guide covers the complete provider contract, a working implementation, the built-in 2D and 3D
line-deviation helpers, and the performance implications of enabling this behavior.

## Reusing a pathfinder

`PathFinder` retains the map and optional providers supplied to its constructor. It does not retain anything from
completed searches.

The pathfinder does not retain nodes, connections, search state, or results between calls, so the same instance can be
reused for any number of searches. Changes made to class-based providers between calls are visible to subsequent
searches. All providers must remain stable while an individual `FindPath` call is running.

This includes observable map topology, connections, and costs, even when generated on demand, and the `double`
estimate returned for each node pair. Heuristic estimates may be cached within a call; call count and order are not
contractual. See [Node Maps](Node-Maps) and [Heuristics](Heuristics) for the complete requirements.

## Cancellation

Pass a `CancellationToken` when the caller may need to stop a long search:

```csharp
Path path = pathFinder.FindPath(
    startNodeId,
    destinationNodeId,
    cancellationToken);
```

Cancellation is cooperative and raises `OperationCanceledException`. See
[Cancellation and Thread Safety](Cancellation-and-Thread-Safety).

## Failures

Invalid endpoint identifiers, invalid provider values, numeric overflow, cancellation, and provider exceptions are
reported rather than converted into `Path.Empty`. See [Error Handling and Validation](Error-Handling-and-Validation).
