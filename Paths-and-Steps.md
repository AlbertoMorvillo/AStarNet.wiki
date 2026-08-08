# Paths and Steps

A successful search returns an immutable `Path` containing an ordered immutable sequence of `PathStep` values.

## Path properties

| Property | Meaning |
| --- | --- |
| `Steps` | Steps ordered from start to destination. |
| `Cost` | Total traversal cost. |
| `IsEmpty` | Whether the path contains no steps. |
| `StartNodeId` | First node ID, or `null` for an empty path. |
| `EndNodeId` | Last node ID, or `null` for an empty path. |

`Path.Empty` is the shared result used when no route is available.

## Step properties

Each `PathStep` exposes:

| Property | Meaning |
| --- | --- |
| `NodeId` | Identifier of the node represented by the step. |
| `CostFromPrevious` | Cost of entering this node from the previous step. |
| `CostFromStart` | Accumulated cost from the start of the path. |

The first step always has zero for both cost properties. The final step's `CostFromStart` equals `Path.Cost`.

```csharp
foreach (PathStep step in path.Steps)
{
    Console.WriteLine(
        $"Node {step.NodeId}: " +
        $"edge cost {step.CostFromPrevious}, " +
        $"accumulated {step.CostFromStart}");
}
```

## Immutability

Applications cannot add, remove, or replace path steps. This makes a returned path safe to share and prevents its
cost, endpoints, equality, and hash code from becoming inconsistent after creation.

Application-specific node content remains outside the path. Use each `NodeId` to retrieve content from the provider's
own storage when needed.

## Equality

Paths have value semantics. Two paths are equal when their complete step sequences are equal, including node IDs,
individual traversal costs, and accumulated costs.

`PathStep` also provides value equality using all three of its properties.

## Concatenating paths

Connected paths can be combined:

```csharp
Path completePath = firstPath.Concat(secondPath);
```

or:

```csharp
Path completePath = Path.Concat(firstPath, secondPath, thirdPath);
```

The end node of each non-empty path must equal the start node of the next non-empty path. Their shared boundary node
appears only once in the result, and accumulated costs are recalculated.

Empty paths are skipped. If no non-empty paths are supplied, `Path.Concat` returns `Path.Empty`.

Concatenation throws when consecutive paths are disconnected, an argument is `null`, or the accumulated cost becomes
non-finite.

## Ordering paths

`Path` deliberately does not impose one natural ordering. Use the predefined comparers described in
[Path Comparisons](Path-Comparisons).

