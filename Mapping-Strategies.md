This library handles different mapping scenarios according to .NET Types and custom mapping configuration.
The result is a set of strategies that define how an object is mapped.

### Primitive: 
A simple, plain type with no members or elements, usually mapped to a single field of a database. Eg.: `string, int, bool`.

The mapper copies primitives as-is without trying to recursively iterate members or items.

The list of built-in primitives can be found [here](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/MapperOptions.cs?plain=1#L34).

Notice that any type can be configured as a primitive, even if it has members or items. For example `string` is an array of `char`, but for mapping purposes, we don't want to map it char by char but just copy the string value.

### Complex: 
A type that has a set of members. 

### Collection:
An array of elements of any type.

### Entity:
A complex type that has a set of members and a key. Member types can be primitives, or other entities.

#### Key: 
One or more members whose values uniquely identifies an instance of an entity.

### Relationship: 
The reference between two entities. The type of a member of an entity is another entity.


 