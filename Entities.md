Entities are [complex types]() distinguishable from other entities by one or more members configured as key.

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

