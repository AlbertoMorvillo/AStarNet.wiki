# Migration from 1.x to 2.x

AStar.net 2.0 introduced a redesigned public API with breaking changes. This migration guidance applies to AStar.net
2.x. The old API is no longer supported.

## Platform

- The target framework changed from .NET Standard 2.0 to .NET 10.
- Consumers must use a compatible .NET runtime and SDK.

## Node identifiers

- Generic node identifier types were removed.
- Nodes are now identified directly by `int` values.
- Node wrapper abstractions, including the previous path-node model, were removed.
- Application-specific content remains owned by the map provider and can be associated with IDs using its own storage.

## Map contract

- Implement `INodeMap` using `ContainsNode(int)` and `GetConnections(int)`.
- `GetConnections` returns directed `PathConnection` values.
- It returns an empty sequence for an existing node without outgoing connections and `null` for an invalid identifier.
- Maps may generate connections on demand and change between searches, but observable topology, connections, and
  costs must remain stable throughout each search. Changing the observable graph during A* is unsupported and may
  produce invalid or nonoptimal results.

## Costs

- Traversal cost belongs to each directed `PathConnection`, not to a node.
- Costs must be finite and non-negative.
- Opposite directions may use different costs.

## Searching

- `PathFinder.FindPath` calculates one least-cost path between two integer node IDs.
- Previous multi-path search APIs were removed.
- Search cancellation is available through `CancellationToken`.
- Without a custom heuristic, the search behaves like Dijkstra's algorithm.

## Path results

- `Path` is immutable and sealed.
- A result contains an immutable sequence of `PathStep` values.
- Each step exposes its node ID, cost from the previous step, and accumulated cost from the start.
- Empty search results use `Path.Empty`.
- A public constructor accepts `(NodeId, CostFromPrevious)` tuples and calculates accumulated costs. It does not
  validate connections against a map. See [Paths and Steps](Paths-and-Steps).
- `StartNodeId` and `EndNodeId` provide convenient nullable endpoints.
- Connected paths can be combined with `Path.Concat`.

## Equality and ordering

- Path equality is based on complete step values rather than node IDs alone.
- `Path` no longer implements a natural comparison contract.
- Use `PathComparers.ByCost` or `PathComparers.ByNodeCount` when an ordering is required.

## Heuristics

- Custom heuristics implement `IHeuristicProvider` using integer node IDs.
- Returned values must be finite and non-negative.
- The heuristic must be admissible for the provider's graph when an optimal result is required.
- The same node pair must return the same `double` value during each search. Estimates may be cached and reused;
  the number and order of `GetHeuristic` calls are not part of the contract.

## Tie-breaking

- Optional tie-breaking is available through `ITieBreakerProvider`.
- It resolves equal-score candidates and equal-cost parent alternatives without overriding the least-cost rules.
- `TieBreakerMath` provides reusable 2D and 3D line-deviation calculations.

## Thread safety

- Each `FindPath` call has its own search state.
- A shared `PathFinder` supports concurrent callers when its map and optional heuristic and tie-breaker providers
  support concurrent use.

## Recommended migration approach

1. Move application content into provider-owned storage keyed by `int`.
2. Replace node costs with directed `PathConnection` costs.
3. Implement the new `INodeMap` contract.
4. Update any heuristic to implement `IHeuristicProvider` with integer IDs.
5. Replace old search calls with `FindPath(startNodeId, destinationNodeId, cancellationToken)`.
6. Read result nodes and costs through `Path.Steps`.
7. Replace implicit path ordering with an explicit `PathComparers` strategy.
8. Review exception handling for invalid endpoints, providers, numeric values, and cancellation.
