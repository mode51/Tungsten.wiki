[LockableSlim](LockableSlim) uses a System.Threading.ReaderWriterLock to provide thread-safe access to an underlying value

#### Use
```cs
using W;

public class LockableSlim<TValue>
{
    public TValue Value {get; set;}
}
```

```cs
//declare instance
protected LockableSlim<int> SomeInt { get; } = new LockableSlim<int>();
```

You can pass in an initial value to the constructor:
```cs
public LockableSlim<string> Username { get; } = new LockableSlim<string>("Test User");
```

