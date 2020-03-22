Set of extensions related to collections (Enumerable, List, etc).

**1. Order**

```csharp
IOrderedEnumerable<TSource> Order<TSource, TKey>(
  IEnumerable<TSource> source,
  Func<TSource, TKey> keySelector,
  ListSortDirection sortOrder)
```

Sorts the elements of a sequence in ascending or descending order. `Ask` and `Desc` are SortOrder enum members. Also the method available as an extension method.

**2. ChunkSelectRange**

```csharp
IEnumerable<IQueryable<T>> ChunkSelectRange<T>(IQueryable<T> source, int chunkSize)
```

Breaks a list of items into chunks of a specific size and yields `T` items. Be aware that this method generates one additional query to get the total number of collection elements. Default `chunkSize` is 1000.

**3. ChunkSelect**

```csharp
IEnumerable<T> ChunkSelect<T>(IQueryable<T> source, int chunkSize)
```

Breaks a list of items into chunks of a specific size and yields `T` items. Default `chunkSize` is 1000. Also, it is available as an extension method.

**4. DistinctBy**

```csharp
IEnumerable<TSource> DistinctBy<TSource, TKey>(
  IEnumerable<TSource> source,
  Func<TSource, TKey> keySelector,
  IEqualityComparer<TKey> comparer)
```

Returns distinct elements from a sequence by using a specified comparer delegate. Also, available as an extension method.

**5. Diff**

```csharp
DiffResult<T> Diff<T>(
  IEnumerable<T> source,
  IEnumerable<T> target,
  Func<T, T, bool> identityComparer = null,
  IComparer<T> comparer = null)
```

Compares two collections and creates a list with items to add, remove and update based on identity equality. Example:

```csharp
var source = new[]
{
    new User(1, "Doug"),
    new User(2, "Pasha")
};
var target = new[]
{
    new User(1, "Doug"),
    new User(4, "Pavel")
};

DiffResult<User> diff = CollectionUtils.Diff(source, target,
    identityComparer: (u1, u2) => u1.Id == u2.Id);
```

**6. ApplyDiff**

```csharp
void ApplyDiff<T>(ICollection<T> source, DiffResult<T> diff, Func<T, T, T> update)
```

Applies collections compare diff to another collection.