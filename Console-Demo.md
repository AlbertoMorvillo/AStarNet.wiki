# Console Demo

The repository contains an interactive grid application that demonstrates a complete `INodeMap`, a matching custom
heuristic, path calculation, and path rendering without introducing a graphical UI framework.

## Run the demo

From the repository root:

```bash
dotnet run --project samples/AStarNet.ConsoleDemo/AStarNet.ConsoleDemo.csproj
```

The demo requires an interactive terminal large enough to display the grid and information panel.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move the native console cursor. |
| `S` | Set or remove the start. |
| `D` | Set or remove the destination. |
| `X` or Space | Add or remove a wall. |
| `H` | Select the heuristic and tie-breaking configuration used to calculate the displayed path. |
| Enter | Recalculate paths and latest-run statistics for every mode. |
| Backspace | Hide the current path. |
| `R` | Generate a wall layout. |
| Delete | Clear walls and endpoint selections after confirmation. |
| Escape | Exit. |

Diagonal travel is allowed even when adjacent orthogonal cells contain walls, reproducing the movement style of many
classic strategy games.

## Generated walls and seeds

The initial layout uses a fixed seed so the demo starts consistently. Press `R` to enter another 32-bit integer seed.
Submitting an empty value twice generates a random seed.

The current seed remains visible. An asterisk beside it indicates that the wall layout has been changed manually since
generation.

Reusing a seed reproduces the generated arrangement when the same runtime implementation and grid dimensions are
used.

## What the example demonstrates

`MatrixMap` implements `INodeMap` and keeps coordinates, walls, and connections in provider scope. The demo compares
seven pathfinding configurations:

- Dijkstra behavior, created by omitting the heuristic provider;
- Dijkstra behavior with line-deviation tie-breaking;
- octile distance, admissible for the demo's movement model;
- octile distance with line-deviation tie-breaking;
- Euclidean distance, also admissible;
- Euclidean distance with a line-deviation tie-breaker that prefers equal-score candidates and equal-cost parents
  closest to the direct line between the endpoints;
- Manhattan distance, included for comparison but not admissible when diagonal movement costs `√2`.

The information panel records the path cost and elapsed time of the latest execution of every mode for the current
map and endpoints. Pressing Enter always generates a new set of results, even when the map and endpoints have not
changed. These figures are an illustrative runtime snapshot, not a scientific benchmark. Changing a wall or an
endpoint invalidates them. Pressing `H` then switches immediately between the recorded paths.

The central library usage remains visible in `ConsoleDemoApplication`. Each `PathFinder` is associated with the map
and one heuristic for its entire lifetime:

```csharp
MatrixMap map = new(GridWidth, GridHeight);
GridHeuristic octileHeuristic = new(map, GridHeuristicKind.Octile);
GridHeuristic euclideanHeuristic = new(map, GridHeuristicKind.Euclidean);
GridHeuristic manhattanHeuristic = new(map, GridHeuristicKind.Manhattan);
LineDeviationTieBreaker lineDeviationTieBreaker = new(map);

PathFinder[] pathFinders =
[
    new PathFinder(map),
    new PathFinder(map, tieBreakerProvider: lineDeviationTieBreaker),
    new PathFinder(map, octileHeuristic),
    new PathFinder(map, octileHeuristic, lineDeviationTieBreaker),
    new PathFinder(map, euclideanHeuristic),
    new PathFinder(map, euclideanHeuristic, lineDeviationTieBreaker),
    new PathFinder(map, manhattanHeuristic)
];
```

The demo keeps coordinates and wall rendering in provider scope. AStar.net itself only sees integer node identifiers,
connections, costs, heuristic estimates, and tie-breaking comparison results.

`GridHeuristic` delegates its Manhattan, Euclidean, and octile formulas to the library's `HeuristicMath` class. The
line-deviation provider similarly delegates its geometric calculation to `TieBreakerMath.SquaredLineDeviation2D`, so
the example demonstrates the reusable helpers instead of duplicating their formulas. See [Tie-Breaking](Tie-Breaking)
for the provider contract and a smaller standalone example.

## Rendering portability

The map uses simple ASCII symbols and standard `ConsoleColor` values. The marker is the terminal's native cursor, so
the demo does not depend on a specific font family or specialized Unicode glyphs.

Console rendering is optimized by redrawing cells and information only when their represented state changes.
