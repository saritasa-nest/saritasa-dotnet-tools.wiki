## Exceptions

- `DomainException`. The exception indicates that something wrong happened to the domain part of the application. Usually, the message can be shown to the user.
- `CommandValidationException`. Inherits from `DomainException`. Contains the result of command validation against data annotation attributes.
- `NotFoundException`. Inherits from `DomainException`. Usually means that the object you try to find by the specified key is not in the collection.
- `ForbiddenException`. Inherits from `DomainException`. This means that the user cannot access any resource or do any operation because he has no permissions.
- `UnauthorizedException`. Inherits from `DomainException`.
- `ConflictException`. Inherits from `DomainException`. This indicates that the request could not be processed because of conflict in the request, such as an edit conflict between multiple simultaneous updates.
- `ValidationException`. Inherits from `DomainException`. Contains the errors dictionary.

![Domain Exceptions](https://github.com/Saritasa/SaritasaTools/blob/master/docs/images/domainexceptions.png)

## ValidationException

This class is designed to be raised when any validation domain exception occurs and contains a list of errors with related members (fields).

### 1. MessageFormatter

```csharp
ValidationErrorsMessageFormatter.MessageFormatter { get; set; }
    = ValidationErrorsFormatter.SummaryOrDefaultMessageFormatter
```

Validation message formatter that can be accessed by `Message` property. It should contain logic about how to get a summary string from errors dictionary. There are following formatters available in `ValidationExceptionDelegates` class:

- `SummaryOrDefaultMessageFormatter`. Returns summary message if a specific key exists or defaults one.
- `FirstErrorOrDefaultMessageFormatter`. Returns first available validation error. If no errors exist just return default message.
- `GroupErrorsOrDefaultMessageFormatter`. Group messages by fields.
- `ListErrorsOrDefaultMessageFormatter`. List error messages on separate lines.

### 1. Message

```csharp
string Message { get; set; }
```

Inherits from `Exception`. Message that describes the current error. Intended for the user.

### 2. Errors

```csharp
ValidationErrors Errors { get; }
```

The dictionary of errors where the key is a member (field) name and value is a list of errors. Example if present as JSON:

```json
{
    "": "Validation errors.",
    "Name": ["Field is required"],
    "Birthday": ["Field is required", "Birthday cannot reach 150 years."],
    "Password": ["Password should contain at least one digit."]
}
```

```csharp
static void ThrowFromObjectValidation(
    object obj,
    IServiceProvider? serviceProvider = null,
    IDictionary<object, object>? items = null)
```

If the object contains validation errors the method throws an instance of `ValidationException`.

## ValidationErrors

The collection of key-value validation messages. Allows accumulating errors per key.

### 1. SummaryKey

```csharp
const string SummaryKey = ""
```

Default summary validation key. Should contain the overall message.

### 2. HasErrors

```csharp
bool HasErrors { get; }
```

Returns true if there were any errors added.

### 3. CreateFromObjectValidation

```csharp
static ValidationErrors CreateFromObjectValidation(
    object obj,
    IDictionary<object, object>? items = null,
    IServiceProvider? serviceProvider = null)
```

Creates `ValidationErrors` instance from data annotation attributes.

### 4. UseMetadataType

```csharp
static bool UseMetadataType { get; set; } = false
```

If true there will be additional check for `System.ComponentModel.DataAnnotations.MetadataTypeAttribute` and metadata type registration. Only available for .NET 4.0 and .NET 4.5.2

### 5. AddError

```csharp
void AddError(string key, string error)
```

Add error to errors list for the specific key.

```csharp
void AddError(string error)
```

Add a summary error.

### 6. GetOneErrorDictionary

```csharp
IDictionary<string, string> GetOneErrorDictionary()
```

Returns dictionary that contains only one first error message per member name.

### 7. Merge

```csharp
void Merge(IDictionary<string, ICollection<string>> dictionary)
```

Merge with another errors dictionary.

### 8. SummaryErrors

```csharp
IEnumerable<string> SummaryErrors { get; }
```

Summary errors. Returns zero enumerable if not defined.

### 9. CreateFromErrors

```csharp
static ValidationErrors CreateFromErrors(string key, params string[] errors)
```

Create `ValidationErrors` object with a single key and errors.
