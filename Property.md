# Property
**Property\<TValue\>** is a class which wraps a **Lockable\<TValue\>**.  It inherits PropertyChangedNotifier to implement INotifyPropertyChanged.  For this class, the sender in the PropertyChanged event is the property itself.

### Properties
* **IsDirty** {get;} - true if the value has changed, otherwise false.  This value can be set to false by calling MarkAsClean().
* **Value** {get; set;} - gets or sets the actual value of the property

### Events
* **ValueChanged** - Raised after the value has changed
* **ValueChanging** - Raised before the value changes (allows the caller to cancel the assignment)

### Members
* **LoadValue(value)** - Sets the value without raising events or calling the constructor callback.  IsDirty is also reset to false.
* **MarkAsClean()** - this resets the **IsDirty** flag to false
* **WaitForChanged()** - wait indefinitely for the value to change.  This uses a ManualResetEvent.Join to wait for the value to change.
* **WaitForChanged(int msTimeout)** - wait the specified number of milliseconds for the value to change.  Returns true as soon as the value changes, otherwise false when the timeout has occurred.  This uses a ManualResetEvent.Join to wait for the value to change.

### Use

```cs
var Property<int> _someInt = new Property<int>();
_someInt.Value = 5;
```

You can also pass an intial value into the constructor

```cs
var Property<int> _someInt = new Property<int>(5);
```

You can handle the PropertyChanged event as you would any other event

```cs
var Property<int> _someInt = new Property<int>();
_someInt.PropertyChanged += (sender, propertyName) => 
{ 
    /* do something here */ 
};
```

You can pass a delegate into the constructor to handle the change as well.  This does not prevent the PropertyChanged event from being raised.

```cs
var Property<int> _someInt = new Property<int>((sender, oldValue, newValue) => 
{ 
    /* do something here */ 
});
```


**Property\<TOwner, TValue\>** is similar to **Property\<TValue\>** except that you can specify an owner.  The Owner property can be set during construction and after.  This can be done manually.  Or you can use the static class PropertyHostMethods which exposes a static method called InitializeProperties.  This method uses reflection to find all properties and fields and then sets the Owner to the specified value.  Using reflection is slower, but sometimes speed isn't the issue (and for most scenarios, it's probably not noticeable).

### Use

```cs
public class MyClass
{
    private Property<MyClass, int> _someInt = new Property<MyClass, int>();
    Public Property<MyClass, int> SomeIntProperty { get; } = new Property<MyClass, int>();

    public MyClass()
    {
        //this example calls the extension method directly
        //_someInt and SomeIntProperty have already been allocated
        W.PropertyHostMethods.InitializeProperties(this);
    }
}
```

or

```cs
using W;

public class MyClass
{
    private Property<MyClass, int> _someInt = null;
    
    public Property<MyClass, int> SomeIntProperty { get; }

    public MyClass()
    {
        _someInt = new Property<MyClass, int>(this);
        SomeIntProperty = new Property<MyClass, int>(this);

        //use the extension method to initialize fields and properties
        this.InitializeProperties();
    }
}
```

or

```cs
using W;

public class MyClass
{
    private Property<MyClass, int> _someInt = null;

    public Property<MyClass, int> SomeIntProperty { get; }

    public MyClass()
    {
        _someInt = new Property<MyClass, int>();
        _someInt.Owner = this;

        SomeIntProperty = new Property<MyClass, int>();
        SomeIntProperty.Owner = this;
    }
}
```

And of course, the PropertyChanged event is available and the constructor can accept a callback to handle the property changed.

```cs
using W;

public class MyClass
{
    private Property<MyClass, int> _someInt = null;

    public MyClass()
    {
        //handle property changes via a callback in the constructor
        _someInt = new Property<MyClass, int>((sender, oldValue, newValue) => 
        {
            /* do something */
        });

        //handle property changes via the PropertyChanged event
        _someInt.PropertyChanged += (sender, propertyName) => { /* do something */ };

        //now that the property has been allocated
        this.InitializeProperties();
    }
}
```

I prefer callbacks to events, so I typically use it this way:

```cs
using W;

public class MyClass
{
    private Property<MyClass, int> _someInt = new Property<MyClass, int>((sender, oldValue, newValue) => 
    {
        /* do something */
    });

    public MyClass()
    {
        this.InitializeProperties();
    }
}
```

There is also a WaitForChanged method which will block the calling thread until the property's value changes.  You can pass in a timeout (in milliseconds) if you need to.
      
```cs
using W;

public class MyClass : PropertyChangedNotifier
{
    private Property<MyClass, int> _someInt = new Property<MyClass, int>((sender, oldValue, newValue) => 
    {
        System.Diagnostics.Trace.WriteLine("_someInt={0}", newValue);
    });

    public MyClass()
    {
        Task.Run(() => 
        {
            _someInt.WaitForChanged();
            System.Diagnostics.Trace.WriteLine("The value changed");
        });
        _someInt.Value += 1;
    }
}
```
