# Paths and Steps

A successful search returns an immutable `Path` containing an ordered immutable sequence of `PathStep` values.

## Creating a path

Create a path directly from node IDs and incoming connection costs:

```csharp
Path path = new(new (int NodeId, double CostFromPrevious)[]
{
    (10, 0),
    (20, 1.25),
    (30, 2.75)
});
```

The constructor accepts `IEnumerable<(int NodeId, double CostFromPrevious)>`, including arrays, lists, and iterators.
It consumes the sequence once and does not retain it. Keep the input stable during construction.
Changing the collection afterward does not change the path.

Steps must be ordered from start to destination. The first incoming cost must be zero; every cost must be finite and
non-negative. Accumulated costs and the hash are calculated during construction. The example has accumulated costs
`0, 1.25, 4` and a total cost of `4`.

An empty sequence creates an empty path equal to `Path.Empty`, but not necessarily the same instance.
Null input throws `ArgumentNullException`. Invalid incoming costs throw `ArgumentException`; an overflowing total
throws `InvalidOperationException`. Iterator exceptions propagate to the caller.

The constructor does not consult a map: the caller is responsible for the node IDs and connections.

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

Empty paths are skipped. The static `Path.Concat` overloads return `Path.Empty` when no non-empty paths are supplied.
The instance overload returns the other operand when either operand is empty.
If only one non-empty path is supplied, that instance is returned without copying. Input sequences are consumed once,
including any trailing empty paths or invalid elements. Concatenation checks boundary node IDs, not map membership;
the caller must ensure that the paths belong to the same graph when that matters.

Concatenation throws when consecutive paths are disconnected, an argument is `null`, or the accumulated cost becomes
non-finite.

## Ordering paths

`Path` deliberately does not impose one natural ordering. Use the predefined comparers described in
[Path Comparisons](Path-Comparisons).

