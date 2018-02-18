To install the core library of JsonRpc.Standard, run the following command in the Package Manager Console
```powershell
Install-Package CXuesong.JsonRpc.Standard -Pre
```

To make use of dynamic proxy to build client-side JSON RPC implementations from your stub abstract class or interface (since v0.4),
```powershell
Install-Package CXuesong.JsonRpc.DynamicProxy -Pre
```

To implement or consume JSON-RPC methods over Streams, especially if you are working with [Language Server Protocol](https://github.com/Microsoft/language-server-protocol),
```powershell
Install-Package CXuesong.JsonRpc.Streams -Pre
```

To implement JSON-RPC methods over HTTP on ASP.NET Core,
```powershell
Install-Package CXuesong.JsonRpc.AspNetCore -Pre
```

To consume JSON-RPC methods over HTTP,
```powershell
Install-Package CXuesong.JsonRpc.Http -Pre
```

Looking for `CXuesong.JsonRpc.Dataflow`? Well, unfortunately it has been abandoned since v0.3.0.
