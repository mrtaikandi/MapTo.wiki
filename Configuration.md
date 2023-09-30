## Property Mapping
By default, `MapTo` maps properties from the target class with the same name (case-sensitive) as those in the source class. However, sometimes, we need to map a property to another one with a different name. In such cases, we can use the `MapProperty` attribute to annotate the property in the target class and indicate which property in the source class should be mapped to it.

```c#
[MapFrom(typeof(User))]
public partial class UserViewModel
{
    ...

    [MapProperty(From = nameof(User.LastName))]
    public string Surname { get; }
}
```

## Ignore Property
To prevent a property from getting mapped, we can use the `IgnoreProperty` attribute to annotate the property in the target class.

```c#
[MapFrom(typeof(User))]
public partial class UserViewModel
{
    ...

    [IgnoreProperty]
    public int Age { get; }
}
```

## Property Type Conversion
Sometimes, we need to convert the type of a property while mapping. For example, we may need to convert a `string` property to an `int` property or vice versa. In such cases, we can use the `PropertyTypeConverter` attribute.

The `PropertyTypeConverter` attribute accepts the name of a static method with the following signature defined in the target class or any other class that it has access to and calls it to convert the property value.

```c#
static <TargetPropertyType> <MethodName>(<SourcePropertyType> value, object[]? parameters);

// OR

static <TargetPropertyType> <MethodName>(<SourcePropertyType> value);

```

```c#
[MapFrom(typeof(User))]
public partial class UserViewModel
{
    ...

    [MapProperty(From = nameof(User.Id))]    
    [PropertyTypeConverter(nameof(IntToHexConverter))]
    public string Key { get; }

    private static string IntToHexConverter(int source) => $"{source:X}"; // The converter method.
}
```