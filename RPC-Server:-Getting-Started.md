This page will provide guidance on how to implement your own JSON-RPC server.

The following diagram describes how JsonRpc.Standard framework handles the incoming JSON-RPC [`Request`s](http://www.jsonrpc.org/specification#request_object).

![server-uml-seq](https://github.com/CXuesong/JsonRpc.Standard/blob/gh-pages/images/server-uml-seq.png)

Basically, an implementation of `JsonRpcServerHandler`will monitor for incoming requests, and when a request has reached, it transfers it to `IJsonRpcServiceHost`, which will dispatch the request, and return the result. Finally, `JsonRpcServerHandler` will transmit the response, if needed.