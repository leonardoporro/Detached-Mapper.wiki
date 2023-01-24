In Maths, a graph is a structure made of connected nodes (vertices and edges). For the scope of this library an [entity](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities) or [DTO](https://github.com/leonardoporro/Detached-Mapper/wiki/DTOs) graph is a structure where the nodes are objects and the connections are [associations](https://github.com/leonardoporro/Detached-Mapper/wiki/Associations).

![Graph](https://github.com/leonardoporro/Detached-Mapper/blob/main/docs/Graphs.png)

When a method is expecting a graph, it means the root entity along with a set or a subset of relationships is expected.

#### This library supports the following scenarios:

- [ORM mapping from a DTO to an entity](https://github.com/leonardoporro/Detached-Mapper/wiki/Mapping-Graphs-(DTO-to-Entity)) where a query is performed to load the entity graph and the given DTO graph is mapped into the corresponding entities. This works like a combination of the well known libraries [GraphDiff](https://github.com/zzzprojects/GraphDiff) and [AutoMapper](https://github.com/AutoMapper/AutoMapper) in a single step.

- [DTO to DTO mapping](https://github.com/leonardoporro/Detached-Mapper/wiki/Mapping-Graphs-(DTO-to-DTO)) a regular class to class mapper such as [AutoMapper](https://github.com/AutoMapper/AutoMapper) or [TinyMapper](https://github.com/TinyMapper/TinyMapper) but a thousand times less powerful than those libraries.

The main difference between this mapper engine and other mappers is that it takes into account keys and states and that makes it friendly with ORMs.
