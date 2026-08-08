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

An optional `ITieBreakerProvider` can prioritize two candidate nodes when their A* scores are equal and choose between
different parents that reach the same node at equal cost. `PathFinder` retains control of score and path-cost
comparisons, so the provider cannot make a more expensive candidate or route take precedence.

```csharp
PathFinder pathFinder = new(
    nodeMap: map,
    heuristicProvider: heuristic,
    tieBreakerProvider: tieBreaker);
```

`BreakTie` follows the normal comparison convention: a negative result prefers the left candidate, zero expresses no
preference, and a positive result prefers the right candidate. Implementations must remain stable and provide a
consistent ordering throughout a search. When tie-breaking is enabled, the search also completes the equal-score
plateau that contains the destination so equal-cost parent alternatives can still be considered.

`TieBreakerMath.SquaredLineDeviation2D` and `SquaredLineDeviation3D` provide allocation-free geometric scores for
providers that prefer candidates closest to the line between the search endpoints. The methods return squared
cross-product magnitudes: lower values are closer to the line, and no square root or normalization is required when
comparing candidates from the same search.

## Reusing a pathfinder

`PathFinder` stores its providers but keeps mutable search state inside each invocation. Reuse an instance for
multiple searches over the same providers instead of recreating it for every call.

The class does not cache graph nodes, connections, or previous results. Changes made to a provider between searches
are therefore visible to later calls, although providers must remain stable during an individual search.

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
