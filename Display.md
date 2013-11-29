```c#

[Display("Customer", Description = "Customer Class")]
public class Customer : InterceptedObject
{
//...
}
```


[Display("Customer", Description = "@getClassDescription")]
public class Customer : InterceptedObject
{
  protected virtual string getClassDescription() 
  { 
    return "Customer Class"
  }
//...
}
```
