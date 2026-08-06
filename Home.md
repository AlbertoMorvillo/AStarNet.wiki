# AStar.net

AStar.net is a lightweight pathfinding library for .NET 10 that implements the A* search algorithm.

The library operates on integer node identifiers and leaves the graph representation entirely under the control of the application. It supports directed weighted connections, custom heuristics, cooperative cancellation, immutable path results, and concurrent searches when the supplied providers are thread-safe.

## Installation

Install AStar.net from NuGet:

```bash
dotnet add package AStar.net
```

Then import the required namespaces:

```csharp
using AStarNet;
using AStarNet.Maps;
```

## Basic usage

Implement `INodeMap` to describe which nodes exist and how they are connected:

```csharp
public sealed class ExampleMap : INodeMap
{
    public bool ContainsNode(int nodeId)
    {
        return nodeId is >= 0 and <= 2;
    }

    public IEnumerable<PathConnection>? GetConnections(int nodeId)
    {
        return nodeId switch
        {
            0 => [new PathConnection(1, 1)],
            1 => [new PathConnection(2, 2)],
            2 => [],
            _ => null
        };
    }
}
```

Create a `PathFinder` and request a path:

```csharp
INodeMap map = new ExampleMap();
PathFinder pathFinder = new(map);

Path path = pathFinder.FindPath(
    startNodeId: 0,
    destinationNodeId: 2);
```

Without a custom heuristic, AStar.net uses a zero heuristic and behaves like Dijkstra's algorithm.

## Reading the result

When a path is found, it contains an immutable sequence of steps:

```csharp
if (path.IsEmpty)
{
    Console.WriteLine("No path was found.");
}
else
{
    Console.WriteLine($"Total cost: {path.Cost}");
    Console.WriteLine($"Start node: {path.StartNodeId}");
    Console.WriteLine($"Destination node: {path.EndNodeId}");

    foreach (PathStep step in path.Steps)
    {
        Console.WriteLine(
            $"Node {step.NodeId}: " +
            $"cost from previous = {step.CostFromPrevious}, " +
            $"cost from start = {step.CostFromStart}");
    }
}
```

`Path.Empty` is returned when the destination cannot be reached.

Invalid start or destination identifiers cause a `KeyNotFoundException`.

## Custom heuristics

A custom heuristic can be supplied by implementing `IHeuristicProvider`:

```csharp
using AStarNet.Heuristics;

IHeuristicProvider heuristic = new MyHeuristic();
PathFinder pathFinder = new(map, heuristic);
```

Heuristic values must be finite and non-negative. To preserve the optimality guarantee of A*, the heuristic must also never overestimate the actual minimum remaining cost.

## Features

- A* and Dijkstra-compatible pathfinding
- Integer node identifiers
- Directed weighted connections
- Custom heuristic providers
- Immutable path results
- Cooperative cancellation
- Deterministic path comparers
- No ownership of application-specific node content
- No required graph storage model
- Thread-safe searches when the supplied providers are thread-safe

## Documentation

Use the following pages for detailed documentation:

- [Getting Started](Getting-Started)
- [Node Maps](Node-Maps)
- [Heuristics](Heuristics)
- [Finding Paths](Finding-Paths)
- [Paths and Steps](Paths-and-Steps)
- [Path Comparisons](Path-Comparisons)
- [Cancellation and Thread Safety](Cancellation-and-Thread-Safety)
- [Error Handling and Validation](Error-Handling-and-Validation)
- [Console Demo](Console-Demo)
- [Migration to 2.0](Migration-to-2.0)

Some links may remain unavailable until the corresponding pages are created.

## Requirements

- .NET 10 or later

## License

AStar.net is distributed under the [MIT License](https://github.com/AlbertoMorvillo/AStarNet/blob/master/LICENSE).