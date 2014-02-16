Sikia model does not offer direct support to many-to-many relationship.

![Many to Many Association](https://raw.github.com/mihaistoie/sikia/master/images/ManyToMany.png)

The solution is to declare an another entity (associative entity) to hold the necessary information for this relationship. 

![Many to Many Association](https://raw.github.com/mihaistoie/sikia/master/images/ManyToManyWithAssociate.png)

```c#
    public class User: InterceptedObject
    {
        [Association(Relation.Composition, Inv="User", Min=0, ManyToMany=typeof(Application))]
        public virtual HasMany<UserApp> Applications { get; set; }
    }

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

There are 2 ways to associate two objets: 
1/classic
2/using a "macro"

User Interface. If you specify ManyToMany=... the class UserApp is hided.


