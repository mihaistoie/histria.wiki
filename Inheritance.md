Classes can be derived from other classes.

An example:

![Many to Many Association](https://raw.github.com/mihaistoie/histria/master/images/inheritance.png)

```c#
    public class Shape : InterceptedObject
    {
    }
    public class Ellipse : Shape
    {
    }
    public class Circle : Ellipse
    {
    }
    public class Rectangle : Shape
    {
    }
```
### Inheritance and Persistance

*  **Single Table Inheritance**

All classes of a hierarchy (parents and children) are mappend in a single table. We use the attribute "Inheritance" to specify the field used to identify a class in the table. This field must be an enum. 

```c#
    public enum ShapeType
    {
        Shape, Ellipse, Circle, Rectangle
    }

    /// <summary>
    /// Persistent Class (inherited from InterceptedDbObject)
    /// </summary>
    public class Shape : InterceptedDbObject
    {
        /// <summary>
        /// Used for persistent inheritance
        /// </summary>
        public virtual ShapeType Type { get; set; }
    }

    [Inheritance("Type", ShapeType.Ellipse)]
    public class Ellipse : Shape
    {
    }

    [Inheritance("Type", ShapeType.Circle)]
    public class Circle : Ellipse
    {
    }

    [Inheritance("Type", ShapeType.Rectangle)]
    public class Rectangle : Shape
    {
    }

```

*  **Class Table Inheritance**

Each class in a hierarchy is mapped to several tables: its own table and the tables of all parent classes

```c#
    /// <summary>
    /// No Persistent Class 
    /// </summary>
    public class Shape : InterceptedObject
    {
    }

    /// <summary>
    /// Persistent Class (use ELLIPSE data table)
    /// </summary>
    public class Ellipse : Shape, IPersistentObj
    {
    }
    /// <summary>
    /// Persistent Class (use RECTANGLE data table)
    /// </summary>
    public class Rectangle : Shape, IPersistentObj
    {
    }

```


[Back to Data Modeling](./Data-modeling)