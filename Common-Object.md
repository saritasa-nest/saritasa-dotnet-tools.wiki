### 1. ObjectUtils

```csharp
T CreateInstanceWithServiceProvider<T>(IServiceProvider serviceProvider);
object CreateInstanceWithServiceProvider(Type type, IServiceProvider serviceProvider);
```

Create an object of the specified type with dependency resolving.
