Provide a short title/description: 
```c#
[Display("Customer", Description = "Customer Class")]
public class Customer : InterceptedObject
{
//...
}
```


```c#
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
