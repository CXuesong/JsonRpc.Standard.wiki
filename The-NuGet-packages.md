To install the core library of JsonRpc.Standard, run the following command with .NET CLI
```powershell
dotnet add package CXuesong.JsonRpc.Common
```
Though most of the following packages have dependency on Common package, it's recommended that you manually install this package to ensure you get the latest update.

To make use of dynamic proxy to build client-side JSON RPC implementations from your stub abstract class or interface (since v0.4),
```powershell
dotnet add package CXuesong.JsonRpc.DynamicProxy
```

To implement or consume JSON-RPC methods over Streams, especially if you are working with [Language Server Protocol](https://github.com/Microsoft/language-server-protocol),
```powershell
dotnet add package CXuesong.JsonRpc.Streams
```

To implement JSON-RPC methods over HTTP on ASP.NET Core,
```powershell
dotnet add package CXuesong.JsonRpc.AspNetCore
```

To consume JSON-RPC methods over HTTP,
```powershell
dotnet add package CXuesong.JsonRpc.Http
```

To implement/consume JSON-RPC methods over WebSocket, with the help of `CXuesong.JsonRpc.Streams`,
```powershell
dotnet add package CXuesong.JsonRpc.WebSockets
```

## Obsoleted packages
* `CXuesong.JsonRpc.Standard` has been superseded by `CXuesong.JsonRpc.Commons` since v0.5.0.
* Looking for `CXuesong.JsonRpc.Dataflow`? Well, unfortunately it has been abandoned since v0.3.0.