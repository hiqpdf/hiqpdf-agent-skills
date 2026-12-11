---
name: hiqpdf-next-pdf-annotations
description: "Put clickable link annotations and sticky-note text annotations on generated or existing PDFs: with HiQPdf Next a link gets an internal page destination or an external URL and its border and highlight styles, and a note gets its icon, colour and opacity."
---

# HiQPdf Next: annotations for links and text notes

A link annotation makes any rectangle of a page a hotspot that reacts to a click. A click on it either opens an external URL or goes to a destination in the same document. The annotation describes nothing but the click target. What the reader sees, usually blue underlined text or a button with a border, is not part of it: render that content on the same area yourself with AddText or AddRectangle.

The namespace is `HiQPdf.Next`. For the target platform, install one NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types in this skill

- **`PdfLinkAnnotation`**: A hyperlink annotation on a PDF page that can be clicked. Build the link with a static factory method (PdfLinkAnnotation.FromUrl, PdfLinkAnnotation.ToPage or PdfLinkAnnotation.ToPageLocation) and hand it to AddLinkAnnotation of the document, the editor or the merger. To comply with PDF/UA, give PdfLinkAnnotation.Description an alternative description that is meaningful
- **`PdfLinkBorderStyle`**: The style of the border around the hotspot of a PdfLinkAnnotation. PdfLinkBorderStyle.None is the default -- the usual choice for text hyperlinks, because there the text content underneath already implies which area can be clicked
- **`PdfLinkHighlightMode`**: The visual feedback that a PdfLinkAnnotation hotspot gives at the moment the user activates it
- **`PdfLinkPageFit`**: The page-fit type; PdfLinkPageLocation uses it to say how the target page appears after the link was followed
- **`PdfLinkPageLocation`**: Says where the target page is positioned and how far it is zoomed once a PdfLinkAnnotation made with PdfLinkAnnotation.ToPageLocation was followed. Construct an instance with a static factory method: PdfLinkPageLocation.FitPage, PdfLinkPageLocation.FitWidth, PdfLinkPageLocation.FitHeight or PdfLinkPageLocation.AtCoordinates
- **`PdfTextAnnotation`**: An annotation in the sticky-note style, shown on a given page of the PDF as an icon that can be clicked. A click on the icon brings up a popup holding the note text. The Comments panel of the viewer lists the annotation too, next to all other comments. Get an instance from PdfTextAnnotation.Create and hand it to AddTextAnnotation of the document, editor or merger
- **`PdfTextAnnotationIcon`**: The icon that a sticky-note text annotation shows on the surface of the page

In all there are 7 types with 48 public members. `references/api.md` lists every member together with
the summary shipped for it; when a member name is missing from that list, do not guess it.

## Link Annotations in a New PDF Document

### Links to an External URL

```csharp
PdfTextElement t = new PdfTextElement("Visit hiqpdf.com", linkFont) { X = 0, Y = crtYPos };
var info = pdfDocument.AddText(t);
var b = info.LastPageRectangle.Bounds;

PdfLinkAnnotation link = PdfLinkAnnotation.FromUrl(
    url: "https://www.hiqpdf.com",
    pageNumber: 1,
    x: b.X, y: b.Y, width: b.Width, height: b.Height);
link.Description = "HiQPdf homepage";
link.BorderStyle = PdfLinkBorderStyle.None;

pdfDocument.AddLinkAnnotation(link);
```

This topic has 3 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-link-annotations.htm

## Link Annotations in an Existing PDF

To put new content into an existing PDF and leave the rest of the document as it was written, use the `PdfEditor` class. Create the editor from the bytes of the source PDF or from its file path; a password is optional. The editor inherits the page geometry that the source document already has and the standard that it claims. The dedicated Add methods place content at absolute coordinates of a page. Those that draw page content, AddText, AddImage and AddHtml among them, expect the number of the target page as their first argument. When content is too large for the page, it goes on either on the next pages of the document, if the element is set to continue, or, if InsertContinuationPages is true, on pages that are inserted behind the current one. Call `PdfEditor.Save` to produce the modified PDF.

### Links to an External URL

```csharp
PdfTextElement t = new PdfTextElement("Visit hiqpdf.com", linkFont) { X = 0, Y = crtYPos };
var info = pdfEditor.AddText(currentPage, t);
var b = info.LastPageRectangle.Bounds;

PdfLinkAnnotation link = PdfLinkAnnotation.FromUrl(
    url: "https://www.hiqpdf.com",
    pageNumber: currentPage,
    x: b.X, y: b.Y, width: b.Width, height: b.Height);
link.Description = "HiQPdf homepage";
link.BorderStyle = PdfLinkBorderStyle.None;
pdfEditor.AddLinkAnnotation(link);
```

This topic has 2 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-link-annotations-to-existing-pdf.htm

## Text Annotations in a New PDF Document

A text annotation, also called a sticky note, is a small marker that sits on a PDF page. A click on the marker opens a popup with a text comment in it. Review feedback, comments inside a document and annotations made in collaboration are normally done with this mechanism.

### The Author and the First State of the Popup

```csharp
PdfTextAnnotation ann = PdfTextAnnotation.Create(
    contents: "Please confirm the issue date before mailing.",
    pageNumber: 1, x: 30, y: 200);
ann.Icon = PdfTextAnnotationIcon.Comment;
ann.Author = "Jane Reviewer";
ann.Open = true;
pdfDocument.AddTextAnnotation(ann);
```

This topic has 3 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-text-annotations.htm

## Text Annotations in an Existing PDF

With the `PdfEditor` class, new content goes into an existing PDF while the remaining parts of the document are not rewritten. Pass the source PDF to the constructor as bytes or as a file path, plus a password when there is one. Both the existing page geometry of the source document and the standard it claims carry over to the editor. Use the dedicated Add methods to add content; they work with absolute page coordinates. The first argument of a method that draws page content, for example AddText, AddImage or AddHtml, is the target page number. If an element is set to continue, the part of its content that the page cannot hold is drawn on the pages that follow in the document; if InsertContinuationPages is true, that part is drawn on new pages inserted after the current page. `PdfEditor.Save` produces the PDF with the modifications.

### The Author and the First State of the Popup

```csharp
PdfTextAnnotation ann = PdfTextAnnotation.Create(
    contents: "Please confirm the issue date before mailing.",
    pageNumber: 1, x: 30, y: 200);
ann.Icon = PdfTextAnnotationIcon.Comment;
ann.Author = "Jane Reviewer";
ann.Open = true;
pdfEditor.AddTextAnnotation(ann);
```

This topic has 2 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-text-annotations-to-existing-pdf.htm

## What holds for all the samples of this skill

- A converter instance serves one conversion only: the second call on it throws,
  so create a new converter each time.
- The static field `Licensing.SerialNumber` gets its value one time per process, ahead of any conversion.
- For each conversion method there is an asynchronous variant; its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
