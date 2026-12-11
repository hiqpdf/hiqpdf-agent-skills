---
name: hiqpdf-next-pdf-edit
description: "Edit a PDF that already exists with the HiQPdf Next PdfEditor class in .NET: place text, images, shapes, HTML content, HTML rendered as an image, pages taken from other PDFs and HTML templates on the loaded pages, insert, move, rotate or remove pages, append blank pages, flatten the document and save it. Choose this skill for stamping, watermarking and post-processing work."
---

# HiQPdf Next: changing a PDF that already exists

With the `PdfEditor` class, new content goes into an existing PDF and the remainder of the document is not rewritten. To create the editor, pass the bytes or the file path of the source PDF, plus a password when one is needed. The editor takes over the standard that the source document claims and the geometry its pages already have. Use the dedicated Add methods to put content at absolute coordinates in a page; the first argument of each Add method is the number of the target page. When the rendered content needs more room than is available, the engine creates a new page automatically. Call `PdfEditor.Save` to get the modified PDF.

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`PdfEditor`**: Edits PDF documents that exist already. It adds HTML content, text, images and shapes, form fields and annotations, fills the form fields already present, inserts, moves and rotates pages, and sets metadata, security options and digital signatures. A position in a page is given in points, counted from the top left corner of the page as displayed, which means a rotated page is edited as the viewer shows it. To produce the final PDF and free the resources, call PdfEditor.Save or PdfEditor.SaveToFile. When the document is password protected, open it with the password; the saved result is unprotected unless you set new security options. If digital signatures are already present in the document, only a new digital signature, long-term validation data and form field values are accepted. They are written as incremental updates, so the existing signatures remain valid, and every other change is refused

Types: 1. Public members: 68. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

Other skills describe further work done by `PdfEditor`. Signing an existing document and adding signature fields or
long-term validation data: `hiqpdf-next-security-signatures`. Embedding an electronic invoice in a PDF/A-3 document:
`hiqpdf-next-electronic-invoices`. Filling, flattening and adding form fields through `Form` and `AddFormField`:
`hiqpdf-next-pdf-forms`. Editing the bookmarks and the open action through `Bookmarks` and `OpenAction`:
`hiqpdf-next-bookmarks-and-toc`.

| Goal | Member to use |
|---|---|
| Get the page count | `PageCount` |
| Append a blank page, sized like the last page or with a size you give | `AddPage()`, `AddPage(pageSize, orientation)` |
| Pages: insert, move, remove | `InsertPage`, `MovePage`, `RemovePage`, `RemovePages("2,4-")` |
| Turn a page | `RotatePage(page, degrees)` increases the current rotation, `SetPageRotation(page, rotation)` replaces it |
| HTML drawn as text and vectors, starting at a position and continuing over the following pages | `AddHtml(pageNumber, PdfHtmlElement)` |
| HTML drawn as an image | `AddHtmlImage(pageNumber, PdfHtmlImageElement)` |
| One page of a different PDF, drawn on a page | `AddPdfPage(pageNumber, PdfPageElement)` |
| Make the form fields static and leave no form | `Flatten = true` |
| For the saved document: document information, viewer preferences and security | `Properties`, `Viewer`, `Security` |
| The same data as found in the loaded document | `PropertiesInfo`, `ViewerInfo`, `SecurityInfo`, `SignatureInfo` |

The editor numbers pages 1-based. Before content is added to a page, the page operations that concern it are carried out.
Bookmarks and an open action that were set in the editor still point to the same pages afterwards.

## Adding text to a loaded PDF

### Opening the source PDF

```csharp
string password = string.IsNullOrEmpty(ownerPassword) ? userPassword : ownerPassword;
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, password);
```

### AddText, the page cursor and flow over several pages

```csharp
PdfTextElement element = new PdfTextElement(text, font) { X = 0, Y = crtYPos, Width = contentWidth };
var info = pdfEditor.AddText(currentPage, element);
currentPage = info.LastPageRectangle.PageNumber;        // follow the engine if it overflowed
crtYPos = (int)info.LastPageRectangle.Bounds.Bottom + ySeparator;
```

`references/examples.md` has the full code for this topic (samples: 4).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-text-to-existing-pdf.htm

## Adding images to a loaded PDF

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-images-to-existing-pdf.htm

## Adding shapes to a loaded PDF

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-shapes-to-existing-pdf.htm

## Adding polylines, polygons and paths to a loaded PDF

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-paths-and-polygons-to-existing-pdf.htm

## Adding HTML to a loaded PDF

To render HTML content in the pages of a loaded document, call `PdfEditor.AddHtml(Int32, PdfHtmlElement)` on the `PdfEditor` object; `PdfEditor.AddHtmlAsync(Int32, PdfHtmlElement, CancellationToken)` does the same work asynchronously. Both receive the number of the page in which the content begins and a `PdfHtmlElement`, which is the element this topic describes. The element supplies the start position, measured from the top left corner of the page. Content that does not fit goes on to the following pages and is laid out there between the continuation margins of the element. Links and form fields found in the content are preserved, and the outline built from the HTML headings is added to the document bookmarks. For a tagged document, a PDF/UA document for instance, rendering follows the standard of that document and the structure of the content becomes part of its structure tree.

### Position, width and continuation

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

PdfHtmlElement htmlElement = new PdfHtmlElement(htmlString, baseUrl)
{
    X = 36,
    Y = 120,
    Width = 523,
    // The pages where the content continues are inserted after the first page
    InsertContinuationPages = true,
    ContinuationTopMargin = 72,
    ContinuationBottomMargin = 72
};
PdfHtmlRenderInfo htmlRenderInfo = pdfEditor.AddHtml(1, htmlElement);

// The elements added after the content go below it, in its last page
int lastPage = htmlRenderInfo.LastPageNumber;
float crtYPos = htmlRenderInfo.LastPageRectangle.Bounds.Bottom + 15;
```

### Converter settings and where the elements were rendered

```csharp
htmlElement.Converter.MediaType = "print";
htmlElement.Converter.Document.GenerateDocumentOutline = true;
htmlElement.HtmlElementsInfoSelector = "h1, h2";

PdfHtmlRenderInfo htmlRenderInfo = pdfEditor.AddHtml(1, htmlElement);
foreach (HtmlElementInfo elementInfo in htmlRenderInfo.HtmlElementsInfo.Elements)
{
    foreach (PdfRenderedRectangle rectangle in elementInfo.RenderedRectangles)
        Console.WriteLine("{0} on page {1} at {2}", elementInfo.TagName, rectangle.PageNumber, rectangle.Bounds);
}
```

`references/examples.md` has the full code for this topic (samples: 3).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-html-to-existing-pdf.htm

## Adding HTML as an image to a loaded PDF

To draw an HTML document as an image in one page of a loaded document, call `PdfEditor.AddHtmlImage(Int32, PdfHtmlImageElement)` on the `PdfEditor` object. Its arguments are the number of the page that receives the drawing and a `PdfHtmlImageElement`, which is the element this topic describes. When a document is edited, the element position counts from the top left corner of the page. An image that is too wide is reduced in scale until it ends at the right edge of the page.

### Image that continues on the following pages

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

int pageNumber = pdfEditor.AddPage();
PdfHtmlImageElement htmlImage = new PdfHtmlImageElement(htmlCode, baseUrl)
{
    X = 36,
    Y = 72,
    Resolution = 150,
    ContinueOnNextPage = true,
    // The pages where the image continues are inserted after the current page
    InsertContinuationPages = true,
    ContinuationTopMargin = 36,
    ContinuationBottomMargin = 36
};
PdfImageRenderInfo htmlImageInfo = pdfEditor.AddHtmlImage(pageNumber, htmlImage);

byte[] outPdfBuffer = pdfEditor.Save();
```

`references/examples.md` has the full code for this topic (samples: 2).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-html-as-image-to-existing-pdf.htm

## Drawing pages from other PDF documents in a loaded PDF

To place a page from a different PDF document in the pages of a loaded document, call `PdfEditor.AddPdfPage(Int32, PdfPageElement)` on the `PdfEditor` object. Pass the number of the target page and a `PdfPageElement`, which is the element this topic describes. Either the original size of the drawn page is kept, or the page is scaled until it fits a width and height that you give. A rotation around a pivot point and an opacity are possible as well. If the annotations are included, the edited page receives the links and the form fields that the drawn page has.

### Drawing a page in the edited pages

```csharp
using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, null);

for (int pageNumber = 1; pageNumber <= pdfEditor.PageCount; pageNumber++)
{
    // The letterhead page under the content of each page, at its own size
    PdfPageElement pageElement = new PdfPageElement(letterheadPdfBytes, 1)
    {
        X = 0,
        Y = 0,
        Opacity = 1,
        RenderUnderContent = true,
        IncludeAnnotations = true
    };
    PdfElementRenderInfo renderInfo = pdfEditor.AddPdfPage(pageNumber, pageElement);
}

byte[] outPdfBuffer = pdfEditor.Save();
```

`references/examples.md` has the full code for this topic (samples: 2).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-pdf-pages-to-existing-pdf.htm

## Adding, inserting, moving, rotating and removing PDF pages

Page changes in an existing PDF document are also made with `PdfEditor`. Blank pages can be appended after the last page or inserted at a chosen position, and pages can be moved to a different position, rotated or removed. None of these operations alters the content, links or bookmarks that the existing pages have.

### Adding and inserting pages

```csharp
// Insert a blank page of the chosen size before the first page. The existing pages
// are shifted and keep their content, links and bookmarks
int coverPageNumber = pdfEditor.InsertPage(1, PdfPageSize.A4, PdfPageOrientation.Portrait);

// Add a blank page at the end of the document, with the size of the last page
int lastPageNumber = pdfEditor.AddPage();
```

### Moving pages

```csharp
// Move a page to another position; the pages in between are shifted
pdfEditor.MovePage(movePageNumber, moveToPageNumber);
```

### Rotating pages

```csharp
// Rotate the page clockwise by a multiple of 90 degrees. The rotation is added to the
// current rotation of the page; SetPageRotation would set an absolute rotation instead.
// A page is rotated before content is added to it
pdfEditor.RotatePage(rotatePageNumber, 90);

// A note at the bottom of the rotated page, placed in the page as it is displayed:
// a rotation of 90 or 270 degrees swaps its width and height
PdfPageInfo rotatedPageInfo = pdfEditor.GetPdfPageInfo(rotatePageNumber);
bool turned = rotatedPageInfo.Rotation % 180 != 0;
float displayedWidth = turned ? rotatedPageInfo.PageSize.Height : rotatedPageInfo.PageSize.Width;
float displayedHeight = turned ? rotatedPageInfo.PageSize.Width : rotatedPageInfo.PageSize.Height;
PdfTextElement rotatedPageText = new PdfTextElement("This page was rotated by 90 degrees", noteFont)
{
    X = 36,
    Y = displayedHeight - 60,
    Width = displayedWidth - 72
};
pdfEditor.AddText(rotatePageNumber, rotatedPageText);
```

### Removing pages

```csharp
// The pages are removed first, so the ranges refer to the pages of the loaded document. The
// ranges are 1-based, for example "2,4-5" or "3-" for the pages from the third one to the end
pdfEditor.RemovePages("2,4-5");
```

`references/examples.md` has the full code for this topic (samples: 5).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-insert-move-rotate-and-remove-pdf-pages.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
