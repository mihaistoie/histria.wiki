Classes can inherit from another class.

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
### Inheritance an Persistance

We would like to be able to store  in the same table all classes (parents and children). For that 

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

[Back to Data Modeling](./Data-modeling)