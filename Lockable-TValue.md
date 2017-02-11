The Lockable class provides thread-safe access to a generic value via the C# lock.  This class exposes the value through a property getter and setter.  The get/set code is wrapped in a lock statement for thread-safe execution.

# Declaration

```cs
var someInt = new Lockable<int>();
```

You can also initialize the value in the constructor:
```cs
var someInt = new Lockable<int>(5);
```

# Use

```cs
someInt.Value = 5;
Console.WriteLine("The Value is {0}", someInt.Value);
```