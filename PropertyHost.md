PropertyHost is a base class which automates the functionality of IsDirty and MarkAsClean and calls PropertyHostMethods.InitializeProperties(this) in the constructor.  If your code allows you to inherit this class, it will automate these features.  Otherwise, you can make calls to the public members in PropertyHostMethods yourself.

# Use

    public class MyClass : PropertyHost
    {
        public Property<MyClass, string> Last {get; } = new Property<MyClass, string>();
        public Property<MyClass, string> First {get; } = new Property<MyClass, string>();
    }

In this example, the Owner property of Last and First is automatically set to your instance of MyClass during construction.  You can check MyClassInstance.IsDirty to check all Property.IsDirty flags and you can call MyClassInstance.MarkAsClean to set all Property.IsDirty flags to false.