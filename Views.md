A View (of model) is a representation of model.  It may have its own properties, rules and methods.

Example: **A view of a Model**

```c#
    ///<summary>
    /// Model (Entity) "User"
    ///</summary>  
    public class User : BaseModel
    {
        [Display("First Name")]
        public virtual string FirstName { get; set; }
        [Display("Last Name")]
        public virtual string LastName { get; set; }
        [Display("Age")]
        public virtual int Age { get; set; }
        [Display("Email Address")]
        public virtual int Email { get; set; }
    }

    ///<summary>
    /// A View (Representation) of "User"
    ///</summary>  
    public class UserViewList : BaseView<User>
    {
        ///<summary>
        /// Properties exposed from User
        ///</summary>  
        public virtual string FirstName { get; set; }
        public virtual string LastName { get; set; }
        
        ///<summary>
        /// Owns properties
        ///</summary>  
        public virtual string FullName { get; set; }
        
        ///<summary>
        /// Owns rules
        ///</summary>  
        [Rule(Rule.Propagation, Property="FirstName")]
        [Rule(Rule.Propagation, Property="LastName")]
        [Rule(Rule.AfterLoaded)]
        public void CalculateFullName() 
        {
            FullName = FirstName + " " + LastName.ToUpper();
        }
    }
    
```

Example: **A standalone view (no model entity behind)**

```c#
    ///<summary>
    /// A standalone view
    ///</summary>  
    public class UserReportSelctions : BaseView
    {
        [Display("Start First Name")]
        public virtual string StartFirstName { get; set; }
        [Display("End First Name")]
        public virtual string EndLastName { get; set; }
    }

```

[Back to Data Modeling](./Data-modeling)