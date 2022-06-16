Primitive types are data types that either don't have members or indexers or shouldn't be mapped.

Usual Clr types marked as primitives are the flat ones found in database fields: string, bool, int, etc. but there is no restriction about what can be considered a primitive. 


The mapper will copy or convert primitives, but won't try to enumerate items or members to recursively continue the mapping, as it does with other type kinds. They could be considered "leafs" in the entity tree.


**Also check the source code for:**
* [list of built-in primitives](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/MapperOptions.cs?plain=1#L34) 
* [samples of primitive mappings](https://github.com/leonardoporro/Detached-Mapper/blob/main/test/Detached.Mappers.Tests/POCO/Primitive/PrimitiveTests.cs)




