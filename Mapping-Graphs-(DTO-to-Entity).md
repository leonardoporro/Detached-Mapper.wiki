This library was coded to be extensible to other ORMs, and to map [graphs]() of [DTOs]() to [entities]() and DTOs to other DTOs, but the main and most useful feature is to map objects to Microsoft EntityFramework entities and set the correct [entity state](https://learn.microsoft.com/en-us/ef/ef6/saving/change-tracking/entity-state).

The mapper copies data from a source of a given type to a target that might be of the same type or not. For the EntityFramework extension, a source DTO graph is passed as a parameter to the `dbContext.Map` or `dbContext.MapAsync` method, then the target entity graph is loaded from the database, using a query by key. The key values are readed from the source parameter.

![Diagram](https://github.com/leonardoporro/Detached-Mapper/blob/main/docs/Mapping_Graphs_Diagram.png)

After loading the target graph, it is traversed (depth-first) and members are recursively mapped using the current [configuration]().

[Primitive]() values are copied as-is or with some type conversion (e.g.: string to int). If there is any difference between source and target values, the entity state is set to [Modified](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-7.0), otherwise, is set to [Unchanged](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-7.0).

In the case of [aggregations]() only the Key members are mapped, and the rest of values are ignored, the entity state is set to Unchanged, because it is supposed that independent entities should exist before the current entity is saved.

For [compositions]() a merge by Key is performed. If the dto exists in source but not in target, the entity is created and the entity state is set to [Addded](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-7.0(. If the dto and entity exist in both, source and target, its members are mapped, and the entity state is set to [Modified}(https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-7.0). Finally if the entity exists in target only, its state is set to [Deleted](https://learn.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-7.0).

