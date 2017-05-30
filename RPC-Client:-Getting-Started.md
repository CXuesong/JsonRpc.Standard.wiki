This page covers the topic on how to consume the JSON-RPC API using JsonRpc.Standard client-side library with C#. For a rudimentary client utility to send JSON-RPC calls in JS, see [WebTestApplication/wwwroot/js/jsonrpc.js](https://github.com/CXuesong/JsonRpc.Standard/blob/master/WebTestApplication/wwwroot/js/jsonrpc.js).

## Using `JsonRpcClient`
The process of sending a JSON-RPC request and receiving its response is as follows

Depending on the channel you choose to send and receive the messages, you may want to use different implementation of `JsonRpcClientHandler`, and pass it into the constructor of `JsonRpcClient`.
* 

## Using dynamic-implemented proxy builder
