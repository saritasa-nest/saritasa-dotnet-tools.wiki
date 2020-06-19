### 1. GetAttribute

```csharp
TAttribute GetAttribute<TAttribute>(Enum target) where TAttribute : Attribute
```

Returns attribute related to an enum value.

### 2. GetDescription

```csharp
string GetDescription(Enum target)
```

Returns the value of `DescriptionAttribute` attribute. If it is not presented it returns original "prettified" enum value, for example, `InProgress` will be converted to `In Progress`.

### 3. GetNamesWithDescriptions

```csharp
IDictionary<string, string> GetNamesWithDescriptions<T>() where T : Enum
```

Get the dictionary of enum name and enum description.

### 4. GetValuesWithDescriptions

```csharp
IDictionary<string, string> GetValuesWithDescriptions<T>() where T : Enum
```

Get enumerable of key-value pairs of enum name and enum description.
