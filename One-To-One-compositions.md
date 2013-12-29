An One-To-One composition is connecting one source with exactly one target.

```c#
    public class HumanBody: InterceptedObject
    {
        /* primary key */
        public virtual string Body { get; set; }
        /* has Nose */
        [Relation(Relation.Composition, Inv="Body", Min=1)]
        public virtual HasOne<Nose> Nose{ get; set; }
    }

    public class Nose: InterceptedObject
    {
        public virtual string BodyId { get; set; }
         /* belongs to Body */ 
        [Relation(Relation.Composition, Inv="Nose", "BodyId=Body", embedded=false)]
        public virtual BelongsTo<HumanBody> Body{ get; set; }
    }
```