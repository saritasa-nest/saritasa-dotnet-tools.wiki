# Localization

## Basics

### 1. Standard Approach

The localized values are
- managed by `<ResourceType>.resx(.<Culture>)?` resource files;
- shipped as `/<Culture>/<AssemblyName>.resources.dll` assemblies and loaded dynamically.

Default [Microsoft.Extensions.Localization](https://learn.microsoft.com/en-us/dotnet/core/extensions/localization) package introduces several abstractions to perform project localization.
- `LocalizedString` - a standard DTO that contains:
    - resource name - localization resource name (code).
    - resource value - localized value, formatted with arguments.
    - resource location - resource type metadata name without the assembly qualifier.
- `IStringLocalizer` - base interface for localization services.
    - Maps resource name and arguments to formatted `LocalizedString` object.
    - Most implementations use `System.Globalization.CultureInfo.CurrentUICulture` to locate resource files.

### 2. The problem

Say, you have a following resource configuration.

```xml
<data name="ValidationError_Generic" xml:space="preserve">
    <value>Validation error ocurred: '{0}'</value>
</data>
<data name="ValidationError_RequiredEmail" xml:space="preserve">
    <value>Email is required.</value>
</data>
```

and  parameterized localized string:

```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("en-US");

var concreteMessage = localizer["ValidationError_RequiredEmail"];
var formattedString = localizer["ValidationError_Generic", concreteMessage];
```

The following demonstrates the possible approaches to localize the string:

```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("ru-RU");

Console.WriteLine(formattedString);
// >> Validation error ocurred: 'Email is required.'

Console.WriteLine(localizer[formattedString.Name]);
// >> Ошибка валидации: '{0}'

Console.WriteLine(localizer[formattedString.Name, concreteMessage]);
// >> Ошибка валидации: 'Email is required.'

Console.WriteLine(localizer[formattedString.Name, localizer[concreteMessage.Name]]);
// >> Ошибка валидации: 'Требуется E-mail.'
```

Here we see, that in order to translate neutral `LocalizedString` to any other language, we need to pass each of the parameters as well to localizer.

### 3. The solution

Saritasa.Tools.Doman.Localization introduces a wrapper class: `FormattedString`:
- `Format` - formatting pattern of type `LocalizedString`;
- `Arguments` - `object[]` array of parameters to be substituted into `Format`;
- `ResourceType` - type of the resource provider associated with RESX file. Unlike `LocalizedString.SearchedLocation` has assembly qualification, which is important for multi-project applications.

and `StringLocalizerExtensions` to operate with `FormattedString` objects:
- `Create(..)` - to create `FormattedString`
- `Format(..)` - to find a resource location associated with a string and translate with a current culture.

The code above could be rewritten as:

```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("en-US");

var concreteMessage = localizer.Create("ValidationError_RequiredEmail");
var formattedString = localizer.Create("ValidationError_Generic", concreteMessage);
```

This version of formattedString is fully localizable:
```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("ru-RU");

Console.WriteLine(formattedString);
// >> Validation error ocurred: 'Email is required.'

Console.WriteLine(localizer.Format(formattedString));
// >> Ошибка валидации: 'Требуется E-mail.'
```

## Exceptions localization

Since the release of `FormattedString`, all Saritasa Exceptions are localizable.

Base class: `LocalizableException`:
- `base.Message` - exception message in neutral language;
- `GetLocalizedMessage(..)` - get exception message localized to a current UI culture.

---
The example shows how to implement exception logging and translation:
```cs
private readonly IStringLocalizer localizer;
private readonly IStringLocalizerFactory stringLocalizerFactory;

internal async Task Invoke(HttpContext httpContext)
{
    try
    {
        DoSomethingOrThrow();
    }
    catch (LocalizedException exception)
    {
        // Switch UI culture to user's requested culture.
        CultureInfo.CurrentUICulture = CultureInfo.GetCulture("fr-FR");

        // The exception will be serialized in neutral language.
        logger.LogError(exception, "Unhandled error.");

        // Title will have localized message.
        var problemDetails = new ProblemDetails
        {
            Title = exception.GetLocalizedMessage(stringLocalizerFactory),
        };

        // Show problem details to user. Handle response.
        await using var stringWriter = new StringWriter(new StringBuilder(200));
        jsonHelper.Serialize(problemDetails).WriteTo(stringWriter, encoder);
        await httpContext.Response.WriteAsync(stringWriter.ToString());
    }
}

private void DoSomethingOrThrow()
{
    if (!EmailIsValid)
    {
        var concreteMessage = localizer.Create("ValidationError_RequiredEmail");
        var formattedString = localizer.Create("ValidationError_Generic", concreteMessage);

        throw new DomainException(formattedString);
    }

    // Do something.
}
```

## Data Annotations

By default, messages from System.ComponentModel.Annotations are not localized.  
So the following annotation will produce the same English message regardless of UI Culture.

```cs
using System.ComponentModel.DataAnnotations;

public class PersonDto
{
    [Required] // The Name field is required.
    public string Name {get; set;}
}
```

Since .NET core, it useless to address the issue by installing various language packs on you OS.  
Microsoft [does no longer publish](https://github.com/dotnet/aspnetcore/issues/4848#issuecomment-1925245847) localized System.ComponentModel.Annotations.resources.dll with CoreCLR runtime.

Saritasa.Tools.Domain package introduces a set of resources to localize the existing DataAnnotations to French, English and Spanish.

To enable resource overriding, run this code in the beginning of the program.

```cs
internal sealed class Program
{
    public static async Task<int> Main(string[] args)
    {
        SystemResourceLocalizer.OverrideComponentModelAnnotations();

        // The rest of the program goes here.
    }
}
```