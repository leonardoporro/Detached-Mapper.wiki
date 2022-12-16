
## Entity
Entities are real-world things or concepts which are distinguishable from other things in the real world, usually modeled as C# classes.

An attribute of an entity, often represented as a C# property, gives us information about the characteristic features of the entity.

The key is a property (or many) whose value allows to identify the entity instance from other instances of the same type.

```csharp
[Entity] 
public class Invoice
{
   [Key]
   public Guid Id { get;set; }
}
```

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


## Graph


## Composition
It's a relationship where a child cannot exist without the parent. 

```csharp 
public class Invoice
{
   public Guid Id { get;set; }

   public DateTime DateTime { get; set; }

   [Composition]
   public List<InvoiceRow> Rows { get; set; }
}

public class InvoiceRow
{
   public Guid Id { get; set; }
   
   public string Description { get; set; }

   public double Quantity { get; set; }
   
   public double PricePerUnit { get; set; }
}
``` 

## Aggregation
It's a relationship where child can exist independently of the parent.

```csharp 
public class Invoice
{
   public Guid Id { get;set; }

   public DateTime DateTime { get; set; }

   [Aggregation]
   public InvoiceType Type { get; set; }
}

public class InvoiceType
{
   public Guid Id { get; set; }

   public string Name { get; set; }
}
```


## Parent
