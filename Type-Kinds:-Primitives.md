Primitive types are data types that don't have members or indexers. The mapper assigns/converts primitives as needed but doesn't try to recursively map members or collection items.

_e.g.: String is by default handled as a primitive, so it might be assigned to other string, or converted to int, but always as a whole value. String properties, such as "Length" are not individually mapped, as it is done in non primitive types._

Any type that is not specifically marked as a primitive, is handled as other type, and this can lead to mapping errors. If String wasn't handled as primitive, the mapper would try to instantiate it and copy all the members, causing a runtime error.

**See also:**
* [Mapping Options]()

Clr types marked as primitives are the flat ones usually found in database fields: string, bool, int, etc. but there is no restriction about what can be considered a primitive. 

**In the source code:**
* [list of built-in primitives](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/MapperOptions.cs?plain=1#L34) 
* [samples of primitive mappings](https://github.com/leonardoporro/Detached-Mapper/blob/main/test/Detached.Mappers.Tests/POCO/Primitive/PrimitiveTests.cs)




