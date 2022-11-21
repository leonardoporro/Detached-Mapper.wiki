
- **Primitive type**: A simple, plain type with no members, for example: string, int. Usually a database field.
- **Complex type**: A type that has a set of members. 
- **Collection**: A list of elements of any type.
- **Entity**: A complex type that has a set of members. Member types can be primitives, or other entities.
- **Relationship**: The reference between two entities.



Attribute type can be a _primitive type_ (e.g. string, int), or another entity or _collection_ of entities.
The graph of a root entity and the related entities is called Aggregation.
A Composition is a relation between entities where the related entity doesn't have a business meaning without the primary entity, for example, Invoice and RowDetail. If there is a RowDetail there should be also an Invoice that provides the context.


