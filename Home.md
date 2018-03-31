Welcome to the Tungsten wiki!

This library is named after the element Tungsten.  The symbol for Tungsten is W, so to make for quicker typing, the root namespace for Tungsten is W.

Please note that Tungsten is a work in progress and this documentation may not be up to date or may be incomplete.

##### Tungsten.ArrayMethods
* [ArrayMethods](ArrayMethods) - additional methods for arrays (Peek, Take, Trim, Append, Insert)

##### Tungsten.As
* [AsExtensions](AsExtensions) - various extension methods to convert, compress and encrypt

##### Tungsten.CallResult
* [CallResult](CallResult) - use as a return value to return true/false, an exception and custom data

##### Tungsten.Console
* [ConsoleStringExtensions](ConsoleStringExtensions) - several methods to write text to System.Console

##### Tungsten.Encryption
* [RSA](RSA) - easily encrypt/decrypt data with RSA encryption

##### Tungsten.EventTemplate
* [EventTemplate](EventTemplate) - an alternate method for exposing and using events

##### Tungsten.From
* [FromExtensions](FromExtensions) - various extension methods to convert, decompress and decrypt

##### Tungsten.Lockable
* [LockableSlim](LockableSlim) - lightweight class wrapping a value in a thread-safe manner
* [Lockable](Lockable) - extends [LockableSlim](LockableSlim) with additional functionality

##### Tungsten.Logging
* [Logging](Logging) - extensible method for logging information

##### Tungsten.Net
* [TcpClient](TcpClient) - a simplified Tcp client (designed to be used with TcpHost, but it's not required)
* [TcpHost](TcpHost) - the server-side component for hosting connections from TcpClient clients
* [SecureTcpClient](SecureTcpClient) - extends TcpClient with assymetric encryption (must be used with SecureTcpHost)
* [SecureTcpHost](SecureTcpHost) - the server-side component for hosting connections from SecureTcpClient clients

##### Tungsten.Property
* [Property](Property) - extends [PropertySlim](PropertySlim) with additional functionality
* [PropertySlim](PropertySlim) - extends [Lockable](Lockable) with support for INotifyPropertyChanged

##### Tungsten.Threading
* [Thread](Thread) - exposes four Sleep methods to use instead of System.Threading.Thread.Sleep()
* [ThreadMethod](ThreadMethod) - easy background threading using a long-running-task

##### Tungsten.Threading.Lockers
* [Disposer](Disposer) - helps with implementing thread-safe support for IDisposable
* [MonitorLocker](MonitorLocker) - provides resource locking via System.Threading.Monitor
* [ReaderWriterLocker](ReaderWriterLocker) - provides resource locking via System.Threading.ReaderWriterLock
* [SemaphoreSlimLocker](SemaphoreSlimLocker) - provides resource locking via System.Threading.SemaphoreSlim
* [SpinLocker](SpinLocker) - provides resource locking via System.Threading.SpinLock
