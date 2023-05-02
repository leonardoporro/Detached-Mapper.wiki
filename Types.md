Mapper types are classes implementing the [IType](https://github.com/leonardoporro/Detached-Mapper/blob/main/src/Detached.Mappers/Types/IType.cs#L1) interface that describes how .NET types (clr types) behaves in a mapping operation.

When mapping, some data or aspects not present in clr types are needed while others are discarded, IType adapts the clr type to the specific needs of the developer and the mapper by exposing the members needed by the mapper:

## CrlType

## MappingSchema

Similar to Json objects, the mapper defines a simple mapping schema made of [Primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives), [Complexes](https://github.com/leonardoporro/Detached-Mapper/wiki/Complexes) and [Collections](https://github.com/leonardoporro/Detached-Mapper/wiki/Collections).
On the other hand, clr types doesn't have such a restriction, for example, `string` has a Length property, but is not a _Complex_, and is an enumeration of chars but is not a _Collection_. For mapping purposes, `string` is a _Primitive_.
This property should be set to one of the supported schemas, or None if a customized `TypeMapper` is going to be introduced.

## ItemClrType

## MemberNames

## GetMember

## BuildNewExpression
  

