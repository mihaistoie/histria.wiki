A View (of model) is a representation of model. It can have owns properies and owns rules and methods.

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
        /// Properties edxosed from User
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