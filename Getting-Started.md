# Getting Started

This guide builds a complete, minimal graph and searches it with AStar.net.

## Install the package

```bash
dotnet add package AStar.net
```

AStar.net targets .NET 10.

## Describe a graph

The library does not impose a graph storage model. Applications expose their graph through `INodeMap`, using an
integer to identify each node.

The following map describes three nodes connected in one direction:

```text
0 --1.5--> 1 --2.0--> 2
```

```csharp
using System;
using System.Collections.Generic;
using AStarNet;
using AStarNet.Maps;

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
            0 => [new PathConnection(destinationNodeId: 1, cost: 1.5)],
            1 => [new PathConnection(destinationNodeId: 2, cost: 2.0)],
            2 => [],
            _ => null
        };
    }
}
```

Connections are directed. If travel must be possible in both directions, expose a connection in each direction.
Their costs do not need to be equal.

## Find a path

```csharp
ExampleMap map = new();
PathFinder pathFinder = new(nodeMap: map);

Path path = pathFinder.FindPath(
    startNodeId: 0,
    destinationNodeId: 2);
```

No heuristic was supplied, so this search uses zero for every estimate and behaves like Dijkstra's algorithm.

## Read the result

```csharp
if (path.IsEmpty)
{
    Console.WriteLine("The destination is unreachable.");
    return;
}

Console.WriteLine($"Total cost: {path.Cost}");

foreach (PathStep step in path.Steps)
{
    Console.WriteLine(
        $"Node {step.NodeId}: " +
        $"+{step.CostFromPrevious}, " +
        $"total {step.CostFromStart}");
}
```

The example produces a path from node `0` to node `2` with a total cost of `3.5`.

## Next steps

- Learn the complete [`INodeMap` contract](Node-Maps).
- Add a graph-aware [heuristic](Heuristics).
- Resolve equal alternatives with [tie-breaking](Tie-Breaking).
- Explore [path results and concatenation](Paths-and-Steps).
- Add [cooperative cancellation](Cancellation-and-Thread-Safety).
