Primitive type kinds are those that don't have members or indexers concerning the Mapper. 
The Mapper assigns or converts primitives as needed but won't try to recursively map members or collection items.

_e.g.: String is by default handled as a primitive, so it might be assigned to other string, or converted to int, but always as a whole value. String properties, such as "Length" are not recursively mapped, as it is done in non primitive types._

Any type that is not specifically marked as a primitive, is handled as other type, and this can lead to mapping errors. If String wasn't handled as primitive, the mapper would try to instantiate it and copy all the members, causing a runtime error. That can be solved by setting the problematic type as a primitive.

**See also:**
* [Mapping options]()

Clr types marked as primitives are the flat ones usually found in database fields: string, bool, int, etc. but there is no restriction about what can be considered a primitive. 

**In the source code:**
* [List of built-in primitives](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/MapperOptions.cs?plain=1#L34) 
* [Samples of primitive mapping](https://github.com/leonardoporro/Detached-Mapper/blob/main/test/Detached.Mappers.Tests/POCO/Primitive/PrimitiveTests.cs)




