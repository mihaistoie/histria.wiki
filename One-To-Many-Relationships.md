### One-To-Many Composition
![Composition](https://raw.github.com/mihaistoie/histria/master/images/composition1n.png)
```c#
    [PrimaryKey("Id")]
    public class HumanBody: InterceptedObject
    {
        /* primary key */
        public virtual string Id { get; set; }
        /* has two hands */
        [Association(Relation.Composition, Inv="Body", Min=0, Max=2)]
        public virtual HasMany<Hand> Hands { get; set; }
    }
    [PrimaryKey("Id")]
    public class Hand: InterceptedObject
    {
       /* primary key */
       public virtual string Id { get; set; }
       /* foreign key */
       public virtual string BodyId { get; set; }
       /* belongs to Body */ 
       [Association(Relation.Composition, Inv="Hands", ForeignKey="BodyId")]
       public virtual BelongsTo<HumanBody> Body { get; set; }
    }
```

### One-To-Many Association
![Association](https://raw.github.com/mihaistoie/histria/master/images/association1-n.png)
```c#
    public class User: InterceptedObject
    {
        /* has many projects*/
        [Relation(Relation.Association, Inv="Initiator")] 
        public virtual HasMany<Project> Projects { get; set; }
    }

    public class Project: InterceptedObject
    {
        [Association(Relation.Association, Inv="Projects")]
        public virtual HasOne<User> Initiator { get; set; }
    }
```

### One-Way Association
![One-way association](https://raw.github.com/mihaistoie/histria/master/images/associationoneway1-n.png)
```c#
    public class User: InterceptedObject
    {
    }

    public class Project: InterceptedObject
    {
        [Association(Relation.Association)]
        public virtual HasOne<User> Initiator { get; set; }
    }
```

[Back to Model Relationships](./Model-Relationships)