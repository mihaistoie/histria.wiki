### Provide a static title/description
```c#
[Display("Customer", Description = "Customer Class")]
public class Customer : InterceptedObject
{
//...
}
```

### Provide a dynamic title/description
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
