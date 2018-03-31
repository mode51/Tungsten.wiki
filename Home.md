Welcome to the Tungsten wiki!

This library is named after the element Tungsten.  The symbol for Tungsten is W, so to make for quicker typing, the root namespace for Tungsten is W.

Please note that Tungsten is a work in progress and this documentation may not be up to date or may be incomplete.

#### Tungsten Classes
* [CallResult](CallResult) -can be used to return true/false, an exception and even custom data from a function
* [LockableSlim](LockableSlim) - lightweight class wrapping a value in a thread-safe manner
* [Lockable](Lockable) - extends [LockableSlim](LockableSlim) with additional functionality
* [PropertySlim](PropertySlim) - extends [Lockable](Lockable) with additional functionality and adds support for INotifyPropertyChanged
* [Property](Property) - extends [PropertySlim](PropertySlim) with additional functionality

* [ThreadMethod](ThreadMethod) - easy background threading using a long-running-task
* [MonitorLocker](MonitorLocker) - provides resource locking via System.Threading.Monitor
* [ReaderWriterLocker](ReaderWriterLocker) - provides resource locking via System.Threading.ReaderWriterLock
* [SemaphoreSlimLocker](SemaphoreSlimLocker) - provides resource locking via System.Threading.SemaphoreSlim
* [SpinLocker](SpinLocker) - provides resource locking via System.Threading.SpinLock
* [Disposer](Disposer) - helps with implementing thread-safe support for IDisposable
