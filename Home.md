Welcome to the Tungsten wiki!

This library is named after the element Tungsten.  The symbol for Tungsten is W, so to make for quicker typing, the root namespace for Tungsten is W.

Please note that this documentation is a work in progress and incomplete.

##### Tungsten.ArrayMethods
* [ArrayMethods](ArrayMethods) - additional methods for arrays (Peek, Take, Trim, Append, Insert)

##### Tungsten.As
* [AsExtensions](AsExtensions) - various extension methods to convert, compress and encrypt

##### Tungsten.CallResult
* [CallResult](CallResult) - use as a return value to return true/false, an exception and custom data

##### Tungsten.Console
* [ConsoleStringExtensions](ConsoleStringExtensions) - several methods to write text to System.Console

##### Tungsten.Encryption
* [RSAMethods](RSAMethods) - static methods for RSA encryption
* [RSA](RSA) - easily encrypt/decrypt data with RSA encryption

##### Tungsten.EventTemplate
* [EventTemplate](EventTemplate) - an alternate method for exposing and using events

##### Tungsten.From
* [FromExtensions](FromExtensions) - various extension methods to convert, decompress and decrypt

##### Tungsten.IO.Pipes
* [PipeClient](PipeClient) - a named pipe client class to make IPC easier (byte[] and Generics)
* [PipeHost](PipeHost) - hosts multiple PipeServers to support concurrent PipeClient connections

##### Tungsten.Lockable
* [LockableSlim](LockableSlim) - lightweight class wrapping a value in a thread-safe manner
* [Lockable](Lockable) - extends [LockableSlim](LockableSlim) with additional functionality

##### Tungsten.Logging
* [Logging](Logging) - simple yet extensible method for logging information

##### Tungsten.Net
* [Tcp.TcpClient](Tcp.TcpClient) - a simplified Tcp client (send/receive byte[])
* [Tcp.TcpHost](Tcp.TcpHost) - the server-side component for hosting connections from Tcp.TcpClient clients (send/receive byte[])
* [Tcp.Generic.TcpClient](Tcp.Generic.TcpClient) - a Generic version of Tcp.TcpClient (send/receive CLR types)
* [Tcp.Generic.TcpHost](Tcp.Generic.TcpHost) - a Generic version of Tcp.TcpHost (send/receive CLR types)
* [Tcp.SecureTcpClient](Tcp.SecureTcpClient) - extends Tcp.TcpClient with assymetric encryption (must be used with Tcp.SecureTcpHost)
* [Tcp.SecureTcpHost](Tcp.SecureTcpHost) - the server-side component for hosting connections from SecureTcpClient clients
* [Tcp.Generic.SecureTcpClient](Tcp.Generic.SecureTcpClient) - a Generic version of Tcp.SecureTcpClient (send/receive CLR types)
* [Tcp.Generic.SecureTcpHost](Tcp.Generic.SecureTcpHost) - a Generic version of Tcp.SecureTcpHost (send/receive CLR types)
* [Udp.UdpPeer](Udp.UdpPeer) - a Udp peer (send/receive byte[])
* [Udp.Generic.UdpPeer](Udp.Generic.UdpPeer) - a Udp peer (send/recieve CLR types)
* [RPC.Client](RPC.Client) - client for making calls on a remote RPC.Server
* [RPC.Server](RPC.Server) - server for hosting an API which can be invoked via calls from an RPC.Client

##### Tungsten.Property
* [Property](Property) - extends [PropertySlim](PropertySlim) with additional functionality
* [PropertySlim](PropertySlim) - extends [Lockable](Lockable) with support for INotifyPropertyChanged

##### Tungsten.SolitaryApplication
* [SolitaryApplication](SolitaryApplication) - a helper class which makes it easy to disallow concurrent application instances

##### Tungsten.Threading
* [Thread](Thread) - exposes four Sleep methods to use instead of System.Threading.Thread.Sleep()
* [ThreadMethod](ThreadMethod) - easy background threading using a long-running-task

##### Tungsten.Threading.Lockers
* [Disposer](Disposer) - helps with implementing thread-safe support for IDisposable
* [MonitorLocker](MonitorLocker) - provides resource locking via System.Threading.Monitor
* [ReaderWriterLocker](ReaderWriterLocker) - provides resource locking via System.Threading.ReaderWriterLock
* [SemaphoreSlimLocker](SemaphoreSlimLocker) - provides resource locking via System.Threading.SemaphoreSlim
* [SpinLocker](SpinLocker) - provides resource locking via System.Threading.SpinLock

