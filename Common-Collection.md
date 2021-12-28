Set of extensions related to collections (`IEnumerable`, `IAsyncEnumerable`, `IList`, etc).

### 1. Order

```csharp
IOrderedEnumerable<TSource> Order<TSource, TKey>(
  IEnumerable<TSource> source,
  Func<TSource, TKey> keySelector,
  ListSortDirection sortOrder)
```

Sorts the elements of a sequence in ascending or descending order. `Asc` and `Desc` are SortOrder enum members. Also the method is available as an extension method.

### 2. OrderMultiple

```csharp
IOrderedEnumerable<TSource> OrderMultiple<TSource>(
  IEnumerable<TSource> source,
  ICollection<(string FieldName, ListSortDirection Order)> orderEntries,
  params (string FieldName, Func<TSource, object> Selector)[] keySelectors)
```

Applies the order to a collection according to sorting entries and selectors. Allows making ordering in one method call. There is an overload that accepts `IQueryable` as a source. Example:

```csharp
IQueryable<User> users = new[]
{
    new User(1, "Doug"),
    new User(2, "Pasha"),
    new User(3, "Vladimir"),
    new User(4, "Boris"),
    new User(5, "Marina"),
}.AsQueryable();
 
var orderedUsers = CollectionUtils.OrderMultiple(
    users,
    OrderParsingDelegates.ParseSeparated("name:asc"),
    ("id", u => u.Id),
    ("name", u => u.Name)
);
```

### 3. ChunkSelectRange

```csharp
IEnumerable<IQueryable<T>> ChunkSelectRange<T>(IQueryable<T> source, int chunkSize)
```

Breaks a list of items into chunks of a specific size and yields `T` items. Be aware that this method generates one additional query to get the total number of collection elements. Default `chunkSize` is 1000.

### 4. ChunkSelectRangeAsync

```csharp
IAsyncEnumerable<IAsyncEnumerable<T>> ChunkSelectRangeAsync<T>(
  IAsyncEnumerable<T> source,
  int chunkSize = DefaultChunkSize,
  int skipCount = 0,
  CancellationToken cancellationToken = default)
```

Breaks a list of async items into chunks of a specific size. Default `chunkSize` is 1000. *(Only available for .NET Standard 2.1)*

### 5. ChunkSelect

```csharp
IEnumerable<T> ChunkSelect<T>(IQueryable<T> source, int chunkSize)
```

Breaks a list of items into chunks of a specific size and yields `T` items. Default `chunkSize` is 1000. Also, it is available as an extension method.

### 6. DistinctBy

```csharp
IEnumerable<TSource> DistinctBy<TSource, TKey>(
  IEnumerable<TSource> source,
  Func<TSource, TKey> keySelector,
  IEqualityComparer<TKey> comparer)
```

Returns distinct elements from a sequence by using a specified comparer delegate. Also, available as an extension method.

### 7. Diff

```csharp
DiffResult<T> Diff<T>(
  IEnumerable<T> source,
  IEnumerable<T> target,
  Func<T, T, bool> identityComparer = null,
  IComparer<T> comparer = null)
```

Compares two collections and creates a list with items to add, remove, and update based on identity equality. Example:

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

### 8. ApplyDiff

```csharp
void ApplyDiff<T>(ICollection<T> source, DiffResult<T> diff, Func<T, T, T>? update = null);
void ApplyDiff<T>(ICollection<T> source, DiffResult<T> diff, Action<T, T>? update = null);
```

Applies collections compare diff to another collection.

### 9. Add

```csharp
void Add<TSource>(this ICollection<TSource> target, IEnumerable<TSource> collection)
```

The extension allows adding the whole enumerable collection into the target collection. This allows using object initializers like this:

```csharp
public class ClassOfCollections
{
    public List<int> ListOfInts { get; } = new List<int>();
}

var obj2 = new ClassOfCollections
{
    ListOfInts =
    {
        { new List<int>() { 1, 2, 3 }.Where(x => x > 0) },
        { new int[] { 4, 5, 6 } }
    }
};
```

### 10. Pairwise

```csharp
IEnumerable<(T Item1, T Item2)> Pairwise<T>(IEnumerable<T> source)
```

The method iterates thru the collection and handles 2 items at one time. For example, array `[1, 2, 3, 4]` will be transformed to `[(1, 2), (2, 3), (3, 4)]`.
