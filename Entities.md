To create a Model class (Entity) of your own, you extend **InterceptedObject** and provide instance properties and instance methods.

```c#
    [Display("Customer", Description = "Class Customer")]
    public partial class Customer : InterceptedObject
    {
        [Display("First Name", Description = "First Name of Customer")]
        public virtual string FirstName { get; set; }

        [Display("Last Name", Description = "Last Name of Customer")]
        public virtual string LastName { get; set; }

        [Display("Full Name", Description = "Full Name of Customer")]
        public virtual string FullName { get; set; }

        [Display("Calculate Full Name", Description = "Calculate Full Name")]
        protected virtual void CalculatePersistentFullName()
        {
            FullName = FirstName + " " + (String.IsNullOrEmpty(LastName) ? "" : LastName).ToUpper();
        }
    }
```

We use [attributes](https://github.com/mihaistoie/sikia/wiki/Attributes) to associate declarative information to an entity. 


To declare a persistent entity you have inherit your class from **InterceptedDbObject**:


```c#

    /// <summary>
    /// Persistent Class (inherited from InterceptedDbObject)
    /// </summary>
    public partial class Shape : InterceptedDbObject
    {

    }

```

[Back to Data Modeling](./Data-modeling)