# Node Maps

`INodeMap` is the boundary between AStar.net and an application's graph.

```csharp
using AStarNet.Maps;

public interface INodeMap
{
    bool ContainsNode(int nodeId);

    IEnumerable<PathConnection>? GetConnections(int nodeId);
}
```

The provider owns the graph, its storage, its node content, and the mapping between application objects and integer
node identifiers. AStar.net neither copies nor owns application-specific node content.

## Node identifiers

Every node is represented by an `int`. Identifiers only need to be unique within the map used by a `PathFinder`.

An identifier does not need to be an array index. It may be a database key, a dictionary key, or a value calculated
from coordinates. Dense identifiers can enable efficient provider implementations, but AStar.net does not require
them.

## `ContainsNode`

`ContainsNode` reports whether an identifier represents an existing, traversable node:

```csharp
public bool ContainsNode(int nodeId)
{
    return this._nodes.ContainsKey(nodeId);
}
```

The method should be deterministic for the duration of a search. Its performance is controlled by the provider;
applications that perform many searches should normally make this check inexpensive.

## `GetConnections`

The return value has three distinct meanings:

| Result | Meaning |
| --- | --- |
| Non-empty sequence | The existing node has outgoing connections. |
| Empty sequence | The existing node has no outgoing connections. |
| `null` | The supplied node identifier does not exist. |

```csharp
public IEnumerable<PathConnection>? GetConnections(int nodeId)
{
    return this._connections.TryGetValue(nodeId, out PathConnection[]? connections)
        ? connections
        : null;
}
```

Returning `null` for an identifier encountered during a search causes `FindPath` to throw
`InvalidOperationException`.

## Connections

Each `PathConnection` contains:

- `DestinationNodeId`: the connected node identifier;
- `Cost`: the finite, non-negative traversal cost.

```csharp
PathConnection road = new(destinationNodeId: 42, cost: 3.75);
```

Connections are directed. The provider may return parallel connections, asymmetric costs, self-connections, or
zero-cost connections when these are meaningful to its graph.

The library treats destination identifiers returned by the provider as part of the graph. It does not call
`ContainsNode` for every destination before using it. A map must therefore be internally consistent: every returned
destination should identify a node for which the provider can later return a connection sequence.

## Deferred enumeration

`GetConnections` may return an iterator. AStar.net enumerates it during the search and does not require the provider
to allocate a collection for every call.

```csharp
public IEnumerable<PathConnection>? GetConnections(int nodeId)
{
    if (!this.ContainsNode(nodeId))
        return null;

    return this.EnumerateConnections(nodeId);
}
```

Any exception raised while producing or enumerating connections propagates to the caller.

## Mutability and concurrent access

Maps may be procedural or dynamic and generate connections on demand. They may change freely between separate
searches. During a single `FindPath` execution, observable topology, connections, and traversal costs must remain
consistent and stable, including during deferred enumeration.

Changing the observable map while the current A* algorithm is running is unsupported and may produce invalid or
nonoptimal results. This requirement applies to the algorithm regardless of heuristic caching. Coordinate mutations
with all active searches or provide a stable snapshot for each search.

The same `PathFinder` can serve concurrent searches only when its node map and optional heuristic and tie-breaker
providers support concurrent use. See [Cancellation and Thread Safety](Cancellation-and-Thread-Safety).
