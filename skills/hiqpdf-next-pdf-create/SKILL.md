---
name: hiqpdf-next-pdf-create
description: "Create new PDF documents in .NET code with the Core PDF API of HiQPdf Next: PdfDocument with pages of any size, text elements and image elements, HTML content that flows over pages, HTML drawn as an image, pages taken from other PDFs, shapes, lines, paths and polygons filled with a solid colour or a gradient, reusable templates, colours, alignment and rotation, plus the render info that each added element returns."
---

# HiQPdf Next: building PDF documents in code

A PDF document is built in code from text, images and elements of other types. Save the result to memory or to a file; the PdfEditor component can then process it further. Security features (encryption, permissions, a digital signature) can be applied to the result, and so can custom headers and footers and visual elements such as stamps and shapes.

All types live in the `HiQPdf.Next` namespace. A single NuGet package is installed for the target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types this skill covers

- **`PdfDocument`**: A new PDF document that is built in memory
- **`PdfTextElement`**: A text block to render in a PDF document. It can be positioned and styled, and it can continue over several pages
- **`PdfImageElement`**: An image to render into a PDF document, with support for position, scale and alignment
- **`PdfRectangleElement`**: A rectangle to draw in the PDF document. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfRoundedRectangleElement`**: A rectangle whose corners are rounded, to draw in a PDF document. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfCircleElement`**: A circle to draw in a PDF document; its center point and its radius specify it. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfEllipseElement`**: An ellipse to draw in a PDF document. Before any rotation is applied, an axis-aligned bounding rectangle has the ellipse inscribed in it. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfArcElement`**: An elliptical arc to draw in a PDF document. PdfArcElement.X, PdfArcElement.Y, PdfArcElement.Width and PdfArcElement.Height define an axis-aligned rectangle, and the arc is a part of the ellipse inscribed in it. Its start is at PdfArcElement.StartAngleDegrees and its span is PdfArcElement.SweepAngleDegrees degrees; angles are measured counter-clockwise from the positive X axis of that bounding rectangle. With PdfArcElement.Width equal to PdfArcElement.Height the ellipse underneath is a circle, so the arc is circular. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfArcClosureType`**: Tells how an arc element gets closed and whether filling it is possible
- **`PdfLineElement`**: A straight line segment to draw from one point to another in a PDF document. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfPathElement`**: A generic path made of move, line, cubic Bezier and close operations. Choose it when the geometry you want cannot be described well enough by any dedicated shape element. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfPathOperation`**: One drawing operation that adds to the geometry of a PdfPathElement. Every operation type reads a different subset of the coordinates, so build operations with the factory methods and do not fill the fields directly
- **`PdfPathOperationType`**: Names the kind of operation that a PdfPathOperation holds
- **`PdfPolygonElement`**: A closed polygon to draw through a series of points in a PDF document. A stroke and a fill can both be applied to it. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfPolylineElement`**: An open polyline to draw through a series of points in a PDF document. It gets a stroke and no fill. Coordinates are expressed in points, with the origin at the top left corner of the template, of the page of an edited document or of the page content area in a document
- **`PdfLineStyle`**: How a stroked line looks: its width, its dash pattern, the shape of its endpoints and the style of its corner joins
- **`PdfLineCapStyle`**: The endpoint shape of an open path that is stroked
- **`PdfLineDashStyle`**: The dash style applied when lines are rendered
- **`PdfLineJoinStyle`**: The corner shape where two segments of a stroked path meet
- **`PdfColor`**: A color for use in PDF content
- **`PdfColorModel`**: The color model that a color instance uses
- **`PdfElementHorizontalAlign`**: How a PDF element is aligned horizontally on a PDF page
- **`PdfElementVerticalAlign`**: How a PDF element is aligned vertically on a PDF page
- **`PdfTextAlignment`**: The horizontal alignment given to text rendered in a PDF document
- **`PdfTextDirection`**: Which way the text flows in the PDF
- **`PdfRotationPivot`**: The pivot point for the rotation of a PDF element, that is, the fixed point the element turns around
- **`PdfPointF`**: A point in the public PDF coordinate space that the library uses
- **`PdfRectangle`**: Holds the coordinates of a rectangle
- **`PdfRectangleF`**: A rectangle in the PDF coordinate space that the library uses
- **`PdfQuadF`**: The four corners of a rectangle after transformation, in page space
- **`PdfElementRenderInfo`**: Metadata on the place where an element was rendered in the document. One occurrence on a specific page or template is described by each entry of PdfElementRenderInfo.RenderedRectangles
- **`PdfTextRenderInfo`**: Metadata on where text was rendered across pages and how. PdfTextRenderInfo.Pages has an entry for each page that received a portion of the text; the entry gives the geometric rectangle and the text really rendered on that page
- **`PdfTextPageRenderInfo`**: The render result of a text element for one page: the geometric rectangle on that specific page and the portion of text drawn there. Each page that received a portion of the text gets one instance
- **`PdfImageRenderInfo`**: Metadata on where an image was rendered on a PDF page and how. It gives the axis-aligned bounding box, the rotated outline with four corners, the page dimensions and the part of the bounding box still visible inside the page
- **`PdfRenderedRectangle`**: One occurrence of an element on a PDF page. It holds the axis-aligned bounding rectangle, the rotated outline with four corners and the page dimensions
- **`PdfHtmlElement`**: HTML content rendered in document pages. When a document is being created, the content begins at a position in the current page, takes as many new pages as it needs and is laid out inside the document margins. When a document is edited, the content begins at a position in a page and goes on over the following pages or over pages inserted after it, between the continuation margins of the element. The converter that PdfHtmlElement.Converter exposes controls the conversion; the document supplies its page size and margins
- **`PdfHtmlImageElement`**: HTML content that a PDF document shows as an image. The element has an HTML to Image converter that turns the HTML into an image, and the PdfHtmlImageElement.Resolution property sets the resolution. The drawn image has the on-screen size of the HTML content, where one CSS pixel is 0.75 points, and it is scaled down if it exceeds the available width. Because that size is the same at any resolution, raising the resolution makes the image sharper in the PDF document. By default, an image taller than the space left on the page goes on over the next pages. Render the element with PdfDocument.AddHtmlImage when a document is being created or with PdfEditor.AddHtmlImage when a document is edited
- **`PdfPageElement`**: One page of an existing PDF document, drawn in a page of the document that is created or edited. The position, the size and the opacity are given, and a rotation is optional. The content of the page, its resources, its links and form fields are kept, and its structure too when both documents are tagged
- **`PdfHtmlRenderInfo`**: Tells where the document shows the content of a PdfHtmlElement: which pages it occupies, which area it covers on each page and where the HTML elements selected for inspection are positioned
- **`PdfContentRenderInfo`**: Tells where the document shows content that flows over one or more pages: which pages it occupies and which area it covers on each page
- **`PdfGradientFill`**: A fill that goes smoothly from one color to another across the bounds of a shape. Setting it on a shape replaces the fill color of that shape
- **`PdfGradientDirection`**: Which way the colors of a gradient change inside a shape
- **`PdfSizeF`**: A width and a height, that is, a size in points

This skill covers 43 types with 525 public members. `references/api.md` lists every member together with
its shipped summary; a member name that is absent from that list must not be guessed.

To install only the Core PDF API, use `HiQPdf.Next.Core.Windows` (x64 and ARM64), `HiQPdf.Next.Core.Linux` (x64 and
ARM64) or `HiQPdf.Next.Core.MacOS`, or take the `HiQPdf.Next.Core` metapackage, which covers all three. The full
packages already contain this API.
Overview of the Core component: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/core-component.htm

Other skills describe some members. For `PdfDocument.DigitalSignature`, `PdfDocument.AddSignatureField` and
`PdfDocument.AddElectronicInvoice` see `hiqpdf-next-security-signatures` and `hiqpdf-next-electronic-invoices`. For
`PdfDocument.AddFormField` see `hiqpdf-next-pdf-forms`, and for `PdfDocument.Bookmarks`, `OpenAction` and
`TableOfContents` see `hiqpdf-next-bookmarks-and-toc`. The document converter packages
(`hiqpdf-next-document-converters`) supply the extension methods `AddWord`, `AddExcel`, `AddRtf` and `AddMarkdown`,
which add Word, Excel, RTF and Markdown documents to a `PdfDocument`.

The kinds of content a page accepts, each with the method to call:

| What to add | Element type | Method to call |
|---|---|---|
| Text that flows over pages | `PdfTextElement` | `AddText` |
| Image | `PdfImageElement` (with `KeepAspectRatio` false the image is stretched to the given size) | `AddImage` |
| HTML kept as text and vectors, which flows over pages | `PdfHtmlElement` | `AddHtml`, `AddHtmlAsync` |
| HTML drawn as an image | `PdfHtmlImageElement` | `AddHtmlImage` |
| One page from another PDF | `PdfPageElement` | `AddPdfPage` |
| Lines, shapes, polygons, paths | `PdfRectangleElement`, `PdfCircleElement`, `PdfPathElement`, ... | `AddRectangle`, `AddCircle`, `AddPath`, ... |
| A shape filled with a gradient | `PdfGradientFill` set on `GradientFill` | added together with the shape |

To add a page of a given size, call `AddPage(pageSize, orientation)`. It returns the page number, and that size
stays in effect for the pages added afterwards. A `PdfTextElement` or a `PdfImageElement` that does not fit goes on
over the following pages, which are pages inserted after the current one if `InsertContinuationPages` is true;
`ContinuationTopMargin` and `ContinuationBottomMargin` are used on those pages. For the outline of closed shapes and
paths, set `Border`, `BorderColor` and `BorderOpacity`.

## Creating PDF Documents

### Creating a Document, Rendering Elements and Saving

```csharp
// Create a new PDF document with the default settings
using PdfDocument pdfDocument = new PdfDocument();
```

```csharp
PdfDocumentCreateSettings pdfCreateSettings = new PdfDocumentCreateSettings()
{
  PageSize = PdfPageSize.A4,
  PageOrientation = PdfPageOrientation.Portrait,
  Margins = new PdfMargins(36, 36, 36, 36)
};

// Create a new PDF document with the specified settings
using PdfDocument pdfDocument = new PdfDocument(pdfCreateSettings);
```

### Adding New Pages

```csharp
// Add a new PDF page with current settings
pdfDocument.AddPage();
```

```csharp
// The margins of the pages added next
pdfDocument.Margins = new PdfMargins(100, 100, 100, 100);

// A landscape A4 page; the pages added next keep this size
pdfDocument.AddPage(PdfPageSize.A4, PdfPageOrientation.Landscape);
```

`references/examples.md` holds the complete code of all 11 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents.htm

## Adding Text to PDF Documents

With the `PdfDocument` class a PDF starts empty and receives its content elements through a small object-oriented API.

### Creating a PDF Font

```csharp
// Bold italic green Courier at 16 points
PdfFont fontCourier = PdfFontManager.CreateStandardFont(
    PdfStandardFont.Courier, 16f,
    PdfFontStyle.Bold | PdfFontStyle.Italic,
    PdfColor.Green);
```

```csharp
string fontFilePath = Path.Combine(fontsPath, "DejaVuSerif.ttf");

// Load the font file into a base font (cached by physical path)
PdfBaseFont baseFont = PdfFontManager.CreateBaseFont(fontFilePath);

// Derive a styled PdfFont from the base font
PdfFont trueTypeFont = PdfFontManager.CreateFont(
    baseFont, 16f,
    PdfFontStyle.Normal, PdfColor.Black);
```

### Creating the Text Element

```csharp
PdfTextElement pdfText = new PdfTextElement("The text element string", fontCourier)
{
    X = crtXPos,
    Y = crtYPos
};
```

### Highlighting the Background

```csharp
PdfTextElement highlighted = new PdfTextElement(text, bodyFont)
{
    X = 0, Y = crtYPos, Width = pdfDocument.ContentWidth,
    BackgroundColor = PdfColor.Yellow,
    BackgroundOpacity = 0.4f
};
pdfDocument.AddText(highlighted);
```

`references/examples.md` holds the complete code of all 10 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-text.htm

## Adding Images to PDF Documents

With the `PdfDocument` class a PDF starts empty and receives its content elements through a small object-oriented API.

### Creating the Image Element

```csharp
PdfImageElement pdfImage = new PdfImageElement(imagePath)
{
    X = crtXPos,
    Y = crtYPos
};
```

### Position and Scale

```csharp
string imagesPath = GetDemoImagesPath();

// Add a transparent PNG image with a custom width
PdfImageElement pdfPngImage = new PdfImageElement(
    Path.Combine(imagesPath, "transparent.png"))
{
    X = crtXPos,
    Y = crtYPos,
    Width = 150
};
```

### Rendering the Image Element

```csharp
PdfImageRenderInfo imageRenderInfo = pdfDocument.AddImage(pdfPngImage);

// Use the rendered geometry to position the next element
crtYPos = imageRenderInfo.BoundingBox.Bottom + ySeparator;
```

`references/examples.md` holds the complete code of all 5 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-images.htm

## Adding Shapes to PDF Documents

Each common geometric primitive has its own element in the library. This keeps the calling code short. The rendering pipeline also works more efficiently this way than when arbitrary paths build the same shapes.

`references/examples.md` holds the complete code of all 2 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-shapes.htm

## Adding Polylines, Polygons and Paths to PDF Documents

When a basic rectangle or circle is too simple for the visual you need, three vector primitives handle most cases. An open piecewise-linear path is drawn by `PdfPolylineElement`. A closed polygon given as a list of vertices is drawn by `PdfPolygonElement`. For an arbitrary path made of move, line and Bezier curve operations, use `PdfPathElement`.

### Paths with Arbitrary Geometry

```csharp
PdfPathElement heart = new PdfPathElement
{
    FillColor = PdfColor.Crimson,
    FillOpacity = 0.8f,
    BorderColor = PdfColor.DarkRed,
    Border = new PdfLineStyle { LineWidth = 1.5f, LineJoin = PdfLineJoinStyle.Round }
};
heart
    .MoveTo(cx, cy + s * 0.25f)
    .CurveTo(cx - s * 0.55f, cy + s * 0.55f,
             cx - s * 1.10f, cy - s * 0.10f,
             cx, cy - s * 0.35f)
    .CurveTo(cx + s * 1.10f, cy - s * 0.10f,
             cx + s * 0.55f, cy + s * 0.55f,
             cx, cy + s * 0.25f)
    .Close();
pdfDocument.AddPath(heart);
```

`references/examples.md` holds the complete code of all 2 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-paths-and-polygons.htm

## Adding HTML Content to PDF Documents

To render HTML content in the pages of a document that `PdfDocument` is creating, use the `PdfHtmlElement` class. The content begins at a position in the current page, following the elements that were added earlier. It is laid out inside the document margins and takes as many new pages as it needs. Elements added later are placed on the last page of the content, under what was rendered. As with the HTML to PDF converter, pass the HTML either as a string plus a base URL or as the URL of a page.

### Width and Position

```csharp
PdfHtmlElement htmlElement = new PdfHtmlElement(htmlString, baseUrl)
{
    X = 0,
    Y = crtYPos,
    // 0 extends the content to the right margin of the page
    Width = 0
};
PdfHtmlRenderInfo htmlRenderInfo = pdfDocument.AddHtml(htmlElement);

// The elements added after the content go below it, in its last page
crtYPos = htmlRenderInfo.LastPageRectangle.Bounds.Bottom + 15;
```

### Settings of the Converter

```csharp
htmlElement.Converter.MediaType = "print";
htmlElement.Converter.Document.GenerateDocumentOutline = true;
```

### Table of Contents

```csharp
pdfDocument.TableOfContents.Enabled = true;
pdfDocument.TableOfContents.Title = "Contents";
pdfDocument.AddHtml(new PdfHtmlElement(firstHtml, null));
pdfDocument.AddPage();
pdfDocument.AddHtml(new PdfHtmlElement(secondHtml, null));
byte[] pdf = pdfDocument.Save();
```

### Locating the HTML Elements

```csharp
htmlElement.HtmlElementsInfoSelector = "h1, h2";
PdfHtmlRenderInfo htmlRenderInfo = pdfDocument.AddHtml(htmlElement);

foreach (HtmlElementInfo elementInfo in htmlRenderInfo.HtmlElementsInfo.Elements)
{
    foreach (PdfRenderedRectangle rectangle in elementInfo.RenderedRectangles)
        Console.WriteLine("{0} on page {1} at {2}", elementInfo.TagName, rectangle.PageNumber, rectangle.Bounds);
}
```

`references/examples.md` holds the complete code of all 5 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-html-content.htm

## Adding HTML as an Image to PDF Documents

To place an HTML document as an image in the pages of a document that `PdfDocument` is creating, use the `PdfHtmlImageElement` class. Pass the HTML as a string plus a base URL or as the URL of a page. The element has its own HTML to Image converter, which does the conversion and captures the whole page at the height of its content. The image begins at a position in the current page, following the elements that were added earlier. If the space left on the page is not tall enough, the image goes on over the next pages. Elements added later are placed under the image, on the last page it reaches.

### Resolution, Size and Position

```csharp
PdfHtmlImageElement htmlImage = new PdfHtmlImageElement(htmlCode, baseUrl)
{
    X = 0,
    Y = crtYPos,
    // 0 draws the image at the size of the content on screen, scaled down to the right margin when it is wider
    Width = 0,
    // 0 gives no height limit
    Height = 0,
    // The image has the same size in the page at any resolution; a higher resolution gives a sharper image
    Resolution = 150
};
htmlImage.Accessibility.AlternateText = "Sales table rendered from HTML";

PdfImageRenderInfo htmlImageInfo = pdfDocument.AddHtmlImage(htmlImage);
```

### Settings of the Converter

```csharp
htmlImage.Converter.BrowserWidth = 1024;
htmlImage.Converter.MediaType = "print";
```

### Continuing the Image on the Following Pages

```csharp
htmlImage.ContinueOnNextPage = true;
PdfImageRenderInfo htmlImageInfo = pdfDocument.AddHtmlImage(htmlImage);

foreach (PdfRenderedRectangle part in htmlImageInfo.RenderedRectangles)
    Console.WriteLine("Page {0}: {1}", part.PageNumber, part.Bounds);

// The elements added after the image go below the part drawn on its last page
PdfRectangleF lastPart = htmlImageInfo.LastPageRectangle.VisibleBounds ?? htmlImageInfo.LastPageRectangle.Bounds;
crtYPos = lastPart.Bottom + 10;
```

`references/examples.md` holds the complete code of all 4 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-html-as-image.htm

## Adding Pages of Other PDF Documents

To draw a page of an existing PDF document inside a page of the document you create, use the `PdfPageElement` class. You give the position, the size and the opacity, and you can rotate the page. Its content is kept, with the fonts, the images and the vector graphics. Links and form fields are kept if the annotations are included, and the structure is kept if both documents are tagged. Call `PdfDocument.AddPdfPage(PdfPageElement)` to add the element; the return value holds the rectangle that the drawn page occupies.

### Rotation, Size and Position

```csharp
// The letterhead page covers the whole current page, under the content added later
PdfPageElement letterhead = new PdfPageElement(letterheadPath, 1)
{
    X = -margins.Left,
    Y = -margins.Top,
    RenderUnderContent = true
};
pdfDocument.AddPdfPage(letterhead);

// A page of another document scaled to fit a rectangle, keeping its proportions
PdfPageElement pageElement = new PdfPageElement(sourcePdfBytes, 2)
{
    X = 0,
    Y = crtYPos,
    Width = 150,
    Height = 210,
    Opacity = 1,
    RotationDegrees = 0,
    IncludeAnnotations = true
};
PdfElementRenderInfo renderInfo = pdfDocument.AddPdfPage(pageElement);
PdfRectangleF bounds = renderInfo.LastPageRectangle.Bounds;
```

`references/examples.md` holds the complete code of all 2 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-pdf-pages.htm

## Filling Shapes with Gradients in PDF Documents

A linear gradient can replace the solid color when a shape of a PDF document is painted. Across the bounds of the shape, a `PdfGradientFill` object goes smoothly from its start color to its end color. The change follows one of the directions that the `PdfGradientDirection` enumeration lists.

### Directions and Colors of a Gradient

```csharp
PdfRectangleElement rectangle = new PdfRectangleElement(0, 0, 110, 60)
{
    GradientFill = new PdfGradientFill(PdfColor.LightSkyBlue, PdfColor.DarkBlue, PdfGradientDirection.Horizontal),
    BorderColor = PdfColor.DarkBlue,
    Border = new PdfLineStyle { LineWidth = 1f }
};
pdfDocument.AddRectangle(rectangle);
```

### Sizing a Shape from the Measured Width of a Text

```csharp
// The width of the text written with the font gives the width of its badge
float textWidth = badgeFont.GetTextWidth("GRADIENT FILL");
float badgeWidth = textWidth + 2 * badgePadding;

pdfDocument.AddRoundedRectangle(new PdfRoundedRectangleElement(badgeX, badgeY, badgeWidth, badgeHeight, badgeHeight / 2)
{
    GradientFill = new PdfGradientFill(PdfColor.LightSkyBlue, PdfColor.DarkBlue, PdfGradientDirection.Vertical),
    BorderColor = PdfColor.DarkBlue,
    Border = new PdfLineStyle { LineWidth = 0.5f }
});

// The text is centered in the badge from the measured width
PdfTextElement badgeText = new PdfTextElement("GRADIENT FILL", badgeFont)
{
    X = badgeX + badgePadding,
    Y = badgeY + (badgeHeight - badgeFont.Size) / 2 - 1,
    Width = textWidth + 2
};
pdfDocument.AddText(badgeText);
```

`references/examples.md` holds the complete code of all 3 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-gradient-fills.htm

## Rules valid for all samples in this skill

- A converter instance serves one conversion only. Every conversion needs a new converter, because the same
  instance throws on a second call.
- Assign the static field `Licensing.SerialNumber` one time in each process, ahead of the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a
  `CancellationToken`.

## Code you can run

The samples above are available in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
