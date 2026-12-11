---
name: hiqpdf-next-page-setup
description: "Set up the PDF page and the scale of the HTML drawn on it: the HiQPdf Next layout methods FitBrowserWindowToPage (what a new converter uses, A4 and a 1024 pixel window), LayoutAtPageWidth, PrintLikeChrome, SinglePageOfWidth and PageWidthFromBrowserWindow pick the page size, the layout width and the scaling; also the browser window width and the zoom, a window that grows with content wider than the page and the zoom that is drawn, the whole content on one page, margins, @page rules, page breaks, the media type and table headers repeated on each page."
---

# HiQPdf Next: page size, layout width and scale

Three things are decided by the layout methods of the `HtmlToPdf` class: how large the PDF page is, how wide the HTML is laid out, and at what scale that layout is drawn on the page. There is one method for each kind of document. Call the method and then convert. At the moment the PDF is generated, the converter works out the layout width and the scale from the page size, the orientation and the margins that are set then.

The namespace is `HiQPdf.Next`. For the target platform, install one NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types in this skill

- **`PageLayoutMethod`**: Selects the way the PDF page receives the HTML layout; this is the layout method
- **`PdfPageSize`**: A class that holds the size of one PDF page
- **`PdfPageOrientation`**: An enumeration listing the orientations that pages can have in a PDF document
- **`PdfMargins`**: The class for PDF document margins; PDF pages use it

In all there are 4 types with 45 public members. `references/api.md` lists every member together with
the summary shipped for it; when a member name is missing from that list, do not guess it.

To give the first page a top margin of its own, for a letterhead or a cover, set `Document.FirstPageTopMargin`
in points. Its default is a negative value, and with it the first page takes the top margin the other pages have.

## Page Setup and Scaling for HTML to PDF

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
// The same as converter.PrintLikeChrome(PdfPageSize.Letter)
converter.Document.Margins.Left = 28;
converter.Document.Margins.Right = 28;
converter.Document.Margins.Top = 28;
converter.Document.Margins.Bottom = 28;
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

### All of the Content on a Single PDF Page

```csharp
HtmlToPdf converter = new HtmlToPdf();

// The page width follows the viewer width, the page height follows the content
converter.PageWidthFromBrowserWindow(1024, singlePage: true);

byte[] pdf = converter.ConvertUrlToMemory(url);

// The same settings made one by one
converter.BrowserWidth = 1024;
converter.Document.AutoResizePdfPageWidth = true;
converter.Document.AutoResizePdfPageHeight = true;
```

### The Desktop Layout of a Web Page, Put on A4 or Letter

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

### Paper Size as the Design Target of an HTML Template

```csharp
HtmlToPdf converter = new HtmlToPdf();

// Margins in points; a @page rule in the template overrides them
converter.Document.Margins.Left = 36;
converter.Document.Margins.Right = 36;
converter.Document.Margins.Top = 36;
converter.Document.Margins.Bottom = 36;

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

### Converting an HTML Page Pixel for Pixel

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

### Landscape Orientation for a Wide Table

```csharp
HtmlToPdf converter = new HtmlToPdf();

// A4 landscape, the HTML laid out at its 1123 pixel content width
converter.LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Landscape);

// A table built for 1280 pixels: a 1280 pixel window scaled to the page, zoom 87.71
// converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape, 1280);

byte[] pdf = converter.ConvertUrlToMemory(url);
```

### Output That Matches Chrome's Save as PDF

```csharp
HtmlToPdf converter = new HtmlToPdf();

converter.PrintLikeChrome(PdfPageSize.A4);

byte[] pdf = converter.ConvertUrlToMemory(url);

// The same settings made one by one
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.PageSize = PdfPageSize.A4;
// Chrome prints with 1 cm margins, print media type and no backgrounds
converter.Document.Margins.Left = 28;
converter.Document.Margins.Right = 28;
converter.Document.Margins.Top = 28;
converter.Document.Margins.Bottom = 28;
converter.MediaType = "print";
converter.Document.PrintBackgrounds = false;
// Viewer width equal to the content width: (595 - 56) * 4 / 3, rounded down = 718 pixels
converter.BrowserWidth = 718;
```

### The Mobile Layout of a Page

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

### A Single Fixed Width Page for a Receipt

```csharp
HtmlToPdf converter = new HtmlToPdf();

// One page 227 points (80 mm) wide with 14 point (5 mm) margins, as tall as the content
converter.SinglePageOfWidth(227, 14);

byte[] pdf = converter.ConvertHtmlToMemory(receiptHtml, baseUrl);

// The same settings made one by one: 5 mm margins are 14 points
converter.Document.Margins.Left = 14;
converter.Document.Margins.Right = 14;
converter.Document.Margins.Top = 14;
converter.Document.Margins.Bottom = 14;
converter.Document.PageSize = new PdfPageSize(227, 227);
converter.Document.AutoResizePdfPageWidth = false;
converter.Document.AutoResizePdfPageHeight = true;
// the content width in pixels: (227 - 2 * 14) * 4 / 3, rounded down
converter.BrowserWidth = 265;
converter.BrowserZoom = 100;
```

### Changing Options Once a Layout Method Was Called

```csharp
// A4 landscape in the default layout, with margins set after the call:
// the zoom is computed for the landscape page and the margins
converter.FitBrowserWindowToPage(PdfPageSize.A4);
converter.Document.PageOrientation = PdfPageOrientation.Landscape;
converter.Document.Margins.Left = 36;
converter.Document.Margins.Right = 36;

// Setting the zoom ends the automatic layout: the page is laid out for zoom 90, whatever its size
converter.BrowserZoom = 90;
```

Read the whole topic at https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-page-setup-and-scaling.htm

## Force a Page Break in the PDF from the CSS of the HTML

To start a new PDF page at a chosen HTML element, put the CSS attribute page-break-before:always or page-break-after:always in the style of that element. With page-break-before:always, the break is forced just ahead of the place in the PDF page where the element would normally be rendered. With page-break-after:always, the forced break comes just behind that place.

`references/examples.md` holds the 2 samples that belong to this topic, each one in full.

Read the whole topic at https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/page-breaks-control.htm

## Keep an HTML Element Unbroken Across Pages with CSS

To stop a page break from falling inside an HTML element that is rendered to PDF, add the CSS attribute page-break-inside:avoid to the style of the element. When an element that carries this attribute would normally be rendered over two PDF pages, the converter tries to move it so that its rendering begins at the top of the next PDF page.

`references/examples.md` holds the 2 samples that belong to this topic, each one in full.

Read the whole topic at https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/page-breaks-control.htm

## Render for the Screen or the Print Media Type

An HTML document can carry separate styles for separate media types, written as @media rules. A screen style may, for instance, use background colors and images, while the style for printing leaves them out so that less ink is used. To pick the media type that the HTML document is rendered for, set the `HtmlToPdf.MediaType` property of the HiQPdf HTML to PDF Converter.

`references/examples.md` holds the 1 sample that belongs to this topic, in full.

Read the whole topic at https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/media-type-selection.htm

## HTML Table Header and Footer Repeated on Each PDF Page

When a long table runs over several pages, its header and footer should stay visible through the whole document. For this the HiQPdf Next HTML to PDF Converter has the `Document.RepeatTableHeaderFooter` property: once it is turned on, the conversion from HTML to PDF repeats the header (thead) and footer (tfoot) sections of an HTML table automatically on every page. It is false unless you set it. Reach the object of type `Document` through the `HtmlToPdf.Document` property.

`references/examples.md` holds the 2 samples that belong to this topic, each one in full.

Read the whole topic at https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/repeat-html-table-header.htm

## What holds for all the samples of this skill

- A converter instance serves one conversion only. For each conversion create a new converter,
  because the same instance throws when it is called a second time.
- The static field `Licensing.SerialNumber` gets its value one time per process, ahead of any conversion.
- For each conversion method there is an asynchronous variant; its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
