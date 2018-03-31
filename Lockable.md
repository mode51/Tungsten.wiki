The Lockable class provides thread-safe access to a generic value via ReaderWriterLock (supporting recursion).  The Value get/set code is wrapped in a lock statement for thread-safe execution.

There is a ValueChanged event which is raised when the value of Value changes.

```cs
public class Lockable<TValue> : LockableSlim<TValue>
{
    //events
    public event ValueChangedDelegate<TValue> ValueChanged;

    //properties
    public TValue Value {get; set;}

    //methods
    public bool WaitForValueChanged(int msTimeout = -1);
}
```

#### Use

```cs
var someInt = new Lockable<int>();
someInt.Value = 5;
```
You can pass in an initial value to the constructor:
```cs
Public Lockable<string> Username { get; } = new Lockable<string>("Test User");
```
You can pass in an Action which will be called when the property's Value changes:
```cs
Public Lockable<string> Username { get; } = new Lockable<string>((sender, oldValue, newValue) => { /* Do something here */ });
```
Or do both:
```cs
Public Lockable<string> Username { get; } = new Lockable<string>("Test User", (sender, oldValue, newValue) => { /* Do something here */ });
```
