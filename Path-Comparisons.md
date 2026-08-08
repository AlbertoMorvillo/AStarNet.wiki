# Path Comparisons

There is no universal definition of the "best" path after paths have already been calculated. Some applications
prioritize traversal cost, while others prioritize the number of visited nodes.

For this reason, `Path` does not implement `IComparable<Path>`. AStar.net instead provides two explicit, reusable
comparers through `PathComparers`.

## Order by cost

```csharp
IEnumerable<Path> ordered = paths.OrderBy(
    path => path,
    PathComparers.ByCost);
```

`ByCost` applies the following criteria in order:

1. total path cost;
2. number of nodes;
3. each step's `CostFromPrevious`, compared lexicographically;
4. each step's `NodeId`, compared lexicographically.

This means that lower-cost paths come first. Node count and step details provide deterministic tie-breaking.

## Order by node count

```csharp
IEnumerable<Path> ordered = paths.OrderBy(
    path => path,
    PathComparers.ByNodeCount);
```

`ByNodeCount` applies:

1. number of nodes;
2. total path cost;
3. each step's `CostFromPrevious`, compared lexicographically;
4. each step's `NodeId`, compared lexicographically.

The two comparers therefore differ only in the priority of their first two criteria.

## Lexicographical comparison

Step details are examined in path order. The first unequal value determines the result:

```text
Costs [0, 1, 4] come before [0, 2, 3]
          ^                     ^
       first difference: 1 < 2
```

Node identifiers are examined only after all preceding criteria, including every individual step cost, are equal.

## Equality and deterministic ordering

Both comparers return zero for completely equal paths. If two paths are not equal, the complete tie-breaking sequence
provides a deterministic relative order.

The shared comparer instances contain no mutable comparison state and can be reused.

## Direct decisions

A comparer is useful for sorting, ordered collections, and APIs that accept `IComparer<Path>`. For a one-off decision,
reading the relevant property is often clearer:

```csharp
bool firstIsCheaper = first.Cost < second.Cost;
bool firstHasFewerNodes = first.Steps.Length < second.Steps.Length;
```

Use a custom comparer or a LINQ key selector when application-specific criteria differ from the predefined ordering.

