An One-To-One association is connecting one source with exactly one target.

One-To-One composition

```c#
    public class HumanBody: InterceptedObject
    {
        
        [Relation(Relation.Composition, Inv="Body")]
        public virtual HasOne<Nose> Nose{ get; set; }
    }

    public class Nose: InterceptedObject
    {
        [Relation(Relation.Composition, Inv="Nose")]
        public virtual BelongsTo<HumanBody> Body{ get; set; }
    }
```