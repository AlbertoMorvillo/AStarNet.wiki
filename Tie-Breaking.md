# Tie-Breaking

A* can encounter several candidates that are equally valid according to its main cost rules. A tie-breaker lets an
application express a consistent preference between those candidates without taking control of the search algorithm.

Tie-breaking is optional. When no `ITieBreakerProvider` is supplied, `PathFinder` does not apply an explicit secondary
ordering.

## Why use a tie-breaker?

Different paths can have the same total cost while following visibly different shapes. A tie-breaker gives the
application control over these otherwise equivalent alternatives. For example, it can:

- favor candidates closer to the direct line between the start and destination, producing straighter-looking paths;
- apply a stable secondary order when several candidates have equal A* scores;
- express a domain-specific preference that matters only when the normal cost rules cannot distinguish candidates.

These preferences apply only to genuine ties. They do not make a more expensive route cheaper and do not guarantee a
perfect geometric line when the graph, obstacles, or available connections do not allow one.

## When a tie occurs

`PathFinder` calls `ITieBreakerProvider.BreakTie` in two situations:

1. two queued nodes have the same A* score;
2. two routes reach the same node with the same accumulated cost but through different parent nodes.

The pathfinder always compares A* scores and path costs first. A tie-breaker cannot make a more expensive route take
priority, so it does not change the least-cost criterion of the search.

## Provider contract

```csharp
using AStarNet.TieBreakers;

public sealed class ExampleTieBreaker : ITieBreakerProvider
{
    public int BreakTie(
        int startNodeId,
        int destinationNodeId,
        int leftCandidateNodeId,
        int rightCandidateNodeId)
    {
        // Return a negative value to prefer left, zero for no preference,
        // or a positive value to prefer right.
        return leftCandidateNodeId.CompareTo(rightCandidateNodeId);
    }
}
```

The result follows the same convention as `IComparer<T>`:

| Result | Meaning |
| --- | --- |
| Negative | Prefer the left candidate. |
| Zero | Express no preference. |
| Positive | Prefer the right candidate. |

For the duration of a search, the comparison must remain stable, antisymmetric, and transitive. In practical terms,
the same pair of candidates must not change order halfway through a call, and comparisons must not contradict one
another.

Pass the provider to the `PathFinder` constructor:

```csharp
PathFinder pathFinder = new(
    nodeMap: map,
    heuristicProvider: heuristic,
    tieBreakerProvider: tieBreaker);
```

The provider is fixed for the lifetime of that `PathFinder` instance, as are the map and heuristic provider.

## Preferring a direct line

`TieBreakerMath` supplies allocation-free helpers for comparing how far candidates deviate from the straight line
between the search endpoints:

- `SquaredLineDeviation2D` for two-dimensional coordinates;
- `SquaredLineDeviation3D` for three-dimensional coordinates.

Both methods return a squared score. When candidates are compared against the same start and destination, a lower
score means that the candidate is closer to the line. Squared values are sufficient for comparison, so the helpers do
not need a square root.

```csharp
using System.Collections.Generic;
using AStarNet.TieBreakers;

public sealed class LineTieBreaker : ITieBreakerProvider
{
    private readonly IReadOnlyDictionary<int, (double X, double Y)> _positions;

    public LineTieBreaker(IReadOnlyDictionary<int, (double X, double Y)> positions)
    {
        this._positions = positions;
    }

    public int BreakTie(
        int startNodeId,
        int destinationNodeId,
        int leftCandidateNodeId,
        int rightCandidateNodeId)
    {
        (double startX, double startY) = this._positions[startNodeId];
        (double destinationX, double destinationY) = this._positions[destinationNodeId];
        (double leftX, double leftY) = this._positions[leftCandidateNodeId];
        (double rightX, double rightY) = this._positions[rightCandidateNodeId];

        double leftScore = TieBreakerMath.SquaredLineDeviation2D(
            startX,
            startY,
            destinationX,
            destinationY,
            leftX,
            leftY);
        double rightScore = TieBreakerMath.SquaredLineDeviation2D(
            startX,
            startY,
            destinationX,
            destinationY,
            rightX,
            rightY);

        return leftScore.CompareTo(rightScore);
    }
}
```

This preference encourages straighter-looking results when the graph offers equal alternatives. It does not guarantee
a rasterized straight line: available connections, obstacles, traversal costs, and the heuristic still determine
which candidates can tie.

## Cost and performance

A tie-breaker may be called many times, so implementations should avoid allocations and expensive lookups. Enabling
tie-breaking also makes the search process all remaining candidates with the same A* score as the destination,
allowing equal-cost parent alternatives to be considered. This can explore more candidates than a search without a tie-breaker.

## Validation and thread safety

`TieBreakerMath` rejects non-finite coordinates with `ArgumentOutOfRangeException` and reports a non-finite calculated
score with `OverflowException`. Exceptions raised by a custom provider propagate to the caller.

When a `PathFinder` is used concurrently, its tie-breaker provider and any data it reads must also support concurrent
access. The provider must remain stable throughout each individual search.
