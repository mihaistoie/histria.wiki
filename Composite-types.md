Components represent aggregations of values into a single C# type.


**Declaring a composite type**

Example: Memo: {Value: string, ContentType: string} 

```c#
public class Memo : CompositeData
{
    private string _value;
    private string _contentType;
   
    public string Value {
        get { return _value; }
        set { 
            if (value != _value)
            {
                // Manually  call object change
                Instance.AOPChangeProperty(PropInfo, "Value", delegate () {
                    _value = value;
                });
            }
        }
    }

    public string ContentType
    {
        get { return _contentType; }
        set
        {
            if (value != _contentType)
            {
                // Manually  call object change
                Instance.AOPChangeProperty(PropInfo, "ContentType", delegate()
                {
                    _contentType = value;
                });
            }
        }
    }
}
```

```c#
public partial class BlogItem : InterceptedObject
{
    public virtual Memo Comment{ get; set; }
}
```
[Back to Data Types](./Data-Types)