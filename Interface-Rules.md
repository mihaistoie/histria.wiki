Interface rules allow to control the UI appearance. These rules are triggered only in a data binding context. To define interface rules you must use the attribute [State](./State)

Example: **Sales orders**
* **UML Model**

![Sales orders](https://raw.github.com/mihaistoie/histria/master/images/SalesOrder.png)

* **Entities**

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

* **Interface Rules**

Rule: Price and Quantity are disabled while the product is empty.

Triggers: Product change / After an Order Line is created.

 ```c#
    [RulesFor(typeof(OrderLine))]
    public class StateRulesForOrderLine : IPluginModel
    {
        [State(Rule.AfterCreate)]
        [State(Rule.Propagation, Property = "Product")]
        public static void EnableControls(OrderLine target)
        {
            bool isDisabled = string.IsNullOrEmpty(target.Product);
            target.Properties["UnitPrice"].IsDisabled = isDisabled;
            target.Properties["DecQty"].IsDisabled = isDisabled;
            target.Properties["Price"].IsDisabled = isDisabled; 
        }
    }
```

[Back to Rule Engine](./Rule-Engine)