An One-To-One composition is connecting one source with exactly one target.

![Composition](https://raw.github.com/mihaistoie/histria/master/images/composition.png)

### Composition that uses reference
```c#
    [PrimaryKey("Id")]
    public class HumanBody : InterceptedObject
    {
        /* Primary key */ 
        public virtual string Id { get; set; }
        /* Human body has one nose */ 
        [Association(Relation.Composition, Inv = "Body", Min = 1)]
        public virtual HasOne<Nose> Nose { get; set; }
    }
    [PrimaryKey("Id")]
    public class Nose: InterceptedObject
    {
        /* Primary key */ 
        public virtual string Id { get; set; }
         /* Foreign key */ 
        public virtual string BodyId { get; set; }
        /* Belongs to Body */
        [Association(Relation.Composition, Inv = "Nose", ForeignKey = "BodyId")]
        public virtual BelongsTo<HumanBody> Body { get; set; }
    }
```

For entities that use uuids: 
```c#
    public class HumanBody: InterceptedObject
    {
        /* has Nose */
        [Relation(Relation.Composition, Inv="Body", Min=1)]
        public virtual HasOne<Nose> Nose { get; set; }
    }

    public class Nose: InterceptedObject
    {
         /* belongs to Body */ 
        [Association(Relation.Composition, Inv="Nose")] // ForeignKey="uidBody"
        public virtual BelongsTo<HumanBody> Body { get; set; }
    }
```


###  Embedded composition 

```c#
    public class HumanBody: InterceptedObject
    {
        [Association(Relation.Embedded, Inv="Body")]
        public virtual HasOne<Nose> Nose { get; set; }
    }

    public class Nose: InterceptedObject
    {
         /* belongs to Body */ 
        [Association(Relation.Embedded, Inv="Nose")]
        public virtual BelongsTo<HumanBody> Body { get; set; }
    }
```
[Back to Model Relationships](./Model-Relationships)