Welcome to the Tungsten wiki!

This library is named after the element Tungsten.  The symbol for Tungsten is W, so to make for quicker typing, the root namespace for Tungsten is W.

# Tungsten Classes
* [Lockable\<TValue\>()](Lockable-TValue)
    * A thread-safe value
* [PropertyChangedNotifier()](PropertyChangedNotifier)
    * A base class implementation for INotifyPropertyChanged
* [Property\<TValue\>()](Property-TValue)
    * A thread-safe class for handling value updates
* [Property\<TOwner, TValue\>()](Property-TOwner,-TValue)
    * A thread-safe class for handling value updates for a Property that has an owner
* [PropertyMethods](PropertyHost)
    * A base class facilitating the PropertyHostMethods static methods
* [PropertyHostNotifier]
    * Combines the functionality of PropertyHost and PropertyChangedNotifier into one class
* [InvokeExtensions](InvokeExtensions) - A static class exposing InvokeEx extension methods (to ease InvokeRequired handling)
* [CallResult](CallResult) - A non-generic class which can be used to return true/false and an exception from a function
* [CallResult\<TResult\>](CallResult-TResult) - Like CallResult except that you can also specify a result
