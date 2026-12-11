# Loading the HTML page: complete API surface

Generated from the XML documentation shipped in the HiQPdf Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## HttpAuthentication

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_HttpAuthentication.htm

Encapsulates a username and a password to resolve various types of HTTP authentication

### Properties

- `Password`: The password used in authentication process
- `Username`: The username used in authentication process

## KeyValue

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_KeyValue.htm

Represents a key value pair

### Properties

- `Key`: Gets or sets the pair key
- `Value`: Gets or sets the pair value

## KeyValueCollection

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_KeyValueCollection.htm

Represents a collection of KeyValue objects

### Properties

- `Count`: Gets the number of pairs in collection

### Methods

- `Add`: Adds a key value pair to collection
- `GetByIndex`: Retrieves the key value pair at the given index in collection
- `GetByKey`: Retrieves the key value pair having a given key

## LazyImagesLoadMode

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_LazyImagesLoadMode.htm

This enumeration defines the possible options for the lazy image loading mode

### Fields and values

- `Browser`: Browser mode
- `Custom`: Custom mode

## NetworkProxy

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_NetworkProxy.htm

The network proxy used to load the HTML page and its resources. The proxy is used when NetworkProxy.Protocol is not ProxyProtocol.None and a host is set

### Properties

- `ExcludedHosts`: The hosts accessed directly, without the proxy. An entry can be a host name, an IP address, a domain with its subdomains ("*.example.com") or a CIDR range ("10.0.0.0/8"). The local machine is always accessed directly
- `Host`: The host name or the IP address of the proxy
- `Password`: The password sent when a HTTP proxy requires authentication
- `Port`: The port number of the proxy
- `Protocol`: The protocol of the proxy. The default value is ProxyProtocol.None
- `Username`: The username sent when a HTTP proxy requires authentication

## ProxyProtocol

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_ProxyProtocol.htm

The protocol of the network proxy used to load the HTML page and its resources

### Fields and values

- `Http`: A HTTP proxy
- `None`: No proxy is set in the converter and the network settings of the system are used
- `Socks5`: A SOCKS5 proxy
