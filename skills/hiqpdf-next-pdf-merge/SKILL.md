---
name: hiqpdf-next-pdf-merge
description: "Merge PDF documents in .NET using PdfMerge from HiQPdf Next: add whole documents or chosen page ranges, blank pages and image pages, keep the form fields, bookmarks, annotations and internal links, set new bookmarks and an open action, put a footer on every page, secure and sign the merged PDF, render several HTML documents into one PDF with PdfDocument.AddHtml, and wrap a generated PDF with existing documents through AddStartPdf and AddEndPdf."
---

# Combining and merging PDFs with HiQPdf Next

Use the `PdfMerge` class to build one PDF document out of PDF documents, selected pages of such documents, blank pages and images. Form fields, bookmarks, annotations, internal links and scripts of the source documents survive the merge. There is also a way to render several HTML documents in sequence into one PDF: `PdfDocument.AddHtml` does it, and no separate PDF per HTML document has to be produced first.

All types are in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package
to install: `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Types this skill covers

- **`PdfMerge`**: Produces a single PDF document from PDF documents or selected pages of them, from blank pages and from images. Whatever the merged documents contain as form fields, bookmarks, annotations, internal links and scripts is preserved. The documents that are merged can be password protected
- **`PdfMergeInfo`**: The PdfMerge class exposes an object of this type. It reports details, among them how many pages were produced in total and how many pages each merged document contributed

These are 2 types with 40 public members. For every member and its shipped summary, read
`references/api.md`; if a member name does not appear there, do not guess it.

| Goal | Member to use |
|---|---|
| Append a complete document, read from a file or from memory, giving its password | `AddPdf` |
| Append only some pages, chosen by a range or by page ranges like `"1,3-5,8-"` | `AddPdfPages` |
| Insert a page that is blank or a page that shows an image | `AddBlankPage`, `AddImagePage` |
| When field names repeat across the merged documents, keep their form fields apart | `KeepFieldsSeparate = true` |
| Decide whether the bookmarks of the merged documents stay, and add new bookmarks | `KeepSourceBookmarks`, `Bookmarks` |
| Set the open action, the document information, security, viewer preferences and a signature | `OpenAction`, `Properties`, `Security`, `Viewer`, `DigitalSignature` |
| Draw a footer or a stamp on each page | `AddHtmlTemplate` |
| Make the form fields static | `Flatten = true` |

Each add method returns a page number: the 1-based position, inside the merged document, of the first page it added.
A bookmark or the open action can point to that page. Read `PageCount` for the page total of the merged document.
For extracting or splitting pages the class is `PdfSplit` (`hiqpdf-next-pdf-split`).

## Merging multiple HTML

The complete code for this topic, 1 sample, is in `references/examples.md`.

The whole topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/merge-multiple-html-to-pdf.htm

- Documentation page on merging multiple HTML to PDF: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/merge-multiple-html-to-pdf.htm

## Merging PDF documents

With the `PdfMerge` class, PDF documents or selected pages of them go into a single PDF document together with blank pages and images. Their form fields, bookmarks, annotations, internal links and scripts stay in place in the result. Sources protected by a password are accepted. The result can be given document information, security options, viewer preferences, bookmarks, an open action and a digital signature of its own. HTML templates, a footer with the page numbers for example, can be drawn in all of its pages.

### Adding pages and documents

```csharp
using PdfMerge pdfMerge = new PdfMerge();

// The add methods return the number of the first added page in the merged document
int firstDocumentPage = pdfMerge.AddPdf(firstPdfBytes);

// A blank page between the documents
int blankPage = pdfMerge.AddBlankPage(PdfPageSize.A4, PdfPageOrientation.Portrait);

// Selected pages of the second document, in the order of the ranges
int secondDocumentPage = pdfMerge.AddPdfPages(secondPdfBytes, "1,3-", null);

byte[] mergedPdf = pdfMerge.Save();
```

### Bookmarks and form fields

```csharp
pdfMerge.KeepFieldsSeparate = true;
pdfMerge.KeepSourceBookmarks = true;
pdfMerge.Bookmarks.Add("First document", firstDocumentPage, PdfLinkPageLocation.FitPage());
pdfMerge.Bookmarks.Add("Second document", secondDocumentPage, PdfLinkPageLocation.FitPage());
```

### Merged document properties

```csharp
pdfMerge.Properties.Title = "Merged Document";
pdfMerge.OpenAction = new PdfGoToPageAction(secondDocumentPage, PdfLinkPageLocation.FitPage());

PdfHtmlTemplate footer = pdfMerge.AddHtmlTemplate(0, 0, 300, 30,
    "<div style=\"font-family: Arial; font-size: 10px;\">Page {page_number} of {total_pages}</div>", null);
footer.HorizontalAlign = PdfTemplateHorizontalAlign.Center;
footer.VerticalAlign = PdfTemplateVerticalAlign.Bottom;
```

For the full code of the 4 samples of this topic, open `references/examples.md`.

Read the full topic here: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/merge-pdf-documents.htm

## Rules for every sample

- One converter instance does one conversion. Make a new converter each time,
  because a second call on an instance already used throws.
- Assign the static field `Licensing.SerialNumber` one time in the process, ahead of any conversion.
- Each conversion method also comes in an asynchronous form, named with the ending `Async`, which accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
