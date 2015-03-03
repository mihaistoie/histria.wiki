* [Controling rule execution](#how-to-control-the-execution-of-rules)
* [Disabling rule execution](#disabling-rule-execution)


### How to control the execution of rules
Histria offers a mechanism to inspect the call stack of rules.
In the following example, we use the function **IsComingFrom** to find out who has triggered the rule.
 ```c#
    public class SalesOrder : InterceptedObject
    {
        [Display("Net Amount (excluding VAT)")]
        [DtNumber(Decimals = 2)]
        public virtual decimal NetAmount { get; set; }
        
        [Display("VAT")]
        [DtNumber(Decimals = 2)]
        public virtual decimal VAT { get; set; }
        
        [Display("Gross Amount (including VAT)")]
        [DtNumber(Decimals = 2)]
        public virtual decimal GrossAmount { get; set; }
     }

    [RulesFor(typeof(SalesOrder))]
    public class PropagationRulesForOrder : IPluginModel
    {
        private static decimal VatTax = 18.33M;
        public static void VATForOrder(SalesOrder target)
        {
            target.VAT = target.NetAmount * VatTax / 100;
            target.GrossAmount = target.VAT + target.NetAmount;
        }

        //After NetAmount Changed     
        [RulePropagation("NetAmount")]
        public static void NetAmountChanged(SalesOrder target)
        {
            VATForOrder(target);
        }

        //After VAT Changed
        [RulePropagation("VAT")]
        public static void VATChanged(SalesOrder target)
        {
            if (target.IsComingFrom("NetAmount"))
                return;
            target.NetAmount = target.VAT * 100 / VatTax;
        }

        //After GrossAmount Changed
        [RulePropagation("GrossAmount")]
        public static void GrossAmountChanged(SalesOrder target)
        {
            if (target.IsComingFrom("NetAmount"))
                return;
            target.NetAmount = target.GrossAmount * 100 / (100 + VatTax);
        }

    }
```

More examples

```c#
  target.IsComingFrom("Order.VAT")
  target.IsComingFrom("Order.*")
  target.IsComingFrom("Lines.Price")
  target.IsComingFrom("Lines.*")
```

### Disabling rule execution

To disable the execution of rules we use ```NoRules```.

```c#
 public static class ImportOrders
 {
     void static InitOrderFromXML(SalesOrder target, OrderData data) 
     {
         target.NoRules(() => {
             target.VAT = data.VAT;
             target.GrossAmount = data.GrossAmount;
         });
     }
  }
```
[Back to Rule Engine](./Rule-Engine)