An enum type is a special data type that enables for a variable to be a set of predefined constants.

```c#
[Display("Gender", Description = "Gender of Customer")]
public enum Gender 
{
  [Display("Male")]
  Male,
  [Display("Female")]
  Female 
};
```

Persistance: 

By default the enum type is mapped to **smallint** ANSI SQL type.

```c#
[Db(EnumStoredAsString = true)]
[Display("Gender", Description = "Gender of Customer")]
public enum Gender 
{
  [Display("Male")]
  Male,
  [Display("Female")]
  Female 
};
```


[Back to Data Types](./Data-Types)