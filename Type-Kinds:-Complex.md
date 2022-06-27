Complex type kinds contains members of any other type kind that should be recursively mapped.
 
Mapper.Map method receives _source_ and _target_ as parameters. If _target_ is provided then the _source_ members are mapped over it (merged); otherwise, a new instance of the same type of _target_ is created.
Then, members are recursively mapped and assigned to _target_ and finally _target_ is returned as a result.

Members can be ignored (skipped) and getters/setters/constructor can be customized from Mapping options.

Complex type kinds comprises regular classes or anonymous types containing properties, or Dictionary<string, object> (where string is the member name and object is the member value).  
Types that don't fall in other type kinds are categorized as complex, so if unusual exceptions appears when mapping, ensure that the types are well categorized.

The graph is traversed depth-first, and the parent types are kept in a stack and checked for circular dependencies to avoid issues (stack overflow).

**See also:**
* [Mapping options]()
* [Patch types]()
* [Entities]()

**In the source code:** 
* [Samples of complex mapping] (https://github.com/leonardoporro/Detached-Mapper/blob/main/test/Detached.Mappers.Tests/POCO/Complex/ComplexTests.cs)
* [Samples of dictionary mapping] (https://github.com/leonardoporro/Detached-Mapper/blob/main/test/Detached.Mappers.Tests/POCO/Dictionary/DictionaryTests.cs)