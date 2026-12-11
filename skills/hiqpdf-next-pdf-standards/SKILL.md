---
name: hiqpdf-next-pdf-standards
description: "Generate PDF that complies with a standard using HiQPdf Next: every PdfStandard value, among them PDF/UA-1, PDF/UA-2, Well-Tagged PDF (WTPDF 1.0), PDF/A-2, PDF/A-3, PDF/A-4 and the combined profiles, how the HTML supplies the document structure, and tagging of single elements through structure roles, alternate text, actual text, language and role maps."
---

# HiQPdf Next: compliance with PDF/UA and PDF/A

To make HiQPdf HTML to PDF Converter generate PDF documents that comply with accessibility and archival standards automatically, set the `Document.PdfStandard` property. The `HtmlToPdf.Document` property gives access to an object of type `Document`

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`PdfStandard`**: The level of compliance with PDF standards chosen for the PDF document that is generated
- **`PdfAccessibilityProperties`**: Accessibility metadata of an element, which decides the way the element is placed in the structure tree of a tagged PDF
- **`PdfStructureType`**: Names the role in the PDF logical structure that a content element receives in a tagged document

Types: 3. Public members: 49. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

## From HTML to PDF/UA and PDF/A

Choose the standard on the converter before you convert. No other line of the code has to change.
If `PdfProperties.Title` has no value, the HTML `title` element supplies the title of the document.
The value of `PdfProperties.Language` becomes the language of the document.

```csharp
var converter = new HtmlToPdf();
converter.Document.PdfStandard = PdfStandard.PdfUa2;   // PdfUa1, PdfA2b, PdfUa1PdfA2b, PdfUa2PdfA4, ...
converter.Document.Properties.Language = "en-US";
byte[] pdf = converter.ConvertUrlToMemory(url);
```

The default value is `PdfStandard.None`. It gives a plain PDF that has no structure tree. When a tagged
standard is selected, the HTML is the source of the document structure. Headings, paragraphs, lists,
tables and their header cells, links and the alternate text of images are transferred to the PDF, and
so are the language and the title of the document. To obtain a complete accessible document, put that
structure in the HTML: `th` cells, `alt` attributes and a `lang` attribute.

Well-Tagged PDF 1.0 documents result from `PdfStandard.Wtpdf1`, `Wtpdf1PdfA4` and `Wtpdf1PdfA4f`. These documents are
identified as PDF/UA-2 too, and their file format is PDF 2.0. At least one embedded file is required by `PdfA4f`,
`PdfUa2PdfA4f` and `Wtpdf1PdfA4f`. An electronic invoice (Factur-X, ZUGFeRD) is a PDF/A-3 document; the
`hiqpdf-next-electronic-invoices` skill covers it.

For documents generated with a PDF standard, `Document.ReorderRightToLeftText` makes the converter store right to left
text, Arabic, Hebrew or Persian for instance, in reading order. If most of the text of a document is of that kind, the
document also gets marked as read from right to left. The default is `false`, and the setting is rarely necessary. Turn
it on when text that a user copies from such a document in a PDF viewer has to come out in reading order.

On their `Document`, the converters for Word, Excel, RTF and Markdown accept these same `PdfStandard` values; see
`hiqpdf-next-document-converters`. To tag an existing PDF document that has no tags and save it as PDF/UA-1 or PDF/UA-2,
use `PdfTagger`, described in `hiqpdf-next-pdf-tagging`. To convert a tagged PDF document to Markdown on the basis of its
structure, use `TaggedPdfToMarkdownConverter`, described in `hiqpdf-next-to-markdown`.

## Creating documents that comply with PDF/UA and PDF/A

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdfua-and-pdfa-documents.htm

## Creating PDF/UA and PDF/A documents

When a PDF is built from scratch with `PdfDocument`, it can follow an accessibility standard (PDF/UA) or an archival standard (PDF/A). The only step needed is to set `PdfDocumentCreateSettings.PdfStandard` on the `PdfDocumentCreateSettings` object that the constructor receives. The document that the library then writes conforms to the standard you selected.

### Configuring the standard, the language and the page setup

```csharp
PdfDocumentCreateSettings settings = new PdfDocumentCreateSettings
{
    PageSize = PdfPageSize.A4,
    PageOrientation = PdfPageOrientation.Portrait,
    Margins = new PdfMargins(36, 36, 36, 36),
    PdfStandard = PdfStandard.PdfUa2PdfA4,
    Language = "en-US"
};
using PdfDocument pdfDocument = new PdfDocument(settings);
pdfDocument.Properties.Title = "Accessibility and Archival Demo";
pdfDocument.Viewer.DisplayDocTitle = true;
```

`references/examples.md` has the full code for this topic (samples: 2).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-standards.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
