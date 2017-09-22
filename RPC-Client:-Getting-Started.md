This page covers the topic on how to consume the JSON-RPC API using JsonRpc.Standard client-side library with C#. For a rudimentary client utility to send JSON-RPC calls in JS, see [WebTestApplication/wwwroot/js/jsonrpc.js](https://github.com/CXuesong/JsonRpc.Standard/blob/master/WebTestApplication/wwwroot/js/jsonrpc.js).

## Using `JsonRpcClient`
The process of sending a JSON-RPC request and receiving its response is as follows
![client-uml-seq](https://github.com/CXuesong/JsonRpc.Standard/blob/gh-pages/images/client-uml-seq.png)

Depending on the channel you choose to send and receive the messages, you may want to use different implementation of `JsonRpcClientHandler`, and pass it into the constructor of `JsonRpcClient`.
* Use `StreamRpcClientHandler` in `JsonRpc.Streams` for JSON-RPC calls over `Stream`s/`TextReader`s/`TextWriter`s.
* Use `HttpRpcClientHandler` in `JsonRpc.Http` for JSON-RPC calls over HTTP.

Suppose there is a JSON-RPC API endpoint located at `http://example.org/json-rpc`, here is how we call its method
```c#
using (var handler = new HttpRpcClientHandler
{
    EndpointUrl = "http://example.org/json-rpc"
})
{
    var client = new JsonRpcClient(clientHandler);
    var response = await client.SendRequestAsync("add", JToken.FromObject(new { x = 10, y = 15 }), CancellationToken.None);
    Console.WriteLine(response.ToString());
}
```
We may expect some output like
```
{"version":"2.0","id":"123456#1","result":25}
```
## Using dynamic-implemented proxy builder
There is another way to invoke JSON-RPC methods, and this is where the magic happens :D

First, you need to write a stub interface (or abstract class, since v0.4) for your RPC methods of interest.
```c#
public interface IExampleStub
{
    [JsonRpcMethod("add")]
    Task<int> AddAsync(int x, int y, CancellationToken ct = default(CancellationToken));
    [JsonRpcMethod]
    int Add(int x, int y);
    [JsonRpcMethod(IsNotification = true)]
    Task CancelRequest(MessageId requestId);
}
```

You can either declare the methods as synchronous (returns `void` or something) or asynchronous (returns `Task` or `Task<T>`) depending on your own, then mark all the methods with `JsonRpcMethodAttribute`. The `CancellationToken` passed into the methods are used to cancel the request.

After that, you can build a proxy class that implements this stub interface with JSON-RPC requests.
```c#
using (var handler = new HttpRpcClientHandler
{
    EndpointUrl = "http://example.org/json-rpc"
})
{
    var client = new JsonRpcClient(clientHandler);
    var builder = new JsonRpcProxyBuilder
    {
        ContractResolver = new JsonRpcContractResolver
        {
            NamingStrategy = new CamelCaseJsonRpcNamingStrategy(),
            ParameterValueConverter = new CamelCaseJsonValueConverter()
        }
    };
    var proxy = builder.CreateProxy<IExampleStub>(client);
    try
    {
        var result = await proxy.AddAsync(10, 15);
        Console.WriteLine(result);
    } catch (JsonRpcRemoteException ex)
    {
        // remote exceptions; e.g. method not found
    } catch (JsonRpcClientException ex)
    {
        // other client-side exceptions
    }
}
```
Now you're invoking RPC methods in the way of invoking an implemented interface.

For more examples on JSON-RPC service stub, see [UnitTestProject1/Helpers/TestJsonRpcService.cs](https://github.com/CXuesong/JsonRpc.Standard/blob/master/UnitTestProject1/Helpers/TestJsonRpcService.cs). There are also a lot of stub interfaces in [LanguageServer.VsCode/Contracts/Client folder in LanguageServer.NET](https://github.com/CXuesong/LanguageServer.NET/tree/master/LanguageServer.VsCode/Contracts/Client).

## Request cancellation
While you may cancel a request on the client side (imagine how you cancel a HTTP request), there is actually no convention on how to cancel a request in JSON-RPC specification. This sometimes can be a problem, especially if you're using some Stream-based channel to transmit JSON-RPC messages. Though in some situations, there is a convention on it (e.g. [`$/cancelRequest` notification in LSP](https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md#cancelRequest)), virtually there is no unified way to notify the server about the cancellation. Thus, `JsonRpcClient` offers an event named `RequestCancelling`, which is raised whenever a `SendAsync` or `SendxxxxAsync` method is cancelled. You may implement your own cancellation notification login in its event handler. For example, this snippet taken from `UnitTestProject1.ClientTests.ctor`, provides an implementation that whenever a request has been cancelled from the client, the client will automatically send a `cancelRequest` notification to the server.
```c#
handler = new JsonRpcDirectHandler(serviceHost);
client = new JsonRpcClient(handler);
client.RequestCancelling += (_, e) =>
{
    ((JsonRpcClient) _).SendNotificationAsync("cancelRequest", JToken.FromObject(new {id = e.RequestId}),
        CancellationToken.None);
};
```