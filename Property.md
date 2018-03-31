Property\<TOwner, TValue\>** extends **PropertySlim\<TValue\>** with additional functionality.

```cs
public class Property<TOwner, TValue> : PropertySlim<TValue>
{
    // added properties
    public bool IsDirty {get; set;} // True if Value has changed, otherwise false.  Set IsDirty to false manually to mark as clean.
    public TOwner Owner {get; set;} // The owner of this property, as determined by the constructor
    public TValue DefaultValue { get; set;}
	
    //added methods
    public void LoadValue(TValue value); //Sets the value without raising events or calling the constructor callback.  IsDirty is also reset to false.
    public void ResetToDefaultValue(bool raiseEvents); //sets the Value to DefaultValue raising events if raiseEvents is True
}
public class Property<TValue> : Property<Property<TValue>, TValue>
{
    //this class is just like Property<TOwner, TValue> except Owner is set to itself
}
```

### Use
```cs
public class MyClass
{
    public Property<MyClass, int> Age {get;}

    public MyClass()
    {
        Age = new Property<MyClass, int>(this, 26, (owner, oldValue, newValue) => { /* do something */ });
        Age.Value = 27;  // Sets the Age.IsDirty flag to true
        Age.IsDirty = false;
        ((IOwnedProperty)Age).SetOwner(someOtherObject); // sets the value of Owner to someOtherObject
    }
}
```
