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

```c#
    BlogItem bi = container.Create<BlogItem>();
    
    //InitAfterCreate && IncHit
    Assert.AreEqual("text/html", bi.Comment.ContentType, "Rule called");
    Assert.AreEqual(1,  bi.RuleHit, "Rule called");

    bi.Comment.Value = "Hello !";

    //Calculate && IncHit
    Assert.AreEqual(7, bi.CharCount, "Rule called");
    Assert.AreEqual(2,  bi.RuleHit, "Rule called");
    
```

We can declare rules trigered by subproperty changed.
 
[Back to Data Types](./Data-Types)