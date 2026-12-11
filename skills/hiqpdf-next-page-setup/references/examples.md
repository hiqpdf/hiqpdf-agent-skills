# Page setup and scaling: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## HTML to PDF Page Setup and Scaling

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-page-setup-and-scaling.htm

### FitBrowserWindowToPage

```csharp
// A4 portrait, the desktop layout of the page scaled to the page width: the settings of a new converter
converter.FitBrowserWindowToPage(PdfPageSize.A4);

// Letter landscape, a 1280 pixel window
converter.FitBrowserWindowToPage(PdfPageSize.Letter, PdfPageOrientation.Landscape, 1280);
```

### LayoutAtPageWidth

```csharp
// An invoice template designed for A4
converter.LayoutAtPageWidth(PdfPageSize.A4);

// A template whose @page rule sets the paper size
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, preferCssPageSize: true);

// A template with a print style sheet
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, mediaType: "print");

// A web page laid out at the width of a landscape page
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Landscape);
```

### PrintLikeChrome

```csharp
converter.PrintLikeChrome(PdfPageSize.Letter);
```

```csharp
// The same as converter.PrintLikeChrome(PdfPageSize.Letter)
converter.Document.Margins = new PdfMargins(28);
converter.Document.PrintBackgrounds = false;
converter.LayoutAtPageWidth(PdfPageSize.Letter, PdfPageOrientation.Portrait, false, "print");
```

### SinglePageOfWidth

```csharp
// A receipt for 80 mm paper, 5 mm margins
converter.SinglePageOfWidth(227, 14);
```

### PageWidthFromBrowserWindow

```csharp
// A 768 point wide page (1024 pixels), the content drawn 1:1, paginated at the A4 height
converter.PageWidthFromBrowserWindow();

// The whole page on one PDF page
converter.PageWidthFromBrowserWindow(1024, singlePage: true);
```

### One PDF Page for the Whole Content

```csharp
HtmlToPdf converter = new HtmlToPdf();

// The page width follows the browser width, the page height follows the content
converter.PageWidthFromBrowserWindow(1024, singlePage: true);

byte[] pdf = converter.ConvertUrlToMemory(url);

// The same settings made one by one
converter.BrowserWidth = 1024;
converter.Document.AutoResizePdfPageWidth = true;
converter.Document.AutoResizePdfPageHeight = true;
```

### A Web Page on A4 or Letter with Its Desktop Layout

```csharp
HtmlToPdf converter = new HtmlToPdf();

// A4 portrait page, the 1024 pixel browser window scaled to it
converter.FitBrowserWindowToPage(PdfPageSize.A4);

byte[] pdf = converter.ConvertUrlToMemory("https://www.hiqpdf.com");

// The same settings made one by one
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.PageSize = PdfPageSize.A4;
converter.Document.PageOrientation = PdfPageOrientation.Portrait;
// Lay the page out at 793 / 0.7747 = 1024 pixels and draw it at 77.47 percent
converter.BrowserZoom = 77.47;
converter.BrowserWidth = 1024;
```

### An HTML Template Designed for the Paper Size

```csharp
HtmlToPdf converter = new HtmlToPdf();

// Margins in points; a @page rule in the template overrides them
converter.Document.Margins = new PdfMargins(36, 36, 36, 36);

// The exact page size, the template laid out at the page width with its print style sheet;
// preferCssPageSize lets a @page { size } rule in the template decide the page size
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, preferCssPageSize: true, mediaType: "print");

byte[] pdf = converter.ConvertHtmlToMemory(invoiceHtml, baseUrl);

// The same settings made one by one
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.AutoResizePdfPageHeight = false;
converter.Document.PageSize = PdfPageSize.A4;
converter.MediaType = "print";
// Viewer width equal to the content width: (595 - 72) * 4 / 3 = 697 pixels
converter.BrowserWidth = 697;
converter.Document.PreferCssPageSize = true;
```

### An HTML Page Converted at Its Exact Pixel Size

```csharp
HtmlToPdf converter = new HtmlToPdf();

// The page width follows a 1000 pixel window: 1000 * 0.75 = 750 points
converter.PageWidthFromBrowserWindow(1000);

// A4 height for each page; PageWidthFromBrowserWindow(1000, singlePage: true) gives one page instead
converter.Document.PageSize = PdfPageSize.A4;

byte[] pdf = converter.ConvertUrlToMemory(url);

// The same settings made one by one
converter.Document.AutoResizePdfPageWidth = true;
converter.BrowserWidth = 1000;
```

### A Wide Table on a Landscape Page

```csharp
HtmlToPdf converter = new HtmlToPdf();

// A4 landscape, the HTML laid out at its 1123 pixel content width
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Landscape);

// A table built for 1280 pixels: a 1280 pixel window scaled to the page, zoom 87.71
// converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape, 1280);

byte[] pdf = converter.ConvertUrlToMemory(url);
```

### The Same Output as Save as PDF in Chrome

```csharp
HtmlToPdf converter = new HtmlToPdf();

converter.PrintLikeChrome(PdfPageSize.A4);

byte[] pdf = converter.ConvertUrlToMemory(url);

// The same settings made one by one
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.PageSize = PdfPageSize.A4;
// Chrome prints with 1 cm margins, print media type and no backgrounds
converter.Document.Margins = new PdfMargins(28, 28, 28, 28);
converter.MediaType = "print";
converter.Document.PrintBackgrounds = false;
// Viewer width equal to the content width: (595 - 56) * 4 / 3, rounded down = 718 pixels
converter.BrowserWidth = 718;
```

### A Page in Its Mobile Layout

```csharp
HtmlToPdf converter = new HtmlToPdf();

// A phone window of 412 pixels enlarged to an A4 page
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 412);

byte[] pdf = converter.ConvertUrlToMemory(url);

// The same settings made one by one
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.PageSize = PdfPageSize.A4;
// Lay the page out at 793 / 1.9256 = 412 pixels and draw it at 192.56 percent
converter.BrowserZoom = 192.56;
converter.BrowserWidth = 412;
```

### A Receipt on One Page of Fixed Width

```csharp
HtmlToPdf converter = new HtmlToPdf();

// One page 227 points (80 mm) wide with 14 point (5 mm) margins, as tall as the content
converter.SinglePageOfWidth(227, 14);

byte[] pdf = converter.ConvertHtmlToMemory(receiptHtml, baseUrl);

// The same settings made one by one: 5 mm margins are 14 points
converter.Document.PageSize = new PdfPageSize(227, 227);
converter.Document.Margins = new PdfMargins(14, 14, 14, 14);
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.AutoResizePdfPageHeight = true;
// the content width in pixels: (227 - 2 * 14) * 4 / 3, rounded down
converter.BrowserWidth = 265;
converter.BrowserZoom = 100;
```

### Options Set After a Layout Method

```csharp
// A4 landscape in the default layout, with margins set after the call:
// the zoom is computed for the landscape page and the margins
converter.FitBrowserWindowToPage(PdfPageSize.A4);
converter.Document.PageOrientation = PdfPageOrientation.Landscape;
converter.Document.Margins = new PdfMargins(36, 36, 0, 0);

// Setting the zoom ends the automatic layout: the page is laid out for zoom 90, whatever its size
converter.BrowserZoom = 90;
```

## Control Page Breaks in PDF with CSS Attributes

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/page-breaks-control.htm

### HTML Document with PDF Page Breaks Control

```html
<html>
<head>
    <title>Page Breaks Control</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
    <style type="text/css">
        body {
            font-family: Verdana, sans-serif;
            font-size: 15px;
        }
    </style>
</head>
<body style="margin: 1px">
    <div style="width: 750px">
        <table style="page-break-after: always; width: 100%; height: 300px; border: 1px solid black;
            background-color: #F5F5F5">
            <tr>
                <td style="vertical-align: middle; text-align: center">
                    A page break will be forced in PDF right after this TABLE element
                </td>
            </tr>
        </table>
        <br />
        This text there is on a new PDF page because a page break was forced right after
        the TABLE above<br />
        <table style="page-break-before: always; width: 100%; height: 300px; border: 1px solid black;
            background-color: #F5F5F5">
            <tr>
                <td style="vertical-align: middle; text-align: center">
                    A page break was forced in PDF right before this TABLE element
                </td>
            </tr>
        </table>
        <br />
        <table style="page-break-before: always; width: 100%; border: 1px solid black; background-color: #F5F5F5">
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
        </table>
    </div>
</body>
</html>
```

### Demo Source Code

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Hosting;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfPageBreaksControlController : Controller
    {
        IWebHostEnvironment m_hostingEnvironment;

        public PdfPageBreaksControlController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        // GET: PdfPageBreaksControl
        public ActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(PdfPageBreaksControlViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // create the HTML to PDF converter
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            // convert HTML to PDF
            byte[] pdfBuffer = htmlToPdfConverter.ConvertHtmlToMemory(model.HtmlCode, model.BaseUrl);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "PageBreaksControl.pdf";

            return fileResult;
        }

        private PdfPageBreaksControlViewModel SetViewModel()
        {
            var model = new PdfPageBreaksControlViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            var htmlFile = Path.Combine(contentRootPath, "DemoFiles", "Html", "PageBreaksControl.html");
            model.HtmlCode = System.IO.File.ReadAllText(htmlFile);

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "PdfPageBreaksControl".Length);

            model.BaseUrl = rootUrl;

            return model;
        }
    }
}
```

## Control Page Breaks in PDF with CSS Attributes

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/page-breaks-control.htm

### HTML Document with PDF Page Breaks Control

```html
<html>
<head>
    <title>Page Breaks Control</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
    <style type="text/css">
        body {
            font-family: Verdana, sans-serif;
            font-size: 15px;
        }
    </style>
</head>
<body style="margin: 1px">
    <div style="width: 750px">
        <table style="page-break-after: always; width: 100%; height: 300px; border: 1px solid black;
            background-color: #F5F5F5">
            <tr>
                <td style="vertical-align: middle; text-align: center">
                    A page break will be forced in PDF right after this TABLE element
                </td>
            </tr>
        </table>
        <br />
        This text there is on a new PDF page because a page break was forced right after
        the TABLE above<br />
        <table style="page-break-before: always; width: 100%; height: 300px; border: 1px solid black;
            background-color: #F5F5F5">
            <tr>
                <td style="vertical-align: middle; text-align: center">
                    A page break was forced in PDF right before this TABLE element
                </td>
            </tr>
        </table>
        <br />
        <table style="page-break-before: always; width: 100%; border: 1px solid black; background-color: #F5F5F5">
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
            <tr>
                <td style="page-break-inside: avoid; border: 1px solid black;">
                    <b>The text inside this table row should not be cut between PDF pages.</b><br />
                    <br />
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor
                    incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
                    exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute
                    irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
                    pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia
                    deserunt mollit anim id est laborum.
                </td>
            </tr>
        </table>
    </div>
</body>
</html>
```

### Demo Source Code

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Hosting;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfPageBreaksControlController : Controller
    {
        IWebHostEnvironment m_hostingEnvironment;

        public PdfPageBreaksControlController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        // GET: PdfPageBreaksControl
        public ActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(PdfPageBreaksControlViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // create the HTML to PDF converter
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            // convert HTML to PDF
            byte[] pdfBuffer = htmlToPdfConverter.ConvertHtmlToMemory(model.HtmlCode, model.BaseUrl);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "PageBreaksControl.pdf";

            return fileResult;
        }

        private PdfPageBreaksControlViewModel SetViewModel()
        {
            var model = new PdfPageBreaksControlViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            var htmlFile = Path.Combine(contentRootPath, "DemoFiles", "Html", "PageBreaksControl.html");
            model.HtmlCode = System.IO.File.ReadAllText(htmlFile);

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "PdfPageBreaksControl".Length);

            model.BaseUrl = rootUrl;

            return model;
        }
    }
}
```

## Select Media Type to Render a Different Layout for Screen or for Print

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/media-type-selection.htm

### HTML Document with Different Styles for Screen and Print

```html
<html>
<head>
    <title>
        HTML to PDF Rendering Changes Based on Selected Media Type
    </title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
    <style type="text/css">
        body {
            font-family: Verdana, sans-serif;
            font-size: 16px;
        }

        @media screen {
            p {
                font-family: Verdana, sans-serif;
                font-size: 14px;
                font-style: italic;
                color: Green;
            }
        }

        @media print {
            p {
                font-family: Verdana, sans-serif;
                font-size: 12px;
                color: Black;
            }
        }

        @media screen,print {
            p {
                font-weight: bold;
            }
        }
    </style>
</head>
<body>
    <br /><br />
    The style of the paragraph below is changed based on
    the selected media type:
    <br /><br />
    <p>
        This is a media type selection test. When viewing on screen
        the text is bigger, italic and green. When printing the
        text is smaller, normal and black.
    </p>
</body>
</html>
```

## Repeat HTML Tables Header and Footer in PDF Pages

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/repeat-html-table-header.htm

### HTML Document with THEAD and TFOOT to Repeat

```html
<html>
<head>
    <title>Auto Repeat Thead</title>
</head>
<body style="margin: 0px">
    <table style="width: 750px;">
        <!-- table header to be repeated on each PDF page -->
        <thead align="left">
            <tr>
                <th>
                    <table style="width: 100%; border-bottom: 1px solid Black">
                        <tr>
                            <td style="width: 50px; vertical-align: middle">
                                <img style="width: 50px; border: 0px" alt="HiQPdf Logo Image" src="DemoFiles/Images/HiQPdfLogo.jpg" />
                            </td>
                            <td style="vertical-align: middle; font-family: Verdana, sans-serif; font-size: 20px;
                                color: Navy">
                                Quickly Create High Quality PDFs
                            </td>
                        </tr>
                    </table>
                </th>
            </tr>
        </thead>
        <!-- table footer to be repeated on each PDF page -->
        <tfoot align="left">
            <tr>
                <td>
                    <table style="width: 100%; border-top: 1px solid Black">
                        <tr>
                            <td style="vertical-align: middle; font-family: Verdana, sans-serif; font-size: 20px;
                                color: Green">
                                Table Footer to Repeat on Each PDF Page
                            </td>
                            <td style="width: 50px; vertical-align: middle">
                                <img style="width: 50px; border: 0px" alt="HiQPdf Logo Image" src="DemoFiles/Images/HiQPdfLogo.jpg" />
                            </td>
                        </tr>
                    </table>
                </td>
            </tr>
        </tfoot>
        <!-- table body -->
        <tbody>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 1 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 2 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 3 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 4 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 5 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 6 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 7 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 8 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 9 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 10 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 11 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 12 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 13 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 14 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 15 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 16 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 17 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 18 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 19 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 20 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 21 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 22 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 23 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 24 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 25 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 26 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 27 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 28 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 29 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 30 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 31 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 32 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 33 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 34 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 35 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 36 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 37 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 38 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 39 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 40 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 41 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 42 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 43 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 44 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 45 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 46 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 47 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 48 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 49 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 50 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 51 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 52 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 53 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 54 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 55 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 56 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 57 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 58 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 59 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 60 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 61 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 62 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 63 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 64 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 65 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 66 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 67 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 68 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 69 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 70 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 71 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 72 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 73 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 74 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 75 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 76 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 77 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 78 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 79 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 80 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 81 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 82 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 83 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 84 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 85 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 86 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 87 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 88 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 89 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 90 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 91 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 92 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 93 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 94 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 95 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 96 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 97 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 98 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 99 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 100 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 101 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 102 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 103 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 104 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 105 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 106 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 107 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 108 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 109 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 110 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 111 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 112 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 113 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 114 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 115 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 116 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 117 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 118 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 119 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 120 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 121 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 122 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 123 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 124 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 125 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 126 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 127 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 128 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 129 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 130 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 131 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 132 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 133 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 134 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 135 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 136 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 137 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 138 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 139 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 140 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 141 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 142 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 143 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 144 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 145 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 146 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 147 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 148 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 149 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 150 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 151 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 152 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 153 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 154 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 155 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 156 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 157 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 158 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 159 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 160 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 161 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 162 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 163 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 164 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 165 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 166 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 167 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 168 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 169 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 170 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 171 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 172 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 173 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 174 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 175 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 176 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 177 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 178 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 179 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 180 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 181 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 182 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 183 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 184 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 185 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 186 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 187 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 188 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 189 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 190 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 191 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 192 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 193 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 194 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 195 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 196 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 197 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 198 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 199 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 200 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 201 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 202 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 203 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 204 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 205 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 206 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 207 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 208 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 209 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 210 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 211 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 212 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 213 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 214 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 215 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 216 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 217 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 218 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 219 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 220 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 221 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 222 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 223 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 224 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 225 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 226 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 227 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 228 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 229 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 230 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 231 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 232 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 233 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 234 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 235 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 236 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 237 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 238 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 239 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 240 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 241 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 242 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 243 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 244 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 245 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 246 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 247 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 248 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 249 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 250 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 251 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 252 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 253 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 254 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 255 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 256 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 257 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 258 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 259 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 260 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 261 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 262 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 263 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 264 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 265 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 266 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 267 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 268 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 269 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 270 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 271 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 272 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 273 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 274 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 275 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 276 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 277 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 278 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 279 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 280 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 281 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 282 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 283 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 284 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 285 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 286 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 287 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 288 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 289 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 290 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 291 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 292 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 293 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 294 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 295 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 296 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 297 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 298 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 299 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
            <tr>
                <td style="font-family: Verdana, sans-serif; font-size: 18px">
                    Row 300 of a HTML table with a header to be automatically repeated on all the PDF
                    pages
                </td>
            </tr>
        </tbody>
    </table>
</body>
</html>
```

### Demo Source Code

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Hosting;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class AutoRepeatHtmlHeaderAndFooterController : Controller
    {
        IWebHostEnvironment m_hostingEnvironment;

        public AutoRepeatHtmlHeaderAndFooterController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        // GET: AutoRepeatHtmlHeaderAndFooter
        public ActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(AutoRepeatHtmlHeaderAndFooterViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create an HTML to PDF converter object with default settings
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            // enable the HTML table header and footer repeat in PDF pages
            bool repeatTableHeaderFooter = model.RepeatTableHeaderFooter;
            htmlToPdfConverter.Document.RepeatTableHeaderFooter = repeatTableHeaderFooter;

            // convert HTML to PDF
            byte[] pdfBuffer = htmlToPdfConverter.ConvertHtmlToMemory(model.HtmlCode, model.BaseUrl);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "AuoRepeatThead.pdf";

            return fileResult;
        }

        private AutoRepeatHtmlHeaderAndFooterViewModel SetViewModel()
        {
            var model = new AutoRepeatHtmlHeaderAndFooterViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "AutoRepeatHtmlHeaderAndFooter".Length);

            model.HtmlCode = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/AutoRepeatThead.html"));
            model.BaseUrl = rootUrl;

            return model;
        }
    }
}
```
