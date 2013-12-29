One-To-Many associations

```c#
    public class HumanBody: InterceptedObject
    {
        /* primary key */
        public virtual string Body { get; set; }
        /* has two hands */
        [Relation(Relation.Composition, Inv="Body", Min=2, Max=2)]
        public virtual HasMany<Hand> Hands{ get; }
    }

     public class Hand: InterceptedObject
    {
        public virtual string BodyId { get; set; }
         /* belongs to Body */ 
        [Relation(Relation.Composition, Inv="Hands", "BodyId=Body")]
        public virtual BelongsTo<HumanBody> Body{ get; }
    }
```