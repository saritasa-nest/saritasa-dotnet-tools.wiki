Utilities to manipulate with strings.

### 1. SafeTruncate

```csharp
string SafeTruncate(string target, int maxLength)
```

Truncates target string to max length. Useful to do not allow the string to exceed the specific amount of character.

### 2. SafeSubstring

```csharp
string SafeSubstring(string target, int startIndex, int length)
```

Retrieves a substring from this instance. If the start index had negative value it will be replaced to 0. If substring exceeds the length of the target string the end of the string will be returned.

### 3. NullSafe

```csharp
string NullSafe(string target)
```

Returns an empty string if the target string is null or string itself. For those who want clean syntax:

```csharp
var str1 = str1 ?? string.Empty;
var str2 = StringUtils.NullSafe(str2);
```

### 4. Capitalize

```csharp
string Capitalize(string target)
```

Capitalize the return word if the parameter is not capitalized.

### 5. JoinIgnoreEmpty

```csharp
string JoinIgnoreEmpty(string separator, params string[] values);
string JoinIgnoreEmpty(string separator, IEnumerable<string> values);
```

Join strings ignore empty ones.

### 6. ParseOrDefault

```csharp
Boolean ParseOrDefault(string target, Boolean defaultValue);
DateTime ParseOrDefault(string target, IFormatProvider provider, DateTimeStyles styles,
    DateTime defaultValue);
Decimal ParseOrDefault(string target, Decimal defaultValue);
Int32 ParseOrDefault(string target, Int32 defaultValue);
T ParseOrDefault<T>(string target, T defaultValue) where T : struct;
T ParseOrDefault<T>(string target, Boolean ignoreCase, T defaultValue) where T : struct;
// There are more overloads...
```

Sometimes when we try to convert some type from string to another one (`int.Parse` for example) we don't need to know if is it possible to do that or not. Having a default value, in that case, is good for us. This set of methods `TryParseXDefault` tries to parse input value and if it is not possible to return the default one.

```csharp
// With standard library:
int val = 0;
if (!int.TryParse("1q", out val))
{
    val = 1;
}

// With Saritasa extensions:
int val = StringUtils.ParseDefault("2q", 1); // 1
```

### 7. ParseOrDefaultExtended

```csharp
Boolean ParseOrDefaultExtended(string target, Boolean defaultValue)
```

Tries to convert the target string to Boolean. If fails return the default value. The method also takes into account extended values (such as "0", "1", "Yes", "No") for conversion.

> There is extended behavior for boolean parse. The following values will be as `True`: `T`, `t`, `1`, `Y`, `y`. The values `F`, `f`, `0`, `N`, `n` will be parsed as `False`.
