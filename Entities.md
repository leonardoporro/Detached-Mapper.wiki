Entities are [complex artifacts](https://github.com/leonardoporro/Detached-Mapper/wiki/Complexes) with an _entity_ flag, distinguishable from other entities by one or more members configured as key members. At least one member must act as key for the entity to be valid.

An entity has a set of members that can be [primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives), [collections](https://github.com/leonardoporro/Detached-Mapper/wiki/Collections] or other entities.

In a mapping operation, values of members flagged as key are used to check if a [DTO](https://github.com/leonardoporro/Detached-Mapper/wiki/DTOs) and an entity instances are actually the same entity.


## Configuration

##### Annotated configuration
```csharp
[Entity] 
public class Invoice
{
   [Key]
   public Guid Id { get;set; }
}
```

#### Fluent configuration
```csharp
services.AddDbContext<MainDbContext>(cfg =>
{
   ...
   cfg.UseMapping(opts => {
      opts.Type<Invoice>().Entity()
          .Member(i => i.Id).Key();
   });
});
```

