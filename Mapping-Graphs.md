Before going deeper in library's behavior, here it is a list of really important terms:

- **Primitive type**: A simple, plain type with no members or elements, for example: `string, int`. 

- **Complex type**: A type that has a set of members. 

- **Collection**: A list of elements of any type.

- **Entity**: A complex type that has a set of members. Member types can be primitives, or other entities.

- **Relationship**: The reference between two entities.

- - **Composition**: A relationship where an entity depends on other one to have business meaning. 
for example: Invoice and InvoiceRow (or InvoiceDetail).

- - **Association**: A relationship where both entities have business meaning independently, for example: Invoice and InvoiceType.

- **Aggregation**: A graph of a root entity with recursive compositions and 1 level associations.
 