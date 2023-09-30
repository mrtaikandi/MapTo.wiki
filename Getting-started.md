## Installation
To include mapping functionality in your project, just install the [MapTo](https://www.nuget.org/packages/MapTo) nuget package.

[![Nuget](https://img.shields.io/nuget/v/mapto?logo=nuget)](https://www.nuget.org/packages/MapTo/)

## How to use MapTo

Unlike other libraries that require a separate class to define the mappings, MapTo uses attributes to define and configure the generated mappings. To start, declare the target class and annotate it with the `MapFrom` attribute to specify the source class.

```c#
namespace MyApp.Models;

public class User
{
    public int Id { get; set; }

    public string FirstName { get; set; }

    public string LastName { get; set; }
}
```

```c#
using MapTo;
using MyApp.Models

namespace MyApp.ViewModels;

[MapFrom(typeof(User))]
public class UserViewModel 
{
    public int Id { get; init; }

    public string FirstName { get; init; }

    public string? LastName { get; set; }   
}
```
The `MapTo` method generates an extension method called `MapToUserViewModel` that maps the User model (source) to the UserViewModel (target). It can be used as follows:

```c#
var user = new User
{
    Id = 1,
    FirstName = "John",
    LastName = "Doe"
};

var userViewModel = user.MapToUserViewModel();
```

When you go to the `MapToUserViewModel` extension method implementation, you will see this generated class:

```c#
namespace MyApp.Models;

[global::System.CodeDom.Compiler.GeneratedCodeAttribute("MapTo", "0.9.1.59089")]
public static class UserMapToExtensions
{
    [return: global::System.Diagnostics.CodeAnalysis.NotNullIfNotNull("user")]
    public static UserViewModel? MapToUserViewModel(this User? user)
    {
        if (ReferenceEquals(user, null))
        {
            return null;
        }

        return new UserViewModel
        {
            Id = user.Id,
            FirstName = user.FirstName,
            LastName = user.LastName
        };
    }
}
```

> 💡 The `MapTo` can intelligently apply values using constructors, object initializers, or property setters. More information on these later.
