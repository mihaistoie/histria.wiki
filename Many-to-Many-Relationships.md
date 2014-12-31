Histria model does not offer direct support to many-to-many relationship.

![Many to Many Association](https://raw.github.com/mihaistoie/histria/master/images/ManyToMany.png)

The solution is to declare an another entity (associative entity) to hold the necessary information for this relationship. 

![Many to Many Association](https://raw.github.com/mihaistoie/histria/master/images/ManyToManyWithAssociate.png)

```c#
    public class User: InterceptedObject
    {
        [Association(Relation.Composition, Inv="User", Min=0)]
        public virtual HasMany<UserApp> Applications { get; set; }
    }

    [AssociativeEntity]
    public class UserApp: InterceptedObject
    {
       [Association(Relation.Composition, Inv="Applications")]
       public virtual BelongsTo<User> User { get; set; }
       [Association(Relation.Association, Inv="Users")]
       public virtual HasOne<Application> Application { get; set; }
    }

    public class Application: InterceptedObject
    {
       [Association(Relation.Association, Inv="Application")]
       public virtual HasMany<UserApp> Users { get; set; }
    }
```

In Histria, when you  modeling a many-to-many relationship, you have to choose which side is a composition.


[Back to Model Relationships](./Model-Relationships)