Entities are [complex types]() distinguishable from other entities by one or more members configured as key.

#### Using attributes:
```csharp
[Entity] 
public class Invoice
{
   [Key]
   public Guid Id { get;set; }
}
```

#### Using fluent:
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

