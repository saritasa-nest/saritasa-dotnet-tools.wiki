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
<data name="LicenseExpired_Error" xml:space="preserve">
    <value>The license expired on {0:d}.</value>
</data>
```

and  parameterized localized string:

```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("en-US");

var licenseExpiredAt = DateTime.Today;
var message = localizer["LicenseExpired_Error", licenseExpiredAt];
```

The following demonstrates the possible approaches to localize the string:

```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("ru-RU");

Console.WriteLine(message);
// >> The license expired on 7/3/2025.

Console.WriteLine(localizer[message.Name]);
// >> Срок лицензии истек {0:d}.

Console.WriteLine(localizer[message.Name, licenseExpiredAt]);
// >> Срок лицензии истек 03.07.2025.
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

var licenseExpiredAt = DateTime.Today;
var message = localizer.Create("LicenseExpired_Error", licenseExpiredAt);
```

This version of formattedString is fully localizable:
```cs
CultureInfo.CurrentUICulture = CultureInfo.GetCulture("ru-RU");

Console.WriteLine(message);
// >> The license expired on 7/3/2025.

Console.WriteLine(localizer.Format(message));
// >> Срок лицензии истек 03.07.2025.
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
        CheckLicense();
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

private void CheckLicense()
{
    if (License.ExpiresAt < DateTime.Today)
    {
        var message = localizer.Create("LicenseExpired_Error", License.ExpiresAt);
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