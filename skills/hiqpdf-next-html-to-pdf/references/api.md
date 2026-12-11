# HTML to PDF: complete API surface

Generated from the XML documentation shipped in the HiQPdf Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## HtmlToPdf

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_HtmlToPdf.htm

This class is the main class of the HTML to PDF Converter which offers the necessary methods to create a PDF document from a web page at given URL or from a HTML string. The generated PDF document can be saved into a memory buffer or into a file. A new converter uses the layout set by FitBrowserWindowToPage: A4 pages in portrait orientation, with the HTML laid out as in a 1024 pixel browser window and scaled to the page width. The other layout methods change it. The HTML to PDF conversion features require installing the corresponding core runtime in addition to the core library. It is recommended to use at least the HTML to PDF Converter NuGet package (or a meta-package depending on it) which provides the correct dependencies for all the HTML conversion features in the core library.

### Properties

- `AfterLoadJavaScript`: A JavaScript code to execute immediately after the page was loaded. It can be used for example to simulat a button click in HTML page before conversion. The default value is null
- `AllowInsecureContent`: Allows loading insecure HTTP content in secure HTTPS pages. The default value is false
- `Authentication`: The object exposed by this propery encapsulates a username and a password that can be used to access web pages requiring HTTP authentication
- `AutoResizeBrowserHeight`: Controls if the browser will be automatically resized to the HTML content height. The auto resized height is limited by the MaxBrowserHeight property. This is useful to render web pages which load only the content which is visible in browser viewport. The default value is false
- `AutoResizeBrowserWidth`: A flag indicating whether the browser window grows to the width of the HTML content when the content is wider than the window, so that the whole content fits the page instead of being scaled down or cut by the browser. The default value is true
- `BlockedHosts`: A list of hosts the converter is not allowed to access when loading the page and its resources. An entry also blocks the subdomains of the host. Hosts are compared by name, so blocking an IP address does not block the host names that resolve to it.
- `BrowserHeight`: The browser window height, in pixels. The default height is 2048 pixels. A page as tall as the content does not depend on this value.
- `BrowserWidth`: Gets or sets the width of the browser window in pixels. The HTML is loaded and laid out in this window, then printed to the PDF page. When the width is not set, it is computed at conversion time from the page layout and the zoom. Setting a value ends the automatic layout of the layout methods: the value is used as it is, until a layout method is called again. The default value is 1024
- `BrowserZoom`: Gets or sets the zoom percentage, from 10 to 200, decimals allowed, like the zoom of a browser when it prints: a lower zoom fits more content on a page, at a smaller size. When the zoom is not set, it is computed at conversion time from the page layout and the browser window width. Setting a value ends the automatic layout of the layout methods: the value is used as it is, until a layout method is called again. The default value is 100
- `ConversionInfo`: Gets detailed information about the HTML to PDF conversion process, including the number of pages inserted before and after the HTML content, the number of pages generated from the HTML, and the total page count in the final PDF document. This property is populated only after a conversion operation completes.
- `ConvertedElementsSelector`: Gets or sets the CSS selector used to identify the elements to include in the PDF. If this is not set or matches no elements, the entire HTML document will be converted
- `DisableWebSecurity`: Disables web security features such as CORS and same-origin policy. The default value is false
- `Document`: The properties of the object exposed by this property control the content and the aspect of the generated PDF document
- `EnableElevatedRendering`: Enables the HTML renderer to inherit the elevated privileges of the application using the library when the application is running elevated on Windows. The default value is true
- `EnableSiteIsolation`: Enables site isolation, which renders the frames of a page that come from different sites in separate processes. The default value is false
- `EnableSoftwareGpuRendering`: When set to true, hardware GPU rendering is disabled and software rendering is used for both general page rendering and WebGL content. When set to false, hardware GPU rendering is allowed and is further controlled by HtmlToPdf.GpuRenderingEnabled and HtmlToPdf.GpuCompositingEnabled. The default value is false
- `EncodeHttpPostFields`: When true (default), the converter applies application/x-www-form-urlencoded encoding to the keys and values in the HtmlToPdf.HttpPostFields collection when building the POST request body: spaces are encoded as '+' and reserved characters are percent-encoded. Set to false only if the keys and values are already form-urlencoded by the caller.
- `ExcludedElementsSelector`: Gets or sets the CSS selector used to identify elements that should be excluded from the PDF output. These elements will be hidden or removed based on configuration
- `GpuCompositingEnabled`: A flag indicating if hardware GPU compositing is enabled in the HTML to PDF converter. This property has effect only when HtmlToPdf.EnableSoftwareGpuRendering is false. Hardware WebGL rendering may require both HtmlToPdf.GpuRenderingEnabled and HtmlToPdf.GpuCompositingEnabled to be enabled, depending on system and driver support. The default value is false
- `GpuRenderingEnabled`: A flag indicating if hardware GPU rendering is enabled in the HTML to PDF converter. This property has effect only when HtmlToPdf.EnableSoftwareGpuRendering is false. The default value is false
- `HtmlElementsInfo`: Gets the collection of HTML element metadata collected during conversion. Will be null if no data collection was triggered by HtmlToPdf.HtmlElementsInfoSelector
- `HtmlElementsInfoHiddenElementsSelector`: Gets or sets the CSS selector used to identify collected HTML elements that will be hidden in the generated PDF. If null or empty, no collected HTML elements are hidden. The default value is null
- `HtmlElementsInfoIncludeIFrames`: Gets or sets a value indicating whether HtmlToPdf.HtmlElementsInfoSelector is also applied to iframes. The default value is true
- `HtmlElementsInfoSelector`: Gets or sets the CSS selector used to identify HTML elements for metadata collection in the HtmlToPdf.HtmlElementsInfo object. If null or empty, element data will not be collected
- `HtmlLoadedTimeout`: The maximum time in seconds to wait for HTML document to be loaded. The default value is 120 seconds. An exception is thrown if the HTML document cannot be loaded in HtmlLoadedTimeout seconds
- `HtmlLoaderFilePath`: Sets the full path of the HTML loader file
- `HttpCookies`: A collection of HTTP cookies to be used when accessing a web page in HTML to PDF converter. Each entry must contain a valid cookie name and a RFC 6265-encoded value.
- `HttpHeaders`: A collection of the HTTP headers to be used when accessing a web page in HTML to PDF converter. Each entry must contain a valid HTTP header name and a printable ASCII value.
- `HttpPostFields`: A collection of HTTP POST fields to be used when accessing a web page in HTML to PDF converter. Each entry contains a parameter key and value. By default the converter form-urlencodes the keys and values when building the POST body; see HtmlToPdf.EncodeHttpPostFields if the values are already encoded. If the collection is not empty, the converter will make a POST request to the web page URL with the fields from this collection
- `IgnoreCertificateErrors`: Ignores certificate validation errors such as expired, self-signed or invalid certificates. The default value is false
- `LayoutMethod`: Gets the layout method in use: the last layout method called, or Manual after HtmlToPdf.BrowserZoom or HtmlToPdf.BrowserWidth was set. A new converter uses FitBrowserWindowToPage
- `LazyImagesLoadMode`: The lazy image loading mode used by the HTML to PDF converter. This flag has effect only if LoadLazyImages is also true. The default mode is Browser
- `LoadLazyImages`: A flag indicating whether the lazy images are loaded during the HTML to PDF conversion. By default, this property is set to true. For optimal performance, you can set this property to false
- `LocalFilesEnabled`: This property controls if the converter can convert local file. The default value is true
- `LocalhostEnabled`: This property controls if the converter can convert URLs from localhost. The default value is true
- `MaxBrowserHeight`: The maximum browser height in pixels. Value 0 means unlimited. The default value is 32000 pixels
- `MaxJsRedirects`: Gets or sets the maximum number of JavaScript-initiated redirects to follow in the main frame after the initial page load and before starting PDF rendering. Set this value to 0 to disable following JavaScript redirects. The default value is 10
- `MediaType`: Gets or sets the CSS media type used to render the HTML: "screen", the default, or "print". The print media type is also applied when PdfDocumentControl.RepeatTableHeaderFooter is true or when a header or footer hidden on some pages has PdfHtmlHeaderFooter.ReserveSpaceAlways set to false
- `Proxy`: The network proxy used to load the HTML page and its resources. By default no proxy is set and the network settings of the system are used
- `RemoveExcludedElements`: Gets or sets a value indicating whether elements matched by ExcludedElementsSelector should be completely removed from the layout rather than just hidden. The default value is true
- `RemoveUnselectedElements`: Gets or sets a value indicating whether elements that are not matched by ConvertedElementsSelector should be completely removed from the layout rather than just hidden. The default value is true
- `RepeatHttpHeaders`: This property controls if the headers defined by the HttpHeaders property are also used when accessing the resources referenced by the web page, not only when accessing the web page. The default value is false
- `RunJavaScript`: Controls if the JavaScript in the HTML document is executed. The default value of this property is true and the JavaScript is executed.
- `TriggerMode`: The method of triggering the conversion
- `UncPathEnabled`: This property controls if the converter can convert files from local network. The default value is true
- `WaitAfterLoadJavaScript`: Controls if converter should wait the script from AfterLoadJavaScript to finish execution before continuing conversion. By default this property is false
- `WaitBeforeBrowserResize`: Controls if the WaitBeforeConvert delay is also used when the HTML content size is determined after the initial loading. This property applies only if the AutoResizeBrowserHeight flag is on. The default value is false
- `WaitBeforeConvert`: An additional time in seconds to wait before starting the conversion to allow more time to JavaScript to update the web page. The default value is 0
- `WaitForSelector`: Gets or sets the CSS selector of an element to wait for before starting the conversion. The conversion starts when the HTML document contains an element matching the selector and ends with a navigation timeout error if no such element appears. By default this property is null
- `WriteHtmlToFileBeforeConvert`: When true, the HTML string is first written to a temporary file before conversion. When false, the HTML string is passed directly to the converter without file system involvement. The default value is false

### Methods

- `ConvertHtmlToFile`: Converts a HTML code to a PDF file. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertHtmlToFileAsync`: Asynchronously converts a HTML code to a PDF file. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertHtmlToMemory`: Converts a HTML code and produces a PDF document in a memory buffer. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertHtmlToMemoryAsync`: Asynchronously converts a HTML code and produces a PDF document in a memory buffer. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertUrlToFile`: Converts a HTML document from a given URL to a PDF file. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertUrlToFileAsync`: Converts a HTML document from a given URL to a PDF file. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertUrlToMemory`: Converts a HTML document from a given URL and produces a PDF document in a memory buffer. A new instance of HtmlToPdf must be created for each call to this method
- `ConvertUrlToMemoryAsync`: Asynchronously converts a HTML document from a given URL and produces a PDF document in a memory buffer. A new instance of HtmlToPdf must be created for each call to this method
- `FitBrowserWindowToPage`: Renders the HTML in a browser window of the given width and scales the result to fit the page width, reducing it on a page narrower than the window and enlarging it on a wider one. The scale is computed when the PDF is generated, from the page size, the orientation and the margins. To render at the page width without scaling, use LayoutAtPageWidth. This is the layout of a new converter, with an A4 page in portrait orientation and a 1024 pixel browser window The window grows to the content when the content is wider, see HtmlToPdf.AutoResizeBrowserWidth.
- `LayoutAtPageWidth`: Renders the HTML at the width of the page, without scaling, with the screen media type unless another media type is given. For HTML templates designed for a paper size, like invoices and reports The window keeps the width of the paper: HtmlToPdf.AutoResizeBrowserWidth is set to true.
- `PageWidthFromBrowserWindow`: The page width follows the browser window width and the HTML is rendered without scaling, one CSS pixel being 0.75 points, or drawn uniformly larger or smaller by the zoom, on a page as wide as the window at that zoom
- `PrintLikeChrome`: Renders the HTML the way the Chrome browser prints it to PDF: print media type, margins of 1 cm on each side and no background colors or images
- `SinglePageOfWidth`: Renders the HTML on a single page of the given width, as tall as the content. For receipts and tickets: 80 mm paper is 227 points, 58 mm paper is 164 points

## PdfDocumentControl

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfDocumentControl.htm

This class controls the properties of the PDF document generated by the HTML to PDF Converter. A reference to an object of this class is exposed by the HtmlToPdf.Document property of the HtmlToPdf class

### Properties

- `AutoResizePdfPageHeight`: When true, the PDF page is as tall as the HTML content, so the whole content is on one page; the page width comes from the page size or, when PdfDocumentControl.AutoResizePdfPageWidth is true, from the browser window. The browser window height is not used: the page is as tall as the content. The default value is false
- `AutoResizePdfPageWidth`: When true, the PDF page width follows the browser window width, HtmlToPdf.BrowserWidth times 0.75 points, and the HTML is drawn at HtmlToPdf.BrowserZoom, 100 percent unless set. The window width and the zoom are then not computed by the layout methods: the values set are used, 1024 pixels and 100 percent by default. Setting the property back to false restores the layout of the last layout method called. When false, the page has the size given by PdfDocumentControl.PageSize and the HTML is laid out for that page. PageWidthFromBrowserWindow sets this property to true; the other layout methods set it to false. To make the page follow the browser window, prefer calling PageWidthFromBrowserWindow, which also sets the window width and the zoom. The default value is false
- `Bookmarks`: The bookmarks added to the outline of the generated document, after the bookmarks created from the headings of the HTML document. The page numbers refer to the pages of the generated document, including the pages of the table of contents and of the PDF documents added before the HTML content, and the location in a page is given from the top left corner of the page
- `DigitalSignature`: The digital signature to apply to generated PDF document
- `DisplayHeaderFooter`: Indicates whether internal browser capabilities will be used to generate the header and footer based on the HeaderTemplate and FooterTemplate properties. This provides basic support for adding HTML with page numbering in the header and footer. For more advanced options, use the PdfHtmlHeader and PdfHtmlFooter properties instead. The default value is false
- `FirstPageTopMargin`: The top margin of the first page in points, when the content of the first page starts lower than on the other pages, for a letterhead or a cover. A negative value, the default, gives the first page the same top margin as the other pages. A header shown on the first page keeps its space
- `FooterTemplate`: The HTML template used for the PDF document footer. It should be valid HTML markup and may include the following CSS classes to inject dynamic values: date (formatted print date), title (document title), url (document location), pageNumber (current page number) and totalPages (total number of pages). For example, <span class="title"></span> will render a span containing the document title. This template is used only if the DisplayHeaderFooter property is true. For advanced scenarios, use the PdfHtmlFooter property. If null or empty, a default template will be applied
- `GenerateDocumentOutline`: Controls if the generated PDF document will have an outline with bookmarks created from HTML heading tags (H1 to H6) or from any element marked with the data-heading attribute. Any element can become a bookmark with data-heading set to a level from 1 to 6 (for example data-heading="2"), the bookmark title is taken from the data-heading-text attribute when present otherwise from the element text. A real heading can be excluded with data-heading="false". The custom data-heading attribute is honored only in custom mode when PdfDocumentControl.UseBrowserOutlineMode is false. The default is false
- `GeneratePdfFormFields`: Gets or sets a value indicating whether HTML form controls are converted into interactive PDF form fields
- `GenerateTableOfContents`: Controls if a table of contents is automatically created in the PDF document from HTML heading tags (H1 to H6) or from any element marked with the data-heading attribute. The table of contents appearance and behavior are controlled by the options exposed through the PdfDocumentControl.TableOfContents property. The default is false
- `HeaderTemplate`: The HTML template used for the PDF document header. It should be valid HTML markup and may include the following CSS classes to inject dynamic values: date (formatted print date), title (document title), url (document location), pageNumber (current page number) and totalPages (total number of pages). For example, <span class="title"></span> will render a span containing the document title. This template is used only if the DisplayHeaderFooter property is true. For advanced scenarios, use the PdfHtmlHeader property. If null or empty, a default template will be applied
- `Margins`: The PDF document margins. By default all the margins are 0
- `MaxPageCount`: The maximum number of PDF pages to create. The default value is 0 to convert the entire HTML document to PDF
- `OpenAction`: The action executed by the viewer when the generated document is opened: go to a page at a given location and zoom, go to a named destination, run JavaScript, a viewer action or open a web address. When null, the document has no open action. The default is null
- `OutlineHeadingSelectors`: The CSS selectors of the elements that become bookmarks of the document outline, one selector for each level: the first selector gives the level 1 bookmarks, the second one the level 2 bookmarks and so on, up to level 6. When this property is set the H1 to H6 headings and the data-heading attribute no longer select the bookmarks, an element still being excluded with data-heading="false" and its title still being taken from data-heading-text when present. The selectors are honored in custom mode when PdfDocumentControl.UseBrowserOutlineMode is false. The default is null, the bookmarks being created from the headings of the document
- `PageOrientation`: The PDF document pages orientation. The default orientation is Portrait
- `PageSize`: This property controls the page size of the PDF document generated by the HTML to PDF converter. When PdfDocumentControl.AutoResizePdfPageWidth is true (the default value is false), the converter automatically resizes the PDF page width to match the HtmlToPdf.BrowserWidth value at the default 96 DPI resolution. When PdfDocumentControl.AutoResizePdfPageHeight is true (the default value is false), the converter automatically resizes the PDF page height to match the HTML content height at the default 96 DPI resolution. The page has this exact size when both properties are false. The default size of the PDF document page is A4
- `PdfFormOptions`: Gets the options used to convert HTML form controls into interactive PDF form fields
- `PdfHtmlFooter`: The generated PDF document footer based on a HTML template given by Html and HtmlBaseUrl properties or by the HtmlSourceUrl property
- `PdfHtmlHeader`: The generated PDF document header based on a HTML template given by Html and HtmlBaseUrl properties or by the HtmlSourceUrl property
- `PdfStandard`: Gets or sets the PDF standards compliance level for the generated document. The default is PdfStandard.None which means plain PDF without tagging
- `PreferCssPageSize`: When true, a @page size rule in the HTML sets the PDF page size instead of PdfDocumentControl.PageSize. The default value is false
- `PrintBackgrounds`: Controls if background graphics are printted by HTML to PDF converter. The default is true
- `Properties`: Controls the title, subject, keywords, author and the creation date of the PDF document
- `ReorderRightToLeftText`: Gets or sets a value indicating whether the text written from right to left, like Arabic, Hebrew or Persian text, is stored in reading order in the documents generated with a PDF standard; a document that has mostly such text is then also marked as read from right to left. Normally not needed; set it when the text copied from such a document in Adobe Acrobat must be in reading order. The default value is false
- `RepeatTableHeaderFooter`: Enables automatic repetition of HTML table header (thead) and footer (tfoot) sections on each page when converting the HTML to PDF. It is useful for long tables that span multiple pages, ensuring headers and footers remain visible throughout. Styling rules intended for print layout will be applied when rendering the repeated sections. The default value is false
- `Security`: The object exposed by this property can be used to password protect the PDF document, disable printing, copying or editing of the PDF document
- `TableOfContents`: The table of contents options controlling the title, style, page numbers, inline placement and creation mode. To enable the creation of the table of contents from HTML heading tags or data-heading elements, set the PdfDocumentControl.GenerateTableOfContents property to true
- `UseBrowserOutlineMode`: Controls if the document outline is created in browser mode. The custom data-heading, data-heading-text and data-heading="false" attributes and the PdfDocumentControl.OutlineHeadingSelectors are honored only in custom mode. In browser mode only the standard H1 to H6 heading tags are used. The default is false
- `Viewer`: Controls the PDF viewer preferences

### Methods

- `AddElectronicInvoice`: Embeds a Factur-X / ZUGFeRD electronic invoice in the generated PDF document: the invoice XML is attached under the file name the standard prescribes, with the relationship of its profile, and the Factur-X identification metadata is written in the XMP metadata. The document must be generated as PDF/A-3 (PdfStandard.PdfA3b, PdfStandard.PdfA3u, PdfStandard.PdfA3a or PdfStandard.PdfUa1PdfA3a for an accessible invoice). A document carries one electronic invoice
- `AddEndPdf`: Add a PDF from a file to the list of documents to be included after the converted HTML content in the final PDF
- `AddEndPdf`: Add a PDF to the list of documents to be included after the converted HTML content in the final PDF
- `AddFileAttachment`: Adds a file to the document's attachments. The attachment appears in the Attachments panel of PDF viewers
- `AddHtmlTemplate`: Creates a HTML Template object based on URL from which the HTML content should be retrieved. Specifies the horizontal and the vertical alignment of the template on the PDF page. The alignment takes precedence over the X and Y coordinates when set to a value other than None. The template has the given height. When AutoSizeContentHeight is true, the HTML content may be scaled down to fit the given height
- `AddHtmlTemplate`: Creates a HTML Template object based on URL from which the HTML content should be retrieved. The template has the given height. When AutoSizeContentHeight is true, the HTML content may be scaled down to fit the given height
- `AddHtmlTemplate`: Creates a HTML Template object based on the HTML string and an optional base URL. Specifies the horizontal and the vertical alignment of the template on the PDF page. The alignment takes precedence over the X and Y coordinates when set to a value other than None. The height of template is auto-resized. To create a template with fixed height use the method with height parameter
- `AddHtmlTemplate`: Creates a HTML Template object based on the HTML string and an optional base URL. The height of template is auto-resized. To create a template with fixed height use the method with height parameter
- `AddHtmlTemplate`: Creates a HTML Template object to be rendered in PDF pages based on the HTML string and an optional base URL. Specifies the horizontal and the vertical alignment of the template on the PDF page. The alignment takes precedence over the X and Y coordinates when set to a value other than None. The height of template is auto-resized. To create a template with fixed height use the method with height parameter
- `AddHtmlTemplate`: Creates a HTML Template object to be rendered in PDF pages based on the HTML string and an optional base URL. Specifies the horizontal and the vertical alignment of the template on the PDF page. The alignment takes precedence over the X and Y coordinates when set to a value other than None. The template has the given height. When AutoSizeContentHeight is true, the HTML content may be scaled down to fit the given height
- `AddHtmlTemplate`: Creates a HTML Template object to be rendered in PDF pages based on the HTML string and an optional base URL. The height of template is auto-resized. To create a template with fixed height use the method with height parameter
- `AddHtmlTemplate`: Creates a HTML Template object to be rendered in PDF pages based on the HTML string and an optional base URL. The template has the given height. When AutoSizeContentHeight is true, the HTML content may be scaled down to fit the given height
- `AddStartPdf`: Add a PDF from a file to the list of documents to be included before the converted HTML content in the final PDF
- `AddStartPdf`: Add a PDF from a memory buffer to the list of documents to be included before the converted HTML content in the final PDF

## PdfPadding

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfPadding.htm

Represents padding for a PDF element.

### Properties

- `Bottom`: Gets or sets the bottom padding.
- `Left`: Gets or sets the left padding.
- `Right`: Gets or sets the right padding.
- `Top`: Gets or sets the top padding.

### Fields and values

- `Empty`: Represents an empty padding (all values set to 0).

## ConversionTriggerMode

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_ConversionTriggerMode.htm

The possible options for triggering the conversion after the page was loaded in converter

### Fields and values

- `Auto`: The conversion is automatically started immediately after the page was loaded in converter. This is the default option
- `Manual`: The conversion will be triggered manually by a call from JavaScript to hiqPdfConverter_startConversion() method available in web page after the page was loaded in converter

## HtmlToPdfConversionInfo

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_HtmlToPdfConversionInfo.htm

Holds information about the result of an HTML to PDF conversion. This object is populated after the conversion completes and is exposed by the ConversionInfo property of the HTML to PDF converter. It contains details about the generated pages, inserted pages and the total output

### Properties

- `ExternalPagesInsertedAfter`: Gets the number of pages inserted after the HTML to PDF conversion result. These pages may come from external PDF sources.
- `ExternalPagesInsertedBefore`: Gets the number of pages inserted before the HTML to PDF conversion result from external PDF documents
- `PagesFromHtml`: Gets the number of pages generated by the HTML to PDF conversion process.
- `PrintZoom`: The zoom, in percent, at which the HTML was drawn in the PDF. It is the zoom of the layout, lowered when the browser window grew to the width of the content and by any scaling the browser applied. It is 0 before a conversion
- `TocPagesInsertedBefore`: Gets the number of pages inserted before the HTML to PDF conversion result by table of contents
- `TotalPages`: Gets the total number of pages in the final PDF document, including inserted pages and pages generated from HTML.
- `TotalPagesInsertedBefore`: Gets the number of pages inserted before the HTML to PDF conversion result from external PDF documents and from table of contents.

## PdfDocumentCreateSettings

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfDocumentCreateSettings.htm

Represents configuration settings for creating a PDF document

### Properties

- `Language`: The language of the document as a BCP 47 language tag, like "en-US". PDF/UA-1 and PDF/UA-2 require a document language unless every text element gives its own language with Accessibility.Language
- `Margins`: Gets or sets the page margins in points. Defaults to 0 for all margins
- `PageOrientation`: Gets or sets the page orientation. Defaults to Portrait
- `PageSize`: Gets or sets the page size of the PDF. Defaults to A4
- `PdfStandard`: The PDF standard the document conforms to. When the standard requires a tagged PDF, like PDF/UA-1, PDF/UA-2 or PDF/A-2a, the elements added to the document are inserted into the structure tree with the roles given by their Accessibility properties. The default value is PdfStandard.None

## PdfException

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfException.htm

The exception thrown when an operation of the library fails. The message says what failed and, when the cause is in the input or in the environment, what was wrong
