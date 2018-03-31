[PropertyBase](PropertyBase) is an abstract base class used by [Property](Property).  It extends [PropertySlim](PropertySlim) as seen below.

```cs
public abstract class PropertyBase<TValue> : IProperty<TValue>
{
    public bool IsDirty { get; set; } //set to True when Value is changed, set to False manually
    public TValue DefaultValue { get; set; } //assigned to Value when ResetToDefaultValue is called

    public void ResetToDefaultValue(bool raise) { /*...*/ } // sets Value to the value of DefaultValue
    public void LoadValue(TValue newValue) { /*...*/ } //sets Value without INotifyPropertyChanged eventing
}
```
