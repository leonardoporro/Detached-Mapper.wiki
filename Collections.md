A collection type is an enumerable of [entities](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities) or [primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives) that should be mapped item by item.

All collections are .NET Enumerables of other types but not all enumerables are necessarily collections. For example, `string` is an enumerable of chars, but for mapping purposes it is configured as a primitive.

For collections of entities, a merge by key is performed. Target items are copied to an internal hashmap of Id -> Entity, then source is iterated and decision is performed based on whether the entity is present in both or only in source or target.

![Diagram](https://github.com/leonardoporro/Detached-Mapper/blob/main/docs/Collections_Merge.png)

## Configuration

