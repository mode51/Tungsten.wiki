The Lockable class provides thread-safe access to a generic value via ReaderWriterLock (supporting recursion).  The Value get/set code is wrapped in a lock statement for thread-safe execution.

There is a ValueChanged event which is raised when the value of Value changes.

```cs
public class Lockable<TValue> : LockableSlim<TValue>
{
    //additional events
    public event ValueChangedDelegate<TValue> ValueChanged;

    //additional methods
    public bool WaitForValueChanged(int msTimeout = -1); //
}
```

#### Use

```cs
//declare the Lockable property
protected Lockable<int> SomeInt { get;} = new Lockable<int>();
.
.
.
// wait the specified number of milliseconds for the value to change
if (someInt.WaitForValueChanged(5000)) //in this case, 5 seconds
{
    //do something because the value changed
}
else
{
    //do something because the value did not change
}
```
