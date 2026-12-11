---
name: hiqpdf-next-html-loading
description: "Configure the way HiQPdf Next retrieves the HTML: authentication, cookies, custom HTTP headers, the GET and POST methods, HTTP and SOCKS5 proxy servers with authentication and hosts that bypass the proxy, the current ASP.NET session, local files, UNC paths, localhost, lazy images, web fonts, redirects and the navigation timeout."
---

# HiQPdf Next: how the HTML page is loaded

Several kinds of authentication can protect a web page that has to be converted. Integrated Windows Authentication, Forms Authentication and custom Login pages are the methods met most often. Each of these authentication types can be resolved by HiQPdf HTML to PDF Converter.

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`HttpAuthentication`**: Holds the username and the password with which the different types of HTTP authentication are resolved
- **`KeyValue`**: A pair made of a key and a value
- **`KeyValueCollection`**: A collection whose items are KeyValue objects
- **`LazyImagesLoadMode`**: An enumeration with the options available for the loading mode of lazy images
- **`NetworkProxy`**: The network proxy through which the HTML page and its resources are loaded. It takes effect when a host is set and NetworkProxy.Protocol differs from ProxyProtocol.None
- **`ProxyProtocol`**: Which protocol the network proxy has; this proxy loads the HTML page and its resources

Types: 6. Public members: 19. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

To use a proxy server, configure the `NetworkProxy` object found at `HtmlToPdf.Proxy` or `HtmlToImage.Proxy`.
Set `Protocol` to `ProxyProtocol.Http` or `Socks5`, then `Host` and `Port`. An HTTP proxy that asks for
authentication also needs `Username` and `Password`. List in `ExcludedHosts` the hosts that must be reached directly.
When no proxy is set, the system network settings apply.

## Converting HTML pages that require authentication

### Code sample - set the authentication options explicitly

```csharp
// Create the HTML to PDF converter
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();
// Set authentication options
htmlToPdfConverter.Authentication.Username = username;
htmlToPdfConverter.Authentication.Password = password;

// Create the HTML to Image converter
HtmlToImage htmlToImageConverter = new HtmlToImage();
// Set authentication options
htmlToImageConverter.Authentication.Username = username;
htmlToImageConverter.Authentication.Password = password;
```

### Code sample - set the Forms Authentication cookie explicitly

```csharp
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

// Add the authentication cookie to request
htmlToPdfConverter.HttpCookies.Add(AuthCookieName, AuthCookieValue);

htmlToPdfConverter.ConvertUrlToMemory(urlToConvert);
```

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/authentication-handling.htm

## Sending cookies with the request for the HTML page

HTTP cookies can be sent with the request that HiQPdf HTML to PDF Converter makes for the HTML page. To have cookies used when the page to convert is requested, put them in the `HtmlToPdf.HttpCookies` collection.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/custom-http-cookies.htm

## Sending HTTP headers with the request for the HTML page

HTTP headers can be sent as well with the request that HiQPdf HTML to PDF Converter makes for the HTML page. Several standard HTTP headers give the web server important information about what the browser can do: the content type, encoding and language it accepts, the connection mode and the user agent.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/custom-http-headers.htm

## Requesting an HTML page with the GET and POST HTTP methods

Both the GET and the POST HTTP methods are available in HiQPdf HTML to PDF Converter for requesting an HTML page. Unless you choose otherwise, the converter requests the page with GET. With GET, the parameters can be passed in the query string. With POST, the parameters are sent in the form of the HTTP request.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/http-get-and-post.htm

## Converting an HTML page to PDF within the same session

A different page of the same application can be converted with HiQPdf HTML to PDF Converter. Values entered in the HTML form are carried over to that other HTML page, which uses them when it is converted to PDF.

### Code sample - show the session variables in the converted HTML page

```html
@model HiQPdf_Next_AspNetDemo.Models.HTML_to_PDF.Convert_Page_in_Same_Session_ViewModel
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <base href="@Url.Content("~/")" />
    <link href="styles/styles.css" type="text/css" rel="stylesheet">
    <title>Display Session Variables</title>
</head>
<body>
    <div>
        <b style="font-size: 16px">The session variables</b><br />
        <br />
        <b>First Name:</b>&nbsp;<span id="firstNameLabel">@Model.FirstName</span><br />
        <b>Last Name:</b>&nbsp;<span id="lastNameLabel">@Model.LastName</span><br />
        <b>Gender:</b>&nbsp;<span id="genderLabel">@((Model.Gender == "Male") ? "Male" : "Female")</span><br />
        <b>I have a car:</b>&nbsp;<span id="haveCarLabel">@(Model.HaveCar ? "Yes" : "No")</span><br />
        <div id="carTypePanel" style="display : @(Model.HaveCar ? "inline" : "none")">
            <b>Car Type:</b>&nbsp;<span id="carTypeLabel">@Model.CarType</span><br />
        </div>
        <b>Comments:</b>&nbsp;<span id="commentsLabel">@Model.Comments</span><br />
    </div>
</body>
</html>
```

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/transfer-html-form-values.htm

## Converting HTML that uses web fonts to PDF

Web fonts are fully supported by HiQPdf HTML to PDF Converter. An HTML page refers to web fonts through @font-face rules, so the computer that runs the converter does not need them installed. The fonts are downloaded by the converter automatically and then used in the PDF document it generates.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/web-fonts.htm

## Converting HTML through a proxy server

The HTML page and its resources can be loaded by HiQPdf HTML to PDF Converter through a proxy server of the HTTP or SOCKS5 kind. To configure the proxy, use the `NetworkProxy` object that the `HtmlToPdf.Proxy` property exposes. No proxy is set by default; in that case the system network settings are used.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-html-through-proxy.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
