PropertyChangedNotifier provides the implementation of INotifyPropertyChanged in a base-class.  It also provides virtual GetValue and SetValue methods which can be overridden as desired.

# Use

    public class MyClass : PropertyChangedNotifier
    {
        private Lockable<int> _someInt = new Lockable<int>();
        
        protected override object GetValue()
        {
            return _someInt.Value;
        }
        protected override void SetValue(object value, string callerMemberName = "")
        {
            _someInt.Value = (int)value;
            //call the base implementation to raise the OnPropertyChanged
            base.SetValue(value, callerMemberName);
        }        
    }

