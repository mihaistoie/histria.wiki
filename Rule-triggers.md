* Before/After a property changed
* After an object is created or loaded from Database
* Before/After an object is deleted
* Before/After an object is saved

Example: **Sales orders**
* UML Model

![Sales orders](https://raw.github.com/mihaistoie/histria/master/images/SalesOrder.png)

* C# Modeling

 ```c#
    public class SalesOrder : InterceptedObject
    {
        public virtual string Customer { get; set; }
        public virtual int OrderNumber { get; set; }
        public virtual DateTime OrderDate { get; set; }
        [Association(Relation.Composition, Inv="Order")]
        public virtual HasMany<OrderLine> Lines { get; set; }
    }

    public class OrderLine : InterceptedObject
    {
        public virtual string Product { get; set; }
        public virtual Decimal DecQty { get; set; }
        public virtual Decimal UnitPrice { get; set; }
        public virtual Decimal Price { get; set; }
        [Association(Relation.Composition, Inv = "Lines")]
        public virtual BelongsTo<SalesOrder> Order { get; set; }
    }
```

* Business Rules
**Rule: The price is: quantity * unit price.
**Triggers: The unit price or quantity change.

 ```c#
    [RulesFor(typeof(OrderLine))]
    public class RulesForOrderLine : IPluginModel
    {
        [Rule(Rule.Propagation, Property = "DecQty")]
        [Rule(Rule.Propagation, Property = "UnitPrice")]
        [Display("Calculate Sales Line Price")]
        public static void LinePrice(OrderLine target)
        {
            target.Price = target.DecQty * target.UnitPrice;
        }
    }
```
* Interfece Rules
**Rule: Price and Quantity are disabled if the product is empty.
**Triggers: Product change / After an Order Line is created.

 ```c#
    [RulesFor(typeof(OrderLine))]
    public class StateRulesForOrderLine : IPluginModel
    {
        [Rule(Rule.AfterCreate)]
        [State(Rule.Propagation, Property = "Product")]
        [Display("Calculate Sales Line Price")]
        public static void EnableControls(OrderLine target)
        {
            bool isDisabled = string.IsNullOrEmpty(target.Product);
            target.Properties["UnitPrice"].IsDisabled = isDisabled;
            target.Properties["DecQty"].IsDisabled = isDisabled;
            target.Properties["Price"].IsDisabled = isDisabled; 
        }
    }
```