# Error Handling and Validation

AStar.net distinguishes an unreachable destination from invalid input, invalid provider output, cancellation, and
provider failures.

## Unreachable destination

When both endpoint identifiers exist but no route connects them, `FindPath` returns:

```csharp
Path.Empty
```

This is a normal search result, not an exception.

## Endpoint validation

`FindPath` requires the start and destination node identifiers to exist in the configured map. A missing endpoint
causes `KeyNotFoundException`.

```csharp
try
{
    Path path = pathFinder.FindPath(startNodeId, destinationNodeId);
}
catch (KeyNotFoundException exception)
{
    Console.WriteLine(exception.Message);
}
```

## Connection validation

`PathConnection` rejects negative, infinite, and `NaN` costs when constructed:

```csharp
PathConnection connection = new(destinationNodeId: 2, cost: 1.5);
```

If accumulating individually valid costs produces infinity, `FindPath` throws `InvalidOperationException`.

When `GetConnections` is asked for a node and returns `null`, the library treats that result as an invalid node and
throws `InvalidOperationException`. Existing nodes without outgoing edges must return an empty sequence instead.

## Heuristic validation

A heuristic estimate must be finite and non-negative. Invalid values cause `InvalidOperationException`.

Estimates are validated before use and may be reused during the search. AStar.net does not check whether repeated
calls would return the same value; this is the provider's responsibility. See [Heuristics](Heuristics) for the full
contract. Calculated search scores must also remain finite.

The library cannot validate whether an estimate is admissible for a particular graph. An overestimating heuristic may
remove the optimality guarantee without violating the numeric contract.

## Numeric helper validation

`HeuristicMath` and `TieBreakerMath` reject non-finite arguments with `ArgumentOutOfRangeException`. They raise
`OverflowException` when finite inputs produce a result that cannot be represented as a finite `double`.

## Cancellation

A canceled token causes `OperationCanceledException`. Handle it separately from an unreachable destination:

```csharp
try
{
    Path path = pathFinder.FindPath(
        startNodeId,
        destinationNodeId,
        cancellationToken);
}
catch (OperationCanceledException)
{
    // The caller requested cancellation.
}
```

## Provider exceptions

Exceptions thrown by node maps, heuristic providers, or tie-breaker providers propagate to the caller. AStar.net does
not replace provider exceptions with `Path.Empty`, because doing so would make invalid data indistinguishable from a
valid graph with no route.

## Path construction

The public Path constructor checks incoming costs while calculating accumulated costs. Null input throws
`ArgumentNullException`; invalid costs or a nonzero first cost throw `ArgumentException`; an overflowing total throws
`InvalidOperationException`. It does not check connections against a map. See [Paths and Steps](Paths-and-Steps).

## Path concatenation

`Path.Concat` may throw:

- `ArgumentNullException` when the supplied collection or one of its paths is `null`;
- `ArgumentException` when consecutive non-empty paths do not share a boundary node;
- `InvalidOperationException` when the combined accumulated cost is not finite.

## Validation boundary

The library validates conditions it can determine reliably: endpoint existence, numeric invariants, null connection
sequences encountered during traversal, path structure, and cancellation.

The provider must return a consistent graph, keep it stable during searches, and choose a heuristic suited to its costs.
