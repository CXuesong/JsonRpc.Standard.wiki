This page will provide guidance on how to implement your own JSON-RPC server.

The following diagram describes how JsonRpc.Standard framework handles the incoming JSON-RPC [`Request`s](http://www.jsonrpc.org/specification#request_object).

![server-uml-seq](https://github.com/CXuesong/JsonRpc.Standard/blob/gh-pages/images/server-uml-seq.png)

Basically, an implementation of `JsonRpcServerHandler`will monitor for incoming requests, and when a request has reached, it transfers it to `IJsonRpcServiceHost`, which will dispatch the request, and return the result. Finally, `JsonRpcServerHandler` will transmit the response, if needed.

Though there're a lot of interfaces on the diagram, most of them has corresponding default implementations, and you only have to implement IJsonRpcService class.

## Write a service class
It's somewhat like the implementation of a `Controller` in ASP.NET. You need to derive a class from `JsonRpcService`, write your methods, and mark them either as a request or a notification with `JsonRpcMethodAttribute`.
```c#
public class LibraryService : JsonRpcService
{

    // The service instance is transcient. You cannot persist state in such a class.
    // So we need session.
    private LibrarySessionFeature Session => RequestContext.Features.Get<LibrarySessionFeature>();

    [JsonRpcMethod]
    public Book GetBook(string isbn, bool required = false)
    {
        var book = Session.Books.FirstOrDefault(b => AreIsxnEqual(b.Isbn, isbn));
        if (required && book == null)
            throw new JsonRpcException(new ResponseError(1000, $"Cannot find book with ISBN:{isbn}."));
        return book;
    }

    [JsonRpcMethod]
    public ResponseError PutBook(Book book)
    {
        // Yes, you can just throw an ordinary Exception… Though it's not recommended.
        if (book == null) throw new ArgumentNullException(nameof(book));
        if (string.IsNullOrEmpty(book.Isbn))
            return new ResponseError(1001, $"Missing Isbn field of the book: {book}.");
        var index = Session.Books.FindIndex(b => AreIsxnEqual(b.Isbn, book.Isbn));
        if (index > 0)
            Session.Books[index] = book;
        else
            Session.Books.Add(book);
        return null;
    }

    [JsonRpcMethod]
    public IEnumerable<string> EnumBooksIsbn()
    {
        return Session.Books.Select(b => b.Isbn);
    }

    [JsonRpcMethod(IsNotification = true)]
    public void Terminate()
    {
        Session.StopServer();
    }

    private bool AreIsxnEqual(string x, string y)
    {
      	// ...
    }
}
```
