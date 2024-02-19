```csharp
IOrderedEnumerable<TSource> OrderByPriority<TSource, TKey>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector,
    IEnumerable<TKey> priorities
)
```
Full docs [here](https://github.com/kurnakovv/PriorityOrder/wiki/PriorityEnumerable.OrderByPriority(IEnumerable-priorities))

---
```csharp
IOrderedEnumerable<TSource> OrderByPriority<TSource, TKey>(
    this IEnumerable<TSource> source,
    Func<TSource, TKey> keySelector,
    params TKey[] priorities
)
```
Full docs [here](https://github.com/kurnakovv/PriorityOrder/wiki/PriorityEnumerable.OrderByPriority(params%5B%5D-priorities))