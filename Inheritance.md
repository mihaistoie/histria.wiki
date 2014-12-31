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

[Back to Data Modeling](./Data-modeling)
