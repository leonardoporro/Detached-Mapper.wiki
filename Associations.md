Associations are relationships between [entities](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities).

In the scope of this library we work with two subsets of associations: Aggregations & Compositions

## Aggregation

Is a weak type of association where each entity has business logic meaning by itself and doesn't need to be linked to another entity. For example `User` has a `Role` but both may exist before they are associated and can continue existing if one of them is deleted.

In a map operation, aggregation fields are not updated, and aggregation entity must exist before the call to Map is executed. 
In the previous example, let's define an `UpdateUser()` operation that calls `dbContext.Map<User>([some dto..])`. It is expected that all `Roles` exists before `UpdateUser()` is called, as it is not correct to create new `Roles` in an `UpdateUser()` operation. Also it is not expected for `UpdateUser()` to change the `Name` field of a Role, that's why `Role` fields are not updated.


## Composition

Is a strong type of association, in which one entity is a root or parent and owns one or more entites which won't have any business value if the parent is removed.
For example `Invoice` owns many `InvoiceRow` containing the details of each item in a sell operation, so `InvoiceRow` doesn't have any meaning and can't exist without `Invoice`.
Usually, deleting the Invoice would also delete the associated `InvoiceRows`, as if it were a whole document.

In a map operation, compositions are updated recursively. 
Let's define an `UpdateInvoice()` for the previous example. It is expected that a call to `UpdateInvoice()` updates the `Invoice` and its `InvoiceRows`, as a whole document. 


`InoviceRows` are merged by key, so if the entity exist in:
- both, the source dto and the target database entity: their fields are merged. 
- the source DTO only, it is created
- the target database entitiy only, it is deleted.

## Graph boundaries

The library maps entity [graphs](https://github.com/leonardoporro/Detached-Mapper/wiki/Mapping-Graphs), that are usually a subset of bigger graphs containing more entities. If all entities are associated, the entire database might be one single large graph.

The most important thing about associations is that **aggregations define the boundaries**  of a map operation while compositions define nodes of the graph that will be included in the subset that is being updated.

![Diagram](https://github.com/leonardoporro/Detached-Mapper/blob/main/docs/Associations.png)
 
In this example, `UpdateUser()`, `UpdateRole()` and `UpdateGroup()` should be handled as separate map operations and won't update fields of entities out of the scope.


## Configuration
