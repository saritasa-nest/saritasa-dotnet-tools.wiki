## Pagination

### 1. EFTotalCountListFactory

```csharp
Task<TotalCountList<T>> FromSourceAsync<T>(
  IQueryable<T> source,
  CancellationToken cancellationToken = default)
```

### 2. EFOffsetLimitListFactory

```csharp
Task<OffsetLimitList<T>> FromSourceAsync<T>(I
  Queryable<T> source,
  int offset,
  int limit,
  CancellationToken cancellationToken = default)
```

### 3. EFPagedListFactory

```csharp
Task<PagedList<T>> FromSourceAsync<T>(
  IQueryable<T> source,
  int page,
  int pageSize,
  CancellationToken cancellationToken = default)
```

## DbSet Extensions

### 1. GetAsync

```csharp
GetAsync<TEntity>(this DbSet<TEntity> entities, params object[] keyValues);
Task<TEntity> GetAsync<TEntity>(this DbSet<TEntity> entities, CancellationToken cancellationToken,
  params object[] keyValues);
```

Get the entity by key values. Throws `NotFoundException` if the entity not found.
