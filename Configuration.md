## Property Mapping
By default, `MapTo` maps properties from the target class that have the same name (case-sensitive) as those in the source class. However, there are times when we need to map a property to another one that has a different name. In such cases, we can use the `MapProperty` attribute to annotate the property in the target class and indicate which property in the source class should be mapped to it.

```c#
[MapFrom(typeof(User))]
public partial class UserViewModel
{
    [MapProperty(From = nameof(User.LastName))]
    public string Surname { get; }
}
```

## Ignore Property
