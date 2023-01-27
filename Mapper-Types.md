Mapper types are regular .NET types associated to a certain behavior and/or specific [mapper / mapper factory]().

## Types handled by the mapper

#### [Primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives)
Simple, plain values, with no members or indexers, such as `int`, `string`, `bool`, etc.  
Any other type whose members or items shouldn't be recursively mapped, for example DbGeography.
Similar to .NET primitives, but may include any other type that is not a primitive but should be handled as one.

#### [Complexes](https://github.com/leonardoporro/Detached-Mapper/wiki/Complexes)
Type with a set of members (i.e.: properties) that should be inspected and recursively mapped.
Includes .NET classes, but also extends to any structure that can represent a set of member->value pairs, like a `Dictionary<string, object>`.

#### [Collections](https://github.com/leonardoporro/Detached-Mapper/wiki/Collections)
Schema with items, that should be iterated and recursively mapped. 
Usually .NET enumerables, except for `string` and any other type configured as primitive.

## Special cases of Complex type

#### [Entities](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities)
It's a complex type with a special _entity_ flag and one or more members defined as key. 
The mapper handles entity types diferently than complex types, doing comparisons by key and merging as needed, to keep the [graph](https://github.com/leonardoporro/Detached-Mapper/wiki/Graphs) in sync with the ORMs.

#### [DTOs](https://github.com/leonardoporro/Detached-Mapper/wiki/DTOs)
Complex type, similar to an entity, but used as the source (input) of a Map operation while the entity is the target. 
It doesn't need to have key members defined, but the key members of the target entity should exist and have a value in source DTO.


