## Primitive types

Primitives are plain types, with no members or items, usually mapped to a single field of a database, for example `int, string`.
When a type is marked as primitive, mapper won't try to instantiate or recursively iterate members or items, it will copy the value as-is.
Any type can be marked as primitive, for example, in the mapping context, `string` is a primitive, even when it is an array of chars.

## Custom primitives

**See also:**
* [Mapping options]() 
* [List of built-in primitives](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/MapperOptions.cs?plain=1#L34) 
* [Sample of primitive mapping](https://github.com/leonardoporro/Detached-Mapper/blob/main/test/Detached.Mappers.Tests/POCO/Primitive/PrimitiveTests.cs)

**Next:**
* [Entities]()



