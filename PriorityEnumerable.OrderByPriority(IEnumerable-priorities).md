# Description
Order `source` by `priorities`

# Signature
```cs
IOrderedEnumerable<TSource> OrderByPriority<TSource, TKey>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector,
    IEnumerable<TKey> priorities
)
```

# Use cases
* New `IOrderedEnumerable<TSource>` with elements ordered by `priorities` when `source`, `keySelector`, `priorities` is correct.
* `ArgumentNullException` when `source` or `keySelector` or `priorities` is null.
* `ArgumentException` when `priorities` contain duplicate values.

# Type Parameters
`TSource` - `source` type.
`TKey` - The type of the key returned by `keySelector`
# Parameters
`source` - A sequence of values to order.
`keySelector` - A function to extract a key from an element.
`priorities` - Elements that determine the order of enumerable.
# Returns
New ordered enumerable by `priorities`.

# Code examples
```cs
// Simple code example
var types = new string[] { "SUPER LOW", "LOW", "HIGH", "SUPER SUPER LOW", "MEDIUM" };
var output = types.OrderByPriority(x => x, new string[] { "HIGH", "MEDIUM", "LOW" }).ToArray();
// output: "HIGH", "MEDIUM", "LOW", "SUPER LOW", "SUPER SUPER LOW"

```