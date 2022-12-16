This library allows to map data directly into an entity graph and set the right state for each entity automatically.

The type of the data to be mapped can be the same entity, any other class or anonymous type with a similar structure or dynamic objects like a dictionary or json.

Entity graph consists of the main entity to be updated along a subset of its related entities.

##### Mapping from the same entity

```csharp
User user2 = await _dbContext.MapAsync<User>(new User { Id = 1, Name = "user name" });
```