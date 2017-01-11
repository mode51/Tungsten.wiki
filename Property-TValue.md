Property/<TValue\> is a class which wraps a Lockable\<TValue\>.  It inherits PropertyChangedNotifier to implement INotifyPropertyChanged.  For this class, the sender in the PropertyChanged event is the property itself.

Use

    var Property<int> _someInt = new Property<int>();
    _someInt.Value = 5;

You can also pass an intial value into the constructor

    var Property<int> _someInt = new Property<int>(5);

You can handle the PropertyChanged event as you would any other event

    var Property<int> _someInt = new Property<int>();
    _someInt.PropertyChanged += (sender, propertyName) => 
    { 
        /* do something here */ 
    };

You can pass a delegate into the constructor to handle the change as well.  This does not prevent the PropertyChanged event from being raised.

    var Property<int> _someInt = new Property<int>((sender, oldValue, newValue) => 
    { 
        /* do something here */ 
    });
