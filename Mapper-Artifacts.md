The mapper handles different types, and different behaviors for the same type, in order to avoid confusions with Type, Object and other reserved words they was grouped in this Artifacts category.

#### [Primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives)
Simple, plain values, with no members or indexers, such as `int`, `string`, `bool`, etc.  Or, any other type whose members or items shouldn't be recursively mapped, for example DbGeography.

#### [Complexes](https://github.com/leonardoporro/Detached-Mapper/wiki/Complexes)
Type with members (i.e.: properties) that should be inspected and recursively mapped.

#### [Collections](https://github.com/leonardoporro/Detached-Mapper/wiki/Collections)
Type with items, each item can be a primitive or a complex and should be inspected and mapped recursively.

#### [Entities](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities)
It's a complex with a special 'entity' flag and one or more member defined as key. The mapper recognizes the flag and applies comparisons by key and object merging to keep the ORM states (EntityFramework) working.

#### [DTOs](https://github.com/leonardoporro/Detached-Mapper/wiki/DTOs)
Complex type which is used as the source (input) of a Map operation. It doesn't need to have key members defined, but the key members of the target entity in a mapping operation should be defined in the source DTO.
