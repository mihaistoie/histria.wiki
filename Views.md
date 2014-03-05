...


```c#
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

    public class UserViewList : BaseView<User>
    {
        public virtual string FirstName { get; set; }
        public virtual string LastName { get; set; }
    }
```