Entities are [complex artifacts](https://github.com/leonardoporro/Detached-Mapper/wiki/Complexes) with an _entity_ flag, distinguishable from other entities by one or more members configured as key members. At least one member must act as key for the entity to be valid.

An entity has a set of members that can be [primitives](https://github.com/leonardoporro/Detached-Mapper/wiki/Primitives), [collections](https://github.com/leonardoporro/Detached-Mapper/wiki/Collections) or other entities. 
A recursive call to map is done for entity and collection of entity members configured as [associations](https://github.com/leonardoporro/Detached-Mapper/wiki/Associations).

 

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

