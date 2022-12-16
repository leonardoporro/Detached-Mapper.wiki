Entities are real-world things or concepts which are distinguishable from other things in the real world, usually modeled as C# classes.

An attribute of an entity, often represented as a C# property, gives us information about the characteristic features of the entity.

The key is a property (or many) whose value allows to identify the entity instance from other instances of the same type.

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

