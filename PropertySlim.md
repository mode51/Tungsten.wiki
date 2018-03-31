PropertySlim<TValue> extends Lockable<TValue> and adds support for INotifyPropertyChanged.

```cs
public class PropertySlim<TValue> : Lockable<TValue>, INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
}
```

#### Use

```cs
var someInt = new PropertySlim<int>();
someInt.Value = 5;
```
You can pass in an initial value to the constructor:
```cs
Public PropertySlim<string> Username { get; } = new PropertySlim<string>("Test User");
```
You can pass in an Action which will be called when the property's Value changes:
```cs
Public PropertySlim<string> Username { get; } = new PropertySlim<string>((sender, oldValue, newValue) => { /* Do something here */ });
```
Or do both:
```cs
Public PropertySlim<string> Username { get; } = new PropertySlim<string>("Test User", (sender, oldValue, newValue) => { /* Do something here */ });
```

In Xaml, simply set the binding Path to PropertyName.Value
```xaml
<TextBlock x:Name="txtUsername" Text="{Binding Path=Username.Value}" />
```
