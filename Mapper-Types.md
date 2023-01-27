A schema is a regular .NET type or set of types, with an associated mapping behavior and/or [mapper factory]().

## Schemas handled by the mapper

#### [Primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives)
Simple, plain values, with no members or indexers, such as `int`, `string`, `bool`, etc.  Or, any other type whose members or items shouldn't be recursively mapped, for example DbGeography.

#### [Complexes](https://github.com/leonardoporro/Detached-Mapper/wiki/Complexes)
Schema with a set of members (i.e.: properties) that should be inspected and recursively mapped.

#### [Collections](https://github.com/leonardoporro/Detached-Mapper/wiki/Collections)
Schema with items, that should be iterated and recursively mapped. 

#### [Entities](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities)
It's a complex schema with a special _entity_ flag and one or more members defined as key. 
The mapper handles entity schemas diferently than complex, doing comparisons by key and merging, to keep the [graph](https://github.com/leonardoporro/Detached-Mapper/wiki/Graphs) in sync with the ORMs.

#### [DTOs](https://github.com/leonardoporro/Detached-Mapper/wiki/DTOs)
Complex schema, similar to an entity, but used as the source (input) of a Map operation while the entity is the target. 
It doesn't need to have key members defined, but the key members of the target entity should exist and have a value in source DTO.
