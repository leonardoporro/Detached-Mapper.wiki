This library handles different mapping scenarios according to .NET Types and custom mapping configuration.
The result is a set of strategies that define how an object is mapped.

### Primitive: 
A simple, plain type with no members or elements, usually mapped to a single field of a database, eg.: `string, int, bool`.

The mapper copies _primitives_ as-is without trying to recursively iterate members or items. Target values are overwritten.

The list of built-in primitives can be found [here](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/MapperOptions.cs?plain=1#L34).

Notice that any type can be configured as a primitive, even if it has members or items. eg.: `string` is an array of `char`, but for mapping purposes, we don't want to map it char by char but just copy the entire string value.

There are other custom or 3rd party types that may need to be treated as primitives, eg.: `System.Data.Spatial.DbGeography`, otherwise errors will occur as those types are not suitable to member by member mapping.

In order to mark a type as _primitive_, add it to the Primitives list when configuring the library: 

```csharp
optionsBuilder.UseMapping(cfg =>
{
    cfg.Default(opts =>
    {
        opts.Primitives.Add(typeof(DbGeography));
     });
});
```

### Complex: 
A type that has a set of members of any type. eg.: any custom class, like `User { Name, DateOfBirth }`.

The mapper recursively iterates on each member and applies the needed mapping strategy. Target values are merged, if possible.

By default, any type that is not configured to use another strategy will be handled as a complex type. Notice that this may cause issues as some types don't have a constructor, or have read only or validated members that are not suitable for member by member mapping.

 


### Collection:
An array of elements of any type.

### Entity:
A complex type that has a set of members and a key. Member types can be primitives, or other entities.

#### Key: 
One or more members whose values uniquely identifies an instance of an entity.




 