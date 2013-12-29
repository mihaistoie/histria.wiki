### One-To-Many Composition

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

### One-To-Many Association

```c#
    public class User: InterceptedObject
    {
        /* has many projects*/
        [Relation(Relation.Association, Inv="Initiator")] 
        public virtual HasMany<Project> Projects{ get; }
    }

    public class Project: InterceptedObject
    {
        [Relation(Relation.Association, Inv="Projects")]
        public virtual HasOne<User> Initiator{ get; }
    }
```

### One-Way Association

```c#
    public class User: InterceptedObject
    {
    }

    public class Project: InterceptedObject
    {
        [Relation(Relation.Association)]
        [Required]
        public virtual HasOne<User> Initiator{ get; }
    }
```
