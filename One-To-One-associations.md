An One-To-One association is connecting one source with exactly one target.

One-Way Association: 
```c#
    public class Project: InterceptedObject
    {
        [Relation(Relation.Association)]
        public virtual HasOne<User> Initiator { get; set; }
    }
```
One Way Association: 
```c#
    public class Project: InterceptedObject
    {
        [Relation(Relation.Association)]
        public virtual HasOne<User> Initiator { get; set; }
    }
```