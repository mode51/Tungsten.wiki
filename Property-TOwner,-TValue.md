Property\<TOwner, TValue\> is similar to [Property\<TValue\>](https://github.com/mode51/Tungsten/wiki/Lockable-TValue-) except that you can specify an owner.  The Owner property can be set during construction and after.  This can be done manually.  Or you can use the static class PropertyHostMethods which exposes a static method called InitializeProperties.  This method uses reflection to find all properties and fields and then sets the Owner to the specified value.  Using reflection is slower, but sometimes speed isn't the issue (and for most scenarios, it's probably not noticeable).

# Use

    public class MyClass
    {
        private Property<MyClass, int> _someInt = new Property<MyClass, int>();
        public MyClass()
        {
            PropertyHostMethods.InitializeProperties(this);
            _someInt.Value = 5;
        }
    }
