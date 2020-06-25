## Exceptions

- `DomainException`. The exception indicates that something wrong happened to domain part of the application. Usually, the message can be shown to the user.
- `CommandValidationException`. Inherits from DomainException. Contains the result of command validation against data annotation attributes.
- `NotFoundException`. Inherits from DomainException. Usually means that the object you try to find by the specified key is not in the collection.
- `ForbiddenException`. Inherits from DomainException. This means that the user cannot access any resource or do any operation because he has no permissions.
- `UnauthorizedException`. Inherits from `DomainException`.
- `ConflictException`. Inherits from DomainException. This indicates that the request could not be processed because of conflict in the request, such as an edit conflict between multiple simultaneous updates.
- `ValidationException`. Inherits from DomainException. Contains the errors dictionary.

## Validation Exception

This class is designed to be raised when any validation domain exception occurs and contains a list of errors with related members (fields).

```csharp
ValidationErrorsMessageFormatter.MessageFormatter { get; set; } = ValidationErrorsFormatter.SummaryOrDefaultMessageFormatter;
```

Validation message formatter that can be accessed by `Message` property. It should contain logic about how to get a summary string from errors dictionary. There are following formatters available in `ValidationExceptionDelegates` class:

- `SummaryOrDefaultMessageFormatter`. Returns summary message if a specific key exists or default one.
- `FirstErrorOrDefaultMessageFormatter`. Returns first available validation error. If no errors exist just return default message.
- `GroupErrorsOrDefaultMessageFormatter`. Group messages by fields.
- `ListErrorsOrDefaultMessageFormatter`. List error messages on separate lines.

```csharp
string Message { get; set; }
```

Inherits from `Exception`. Message the describes current erros. Intended for user.

```csharp
ValidationErrors Errors { get; }
```

The dictionary of errors where the key is a member (field) name and value is a list of errors. Example if present as JSON:

```json
{
    "": "Validation errors."
    "Name": ["Field is required"],
    "Birthday": ["Field is required", "Birthday cannot reach 150 years."],
    "Password": ["Password should contain at least one digit."]
}
```