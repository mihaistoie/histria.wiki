An One-To-One composition is connecting one source with exactly one target.

### Composition that uses reference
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
        [Relation(Relation.Composition, Inv="Nose", "BodyId=Body")]
        public virtual BelongsTo<HumanBody> Body{ get; set; }
    }
```

For entities that use uuids: 
```c#
    public class HumanBody: InterceptedObject
    {
        /* has Nose */
        [Relation(Relation.Composition, Inv="Body", Min=1)]
        public virtual HasOne<Nose> Nose{ get; set; }
    }

     public class Nose: InterceptedObject
    {
         /* belongs to Body */ 
        [Relation(Relation.Composition, Inv="Nose")] // "body_id=id"
        public virtual BelongsTo<HumanBody> Body{ get; set; }
    }
```


###  Composition that uses embedded

```c#
    public class HumanBody: InterceptedObject
    {
        [Relation(Relation.Embedded, Inv="Body")]
        public virtual HasOne<Nose> Nose{ get; set; }
    }

    public class Nose: InterceptedObject
    {
         /* belongs to Body */ 
        [Relation(Relation.Embedded, Inv="Nose")]
        public virtual BelongsTo<HumanBody> Body{ get; set; }
    }
```