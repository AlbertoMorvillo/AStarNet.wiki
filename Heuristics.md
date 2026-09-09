# Heuristics

A heuristic estimates the remaining cost from a discovered node to the destination. A useful heuristic can reduce the
number of nodes explored by A*.

## Default behavior

When no `IHeuristicProvider` is supplied, `PathFinder` uses zero for every heuristic estimate:

```csharp
PathFinder pathFinder = new(nodeMap: map);
```

Every estimate is zero, so the search behaves like Dijkstra's algorithm. This is a safe default for graphs with
non-negative connection costs.

## Custom heuristic provider

Implement `IHeuristicProvider` and pass it to `PathFinder`:

```csharp
using System;
using System.Collections.Generic;
using AStarNet.Heuristics;

public sealed class CoordinateHeuristic : IHeuristicProvider
{
    private readonly IReadOnlyDictionary<int, (double X, double Y)> _positions;

    public CoordinateHeuristic(
        IReadOnlyDictionary<int, (double X, double Y)> positions)
    {
        this._positions = positions;
    }

    public double GetHeuristic(int fromNodeId, int toNodeId)
    {
        (double fromX, double fromY) = this._positions[fromNodeId];
        (double toX, double toY) = this._positions[toNodeId];
        double deltaX = toX - fromX;
        double deltaY = toY - fromY;

        return Math.Sqrt((deltaX * deltaX) + (deltaY * deltaY));
    }
}
```

```csharp
IHeuristicProvider heuristic = new CoordinateHeuristic(positions);
PathFinder pathFinder = new(
    nodeMap: map,
    heuristicProvider: heuristic);
```

## Built-in calculations

`HeuristicMath` provides common allocation-free formulas while leaving the mapping from node identifiers to
coordinates under provider control.

| Method | Dimensions | Movement model |
| --- | --- | --- |
| `Manhattan2D` | 2D | Movement along one axis at a time. |
| `Manhattan3D` | 3D | Movement along one axis at a time. |
| `Euclidean2D` | 2D | Straight-line geometric distance. |
| `Euclidean3D` | 3D | Straight-line geometric distance. |
| `Octile` | 2D | Axis and diagonal movement with costs `1` and `√2`. |
| `Diagonal3D` | 3D | Movement along one, two, or three axes with costs `1`, `√2`, and `√3`. |

Methods accept signed or absolute axis differences:

```csharp
public double GetHeuristic(int fromNodeId, int toNodeId)
{
    Position from = this._positions[fromNodeId];
    Position to = this._positions[toNodeId];

    return HeuristicMath.Octile(
        to.X - from.X,
        to.Y - from.Y);
}
```

Inputs must be finite. A non-finite input causes `ArgumentOutOfRangeException`; a non-finite calculated distance causes
`OverflowException`. Euclidean calculations scale their components to avoid unnecessary intermediate overflow.

## Numeric contract

Every returned estimate must be:

- finite;
- greater than or equal to zero.

`NaN`, positive or negative infinity, and negative values cause `FindPath` to throw `InvalidOperationException`.

## Admissibility and optimality

To guarantee the least-cost result, a heuristic must be **admissible**: it must never exceed the actual minimum cost
of reaching the destination from the current node.

Admissibility depends on the graph and its connection costs. AStar.net can validate the numeric value of an estimate,
but it cannot determine whether that estimate overstates the true remaining cost.

Examples of commonly admissible heuristics include:

- Manhattan distance for four-directional grids with suitable movement costs;
- Euclidean distance when connection costs cannot undercut geometric distance;
- octile distance for eight-directional grids with straight and diagonal movement costs.

The provider must choose a formula appropriate for its graph. When uncertain, omit the custom provider and use zero
estimates.

## Performance and thread safety

During a single `FindPath` execution, the same `(fromNodeId, toNodeId)` pair must return the same `double` value.
The pathfinder may cache and reuse estimates. The number and order of calls to `GetHeuristic` are not part of the
contract; providers must not rely on repeated calls when a better route is found.

The current implementation retains each discovered node's validated estimate in its search state and calculates
the score by adding the current cost from the start. Estimates are not retained between searches. Avoid unnecessary
allocation and keep provider lookups inexpensive.

If a `PathFinder` is shared by concurrent callers, its heuristic provider must also support concurrent use.
