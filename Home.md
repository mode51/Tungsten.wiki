Welcome to the Tungsten wiki!

This library is named after the element Tungsten.  The symbol for Tungsten is W, so to make for quicker typing, the root namespace for Tungsten is W.

Please note that Tungsten is a work in progress and this documentation may not be up to date or may be incomplete.

Some of the more useful classes are:
# Tungsten Classes
* [Lockable](Lockable)
    * A generic class wrapping a value in a thread-safe manner
* [Property](Property)
    * Extends Lockable with additional functionality (such as events and INotifyPropertyChanged)
    * May be self-owned or a child of a parent object (such as PropertyHost)
* [CallResult](CallResult) - A class which can be used to return true/false, an exception and even custom data from a function
