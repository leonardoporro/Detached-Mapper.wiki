Sometimes an [associated](https://github.com/leonardoporro/Detached-Mapper/wiki/Associations) [entity](https://github.com/leonardoporro/Detached-Mapper/wiki/Entities) also contains an association to the root entity which creates a circular dependency (i.e.: a graph that is not a tree).

In order to avoid stack overflows and errors when handling this case, the property pointing to the root entity must be marked as parent, by using the `[Parent]` attribute or `.Parent()` fluent configuration.

```csharp
public class Invoice
{
   public int Id { get; set; }
   
   public string Name { get; set; }

   [Composition]
   public List<InvoiceRow> Rows{ get; set; }
}

public class InvoiceRow
{
   [Parent]
   public Invoice Invoice{ get; set; }

   public int Id { get; set; }

   public string Description { get; set; }

   public double Quantity { get; set; }

   public double PricePerItem { get; set; }
}
```

```csharp
.UseMapper(profileOptions => {
    profileOptions .Default(mapperOptions => {
      mapperOptions.Type<InvoiceRow>().Member(i => i.Invoice).Parent();
    });
});
```
