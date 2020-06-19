The module provides common patterns to validate values. It contains a set of methods to write less code to defined method pre-conditions. Example:

```csharp
void CreateUser(User user, int score)
{
    Guard.IsNotNull(user, nameof(user));
    Guard.IsNotNegative(score, nameof(score));
}
```

There are methods implemented: `IsNotEmpty`, `IsNotOutOfLength`, `IsNotNull`, `IsNotNegative`, `IsNotNegativeOrZero`, `IsNotInPast`, `IsNotInFuture`, `IsNotInvalidEmail`.

### Regular Expressions

1. `EmailExpression.EmailExpression`. Email regular expression.
2. `EmailExpression.WebUrlExpression`. Web URL regular expression. Support HTTP and HTTPS protocols.
3. `StripHTMLExpression`. Regular expression to remove HTML tags from a string.
