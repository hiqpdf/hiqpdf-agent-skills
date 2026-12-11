# HTML to image: complete API surface

Generated from the XML documentation shipped in the HiQPdf Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## HtmlToImage

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_HtmlToImage.htm

This class offers the necessary methods to create a raster image from a web page at given URL or from a HTML string. The generated image can be saved into a memory buffer or into a file. The HTML to PDF conversion features require installing the corresponding core runtime in addition to the core library. It is recommended to use at least the HTML to PDF Converter NuGet package (or a meta-package depending on it) which provides the correct dependencies for all the HTML conversion features in the core library.

### Properties

- `AfterLoadJavaScript`: A JavaScript code to execute immediately after the page was loaded. It can be used to automatically click buttons or for other operations before conversion. By default this property is null
- `AllowInsecureContent`: Allows loading insecure HTTP content in secure HTTPS pages. The default value is false
- `Authentication`: The object exposed by this propery encapsulates a username and a password that can be used to access web pages requiring HTTP authentication
- `AutoResizeBrowserHeight`: Controls if the browser will be automatically resized to the HTML content height. The auto resized height is limited by the MaxBrowserHeight property. This is useful to render web pages which load only the content which is visible in browser viewport. The default value is false
- `BlockedHosts`: A list of hosts the converter is not allowed to access when loading the page and its resources. An entry also blocks the subdomains of the host. Hosts are compared by name, so blocking an IP address does not block the host names that resolve to it.
- `BrowserHeight`: The browser window height in pixels. The default height is 2048 pixels
- `BrowserWidth`: The browser window width in pixels. The default width is 1024 pixels
- `ConvertEntirePage`: Controls if the entire HTML page content will be converted to image or only the viewport specified by the BrowserWidth and BrowserHeight properties. The converted content is limited by the MaxBrowserHeight property. The default value is true
- `ConvertEntirePageMode`: The content loading mode used by the HTML to Image converter. This flag has effect only if ConvertEntirePage is also true. The default mode is Browser
- `ConvertedElementsSelector`: Gets or sets the CSS selector used to identify the elements to include in the image. If this is not set or matches no elements, the entire HTML document will be converted
- `DisableWebSecurity`: Disables web security features such as CORS and same-origin policy. The default value is false
- `EnableElevatedRendering`: Enables the HTML renderer to inherit the elevated privileges of the application using the library when the application is running elevated on Windows. The default value is true
- `EnableSiteIsolation`: Enables site isolation, which renders the frames of a page that come from different sites in separate processes. The default value is false
- `EnableSoftwareGpuRendering`: When set to true, hardware GPU rendering is disabled and software rendering is used for both general page rendering and WebGL content. When set to false, hardware GPU rendering is allowed and is further controlled by HtmlToImage.GpuRenderingEnabled and HtmlToImage.GpuCompositingEnabled. The default value is false
- `EncodeHttpPostFields`: When true (default), the converter applies application/x-www-form-urlencoded encoding to the keys and values in the HtmlToImage.HttpPostFields collection when building the POST request body: spaces are encoded as '+' and reserved characters are percent-encoded. Set to false only if the keys and values are already form-urlencoded by the caller.
- `ExcludedElementsSelector`: Gets or sets the CSS selector used to identify elements that should be excluded from the image output. These elements will be hidden or removed based on configuration
- `GpuCompositingEnabled`: A flag indicating if hardware GPU compositing is enabled in the HTML to image converter. This property has effect only when HtmlToImage.EnableSoftwareGpuRendering is false. Hardware WebGL rendering may require both HtmlToImage.GpuRenderingEnabled and HtmlToImage.GpuCompositingEnabled to be enabled, depending on system and driver support. The default value is false
- `GpuRenderingEnabled`: A flag indicating if hardware GPU rendering is enabled in the HTML to image converter. This property has effect only when HtmlToImage.EnableSoftwareGpuRendering is false. The default value is false
- `HtmlLoadedTimeout`: The maximum time in seconds to wait for HTML document to be loaded. The default value is 120 seconds. An exception is thrown if the HTML document cannot be loaded in HtmlLoadedTimeout seconds
- `HtmlLoaderFilePath`: Sets the full path of the HTML loader file
- `HttpCookies`: A collection of HTTP cookies to be used when accessing a web page in HTML to Image converter. Each entry must contain a valid cookie name and a RFC 6265-encoded value.
- `HttpHeaders`: A collection of the HTTP headers to be used when accessing a web page in HTML to Image converter. Each entry must contain a valid HTTP header name and a printable ASCII value.
- `HttpPostFields`: A collection of HTTP POST fields to be used when accessing a web page in HTML to Image converter. Each entry contains a parameter key and value. By default the converter form-urlencodes the keys and values when building the POST body; see HtmlToImage.EncodeHttpPostFields if the values are already encoded. If the collection is not empty, the converter will make a POST request to the web page URL with the fields from this collection
- `IgnoreCertificateErrors`: Ignores certificate validation errors such as expired, self-signed or invalid certificates. The default value is false
- `LocalFilesEnabled`: This property controls if the converter can convert local file. The default value is true
- `LocalhostEnabled`: This property controls if the converter can convert URLs from localhost. The default value is true
- `MaxBrowserHeight`: The maximum browser height in pixels. Value 0 means unlimited. The default value is 32000 pixels
- `MaxJsRedirects`: Gets or sets the maximum number of JavaScript-initiated redirects to follow in the main frame after the initial page load and before starting image rendering. Set this value to 0 to disable following JavaScript redirects. The default value is 10
- `MediaType`: Controls the media type for which to render the HTML document. The default value is null and the rendering will be for 'screen' media
- `Proxy`: The network proxy used to load the HTML page and its resources. By default no proxy is set and the network settings of the system are used
- `RemoveExcludedElements`: Gets or sets a value indicating whether elements matched by ExcludedElementsSelector should be completely removed from the layout rather than just hidden. The default value is true
- `RemoveUnselectedElements`: Gets or sets a value indicating whether elements that are not matched by ConvertedElementsSelector should be completely removed from the layout rather than just hidden. The default value is true
- `RepeatHttpHeaders`: This property controls if the headers defined by the HttpHeaders property are also used when accessing the resources referenced by the web page, not only when accessing the web page. The default value is false
- `Resolution`: The resolution of the generated image in DPI. The image has the content size in pixels multiplied by Resolution / 96, with the layout of the page unchanged; PNG and JPEG files record the resolution. The default value is 96
- `RunJavaScript`: Controls if the JavaScript in the HTML document is executed. The default value of this property is true and the JavaScript is executed
- `TriggerMode`: The method of triggering the conversion
- `UncPathEnabled`: This property controls if the converter can convert files from local network. The default value is true
- `WaitAfterLoadJavaScript`: Controls if converter should wait the script from AfterLoadJavaScript to finish execution before continuing conversion. By default this property is false
- `WaitBeforeBrowserResize`: Controls if the WaitBeforeConvert delay is also used when the HTML content size is determined after the initial loading. This property applies only if the AutoResizeBrowserHeight flag is on. The default value is false
- `WaitBeforeConvert`: An additional time in seconds to wait before starting the conversion to allow more time to JavaScript to update the web page. The default value is 0
- `WaitForSelector`: Gets or sets the CSS selector of an element to wait for before starting the conversion. The conversion starts when the HTML document contains an element matching the selector and ends with a navigation timeout error if no such element appears. By default this property is null
- `WriteHtmlToFileBeforeConvert`: When true, the HTML string is first written to a temporary file before conversion. When false, the HTML string is passed directly to the converter without file system involvement. The default value is false

### Methods

- `ConvertHtmlToFile`: Converts a HTML code to an image in requested format using the base URL to resolve the external references found in HTML. A new instance of HtmlToImage must be created for each call to this method
- `ConvertHtmlToFileAsync`: Asynchronously converts a HTML code to an image in requested format using the base URL to resolve the external references found in HTML. A new instance of HtmlToImage must be created for each call to this method
- `ConvertHtmlToMemory`: Converts a HTML code to an image in requested format using the base URL to resolve the external references found in HTML. A new instance of HtmlToImage must be created for each call to this method
- `ConvertHtmlToMemoryAsync`: Asynchronously converts a HTML code to an image in requested format using the base URL to resolve the external references found in HTML. A new instance of HtmlToImage must be created for each call to this method
- `ConvertUrlToFile`: Converts the HTML document from the given URL to an image file in requested format. A new instance of HtmlToImage must be created for each call to this method
- `ConvertUrlToFileAsync`: Asynchronously converts the HTML document from the given URL to an image file in requested format. A new instance of HtmlToImage must be created for each call to this method
- `ConvertUrlToMemory`: Converts the HTML document from the given URL to an image in requested format. A new instance of HtmlToImage must be created for each call to this method
- `ConvertUrlToMemoryAsync`: Asynchronously converts the HTML document from the given URL to an image in requested format. A new instance of HtmlToImage must be created for each call to this method

## ImageType

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_ImageType.htm

The possible image formats

### Fields and values

- `Jpeg`: JPEG format
- `Png`: PNG format
- `Webp`: Webp format

## ConvertEntirePageMode

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_ConvertEntirePageMode.htm

The modes used to convert the entire HTML page to image

### Fields and values

- `Browser`: Browser mode
- `Custom`: Custom mode
