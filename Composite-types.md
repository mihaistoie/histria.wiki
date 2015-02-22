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
                ChangePropertyValue("Value", delegate () { _value = value; });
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
                ChangePropertyValue("ContentType", delegate() { _contentType = value;});
            }
        }
    }
}
```
Calling``ChangePropertyValue`` ensures that business rules will be called.

**Using a composite type**
```c#
public partial class BlogItem : InterceptedObject
{
    public int CharCount;
    public int RuleHit;

    public virtual Memo Comment { get; set; }
    [Rule(Rule.Propagation, Property = "Comment.Value")]
    private void Calculate()
    {
        CharCount = string.IsNullOrEmpty(Comment.Value) ? 0 : Comment.Value.Length;
    }
   
    [RulePropagation("Comment")]
    private void IncHit()
    {
        RuleHit++;
    }
    [RuleAfterCreate]
    private void InitAfterCreate()
    {
        Comment.ContentType = "text/html";
    }
}
```
[Back to Data Types](./Data-Types)