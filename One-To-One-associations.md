An One-To-One association is connecting one source with exactly one target.

```c#
    public class Project: InterceptedObject
    {
        [Relation("First Name", Description = "First Name of Customer")]
        public virtual HasOne<User> Initiator { get; set; }
    }
```