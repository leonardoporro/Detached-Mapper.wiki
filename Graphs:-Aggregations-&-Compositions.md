




## Composition
It's a relationship where a child cannot exist without the parent. 

```csharp 
class Invoice
{
   public DateTime DateTime { get; set; }

   [Composition]
   public List<InvoiceRow> Rows { get; set; }
}

class InvoiceRow
{
   public string Description { get; set; }

   public double Quantity { get; set; }
   
   public double PricePerUnit { get; set; }
}
``` 

## Aggregation
It's a relationship where child can exist independently of the parent.

```csharp 

```


## Parent
