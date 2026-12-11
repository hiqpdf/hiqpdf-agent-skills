---
name: hiqpdf-next-pdf-split
description: "Split PDF documents that already exist and extract their pages from .NET code through HiQPdf Next PdfSplit: a single page, one range, or several page ranges like 1,3-5,8-; splitting by page ranges or by a page count; page removal; sources protected by a password; security and document information for the documents that are extracted."
---

# HiQPdf Next: PDF document splitting

Use the `PdfSplit` class to take pages out of a PDF document that already exists, to remove pages from it, or to divide it into several documents, either by page ranges or by a page count. Content, links, bookmarks, form fields and annotations stay on the extracted pages. Load the document from memory or from a file, and pass the password if the document is protected. Its page count is in `PdfSplit.PageCount`.

Use the `HiQPdf.Next` namespace. Add a single NuGet package, the one built for your target platform, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types in this skill

- **`PdfSplit`**: Produces new PDF documents out of the pages of a PDF document. A new document can hold one range of pages, the pages that page ranges select, one part of the source divided into parts with a given page count, or the source minus some pages. Form fields, annotations, bookmarks and scripts remain on the extracted pages. The loaded document may have a password

This skill covers 1 type with 15 public members. For every member and its shipped
summary, read `references/api.md`. When a member name is missing from that file, never guess it.

## Which method to call

| What you need | Method to call | What it returns |
|---|---|---|
| A single page | `ExtractPage(pageNumber)` | `byte[]` |
| Pages in one range | `ExtractPages(firstPage, lastPage)`, `ExtractPagesToFile(...)` | a file or `byte[]` |
| Pages that page ranges select, ordered as the ranges are | `ExtractPages("1,3-5,8-")` | `byte[]` |
| The whole document minus some pages | `RemovePages("2,4-")` | `byte[]` |
| Parts that each have a fixed page count | `SplitByPageCount(pagesPerPart)`, `SplitByPageCountToFiles(...)` | a document for every part |
| A part for every page ranges text | `SplitByPageRanges(...)` | a document for every part |

Numbering of pages is 1-based. Write a page ranges text as page numbers and ranges with commas between them. When a
range has no end, as in `8-`, it runs up to the last page. All extracted documents receive `Properties`, `Security` and
`Viewer`; where you leave these unset, the loaded document supplies the values. Because `PdfSplit` is disposable,
construct it inside a `using` statement. Pages are inserted, moved, rotated or removed in place by `PdfEditor`
(`hiqpdf-next-pdf-edit`), and documents are joined by `PdfMerge` (`hiqpdf-next-pdf-merge`).

## Splitting a PDF Document

### Page Extraction and Removal

```csharp
using PdfSplit pdfSplit = new PdfSplit(inputPdfBytes, null);

// One page, a range of pages and the pages of several ranges
byte[] pagePdf = pdfSplit.ExtractPage(2);
byte[] pagesPdf = pdfSplit.ExtractPages(2, 4);
byte[] rangesPdf = pdfSplit.ExtractPages("1,3-4,6-");

// The loaded document without some pages
byte[] remainingPdf = pdfSplit.RemovePages("2,5");
```

### Division into Several Documents

```csharp
// Two pages per document
List<byte[]> parts = pdfSplit.SplitByPageCount(2);

// One document for each range
List<byte[]> chapters = pdfSplit.SplitByPageRanges(new[] { "1-2", "3-5", "6-" });
```

`references/examples.md` has the full code for the 3 samples of this topic.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/split-pdf-documents.htm

## Rules for all the samples in this skill

- One converter instance serves one conversion. Build a new converter each time,
  since the same instance throws on its second call.
- The field `Licensing.SerialNumber` is static: the process sets it a single time, and no conversion may run before that.
- All conversion methods come with an asynchronous counterpart whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles at https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
