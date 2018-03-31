[PropertySlim](PropertySlim) extends [Lockable](Lockable) and adds support for INotifyPropertyChanged.

```cs
public class PropertySlim<TValue> : Lockable<TValue>, INotifyPropertyChanged
{
    // added events
    public event PropertyChangedEventHandler PropertyChanged;
}
```

#### Use

```cs
var someInt = new PropertySlim<int>();
someInt.PropertyChanged += (o, e) => { /* do something */ };
```

Because we now support INotifyPropertyChanged, [PropertySlim](PropertySlim) can be used in Xaml.  Simply set the binding Path to PropertyName.Value:
```xaml
<TextBlock x:Name="txtUsername" Text="{Binding Path=Username.Value}" />
```
