Property\<TOwner, TValue\> is similar to [Property\<TValue\>](https://github.com/mode51/Tungsten/wiki/Lockable-TValue-) except that you can specify an owner.  The Owner property can be set during construction and after.  This can be done manually.  Or you can use the static class PropertyHostMethods which exposes a static method called InitializeProperties.  This method uses reflection to find all properties and fields and then sets the Owner to the specified value.  Using reflection is slower, but sometimes speed isn't the issue (and for most scenarios, it's probably not noticeable).

# Use

    public class MyClass
    {
        private Property<MyClass, int> _someInt = new Property<MyClass, int>();

        public MyClass()
        {
            PropertyHostMethods.InitializeProperties(this);
        }
    }

or

    public class MyClass
    {
        private Property<MyClass, int> _someInt = null;

        public MyClass()
        {
            _someInt = new Property<MyClass, int>(this);
        }
    }

or

    public class MyClass
    {
        private Property<MyClass, int> _someInt = null;

        public MyClass()
        {
            _someInt = new Property<MyClass, int>();
            _someInt.Owner = this;
        }
    }

And of course, the PropertyChanged event is available and the constructor can accept a callback to handle the property changed.

    public class MyClass
    {
        private Property<MyClass, int> _someInt = null;

        public MyClass()
        {
            _someInt = new Property<MyClass, int>((sender, oldValue, newValue) => 
            {
                /* do something */
            });
            _someInt.PropertyChanged += (sender, propertyName) => { /* do something */ };

            //now that the property has been allocated
            PropertyHostMethods.InitializeProperties(this);
        }
    }

I prefer callbacks to events, so I typically use it this way:

    public class MyClass
    {
        private Property<MyClass, int> _someInt = new Property<MyClass, int>((sender, oldValue, newValue) => 
        {
            /* do something */
        });

        public MyClass()
        {
            PropertyHostMethods.InitializeProperties(this);
        }
    }
