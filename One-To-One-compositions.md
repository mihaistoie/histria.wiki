An One-To-One composition is connecting one source with exactly one target.

```c#
    public class HumanBody: InterceptedObject
    {
        
        [Relation(Relation.Composition, Inv="Body", Min=1)]
        public virtual HasOne<Nose> Nose{ get; set; }
    }

    public class Nose: InterceptedObject
    {
        [Relation(Relation.Composition, Inv="Nose", )]
        public virtual BelongsTo<HumanBody> Body{ get; set; }
    }
```