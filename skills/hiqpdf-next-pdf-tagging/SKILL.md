---
name: hiqpdf-next-pdf-tagging
description: "Make existing PDF documents accessible by tagging them in .NET with the HiQPdf Next PdfTagger: a PDF that has no tags is auto tagged in reading order with headings, paragraphs, lists, tables, figures, captions, links and form fields and saved as PDF/UA-1 or PDF/UA-2; you can set the language, the title and the alternative text of images, charts and diagrams, get bookmarks added from the headings and read the tagging result."
---

# HiQPdf Next: accessibility tags for PDF documents

An existing PDF document without tags, for example one that came from an application with no accessibility support, gets its tags from the `PdfTagger` class. The tagger finds the headings, paragraphs, lists, tables, images, captions, footnotes, table of contents entries, links and form fields in the pages and writes them, in reading order, as the structure of the document. Page headers, page footers and decorations receive the artifact mark. Tagging does not change how the pages look, and you can save the document as PDF/UA-1 or PDF/UA-2.

The namespace is `HiQPdf.Next`. For the target platform, install one NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types in this skill

- **`PdfTagger`**: Gives tags to a PDF document in which there are none. It finds the headings, the paragraphs, the lists, the tables, the images, the links and the form fields of the pages and writes them in reading order as the document structure; page headers, page footers and decorations receive the artifact mark. Tagging leaves the look of the pages unchanged
- **`PdfTaggingResult`**: Describes the things tagging put into the document; read it from PdfTagger.Result once PdfTagger.AutoTag has run
- **`PdfTaggedImage`**: A drawing or an image that got a figure tag

In all there are 3 types with 49 public members. `references/api.md` lists every member together with
the summary shipped for it; when a member name is missing from that list, do not guess it.

## The steps of tagging

1. To load the document, call `new PdfTagger(pdfBytes)` or pass a file path. A protected document needs its password,
   which is the optional second argument. After loading, `PageCount` holds the number of pages and `IsTagged` says
   whether the document is a tagged PDF already.
2. Before you call `AutoTag`, set the options. `PdfStandard` selects the standard: `PdfStandard.PdfUa1` is the default, and
   the other values are `PdfUa2` and `None`, which produces a tagged PDF with no standard identification. `Language` and `Title`
   serve a document in which they are not declared. For the alternative text of figures use `ImageAlternativeText`, whose
   default is `Image`, or `ImageAlternativeTextProvider` when each figure should get a text of its own. `DrawingsAsFigures`
   makes figures of charts and diagrams, and `ImagesAsArtifacts` is meant for images that only decorate.
   `FirstTableRowIsHeader` and `AddBookmarks` are both `true` by default.
3. Call `AutoTag()` or `AutoTagAsync(cancellationToken)`. The call works out the document structure and puts tags on the
   content. `RunTimeoutSec` limits how many seconds the page analysis may take; its default is 120.
4. Read `Result`, which is a `PdfTaggingResult`. It counts the headings, paragraphs, lists, tables, captions, footnotes, links
   and form fields, reports the bookmarks that were added, and returns every figure as a `PdfTaggedImage` object along with
   the alternative text it was given. Pages that show nothing but an image, which is the case for scanned pages, appear
   in `PagesWithoutText`, and pages that stayed unchanged in `UntaggedPages`. `FontsNotEmbedded` and `FontsWithoutUnicode`
   name the fonts for which PDF/UA demands embedding or Unicode values.
5. Write the tagged document with `Save()` or `SaveToFile(path)`, or with the `Async` variant of either. From then on,
   `Result.Title` and `Result.Language` contain the title and the language that went into the file. One tagger can save
   one time only, so each document needs a new tagger. Because `PdfTagger` is disposable, create it inside a `using` statement.

Unless `ReplaceExistingTags` is set, the tagger does not touch a document that is a tagged PDF already. With a standard
selected, standard fonts that the document uses but does not embed give way to embedded fonts, and the text stays
where it was. Set `KeepStandardFonts` to leave those fonts alone, or call `PdfFontManager.SetStandardFontSubstitute` to
choose the replacement for a standard font. The Core component contains `PdfTagger`, and you set the serial number the same way as with the other components (see `hiqpdf-licensing`).

A document that the library generates gets its standard when it is created instead: use `Document.PdfStandard` on the
converters or `PdfDocument` (see `hiqpdf-next-pdf-standards`). `TaggedPdfToMarkdownConverter` relies on the tags of a tagged document
to convert it to Markdown (see `hiqpdf-next-to-markdown`).

## Automatic Tagging of a PDF for Accessibility

Use the `PdfTagger` class when an existing PDF document has no tags, as happens with a document produced by an application that lacks accessibility support. In the pages it finds headings, paragraphs, lists, tables, images, captions, footnotes, entries of a table of contents, links and form fields. These become the document structure, written in reading order; decorations, page headers and page footers are marked as artifacts. Figure tags can also go on charts and diagrams. After tagging the pages look as they did before, and saving as PDF/UA-1 or PDF/UA-2 is possible.

### Tagging One PDF Document

```csharp
// Load the PDF document to tag
using PdfTagger pdfTagger = new PdfTagger("report.pdf");

// Find the structure of the document and tag its content
pdfTagger.AutoTag();

// Save the tagged document to a file
pdfTagger.SaveToFile("report_tagged.pdf");
```

### The PDF Standard, the Language and the Title

```csharp
// Write the tagged document as PDF/UA-2
pdfTagger.PdfStandard = PdfStandard.PdfUa2;

// The language and the title, for a document that does not declare them
pdfTagger.Language = "en-US";
pdfTagger.Title = "Annual Review";
```

### Charts, Diagrams and Images

```csharp
pdfTagger.ImageAlternativeText = "Illustration";

// Tag the charts and the diagrams as figures
pdfTagger.DrawingsAsFigures = true;

// A text of its own for each chart
pdfTagger.ImageAlternativeTextProvider = figure =>
    figure.IsDrawing ? "Chart on page " + figure.PageNumber : null;
```

### The Result of Tagging

```csharp
pdfTagger.AutoTag();

PdfTaggingResult result = pdfTagger.Result;
Console.WriteLine($"Headings: {result.Headings}, tables: {result.Tables}, figures: {result.Images.Length}");

// The scanned pages have no text to tag
if (result.PagesWithoutText.Length > 0)
    Console.WriteLine("Pages without text: " + string.Join(", ", result.PagesWithoutText));
```

This topic has 5 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/auto-tag-pdf-for-accessibility.htm

## What holds for all the samples of this skill

- One document is tagged and saved by one `PdfTagger` object, so each document gets a new object.
- The static field `Licensing.SerialNumber` gets its value one time per process, ahead of any conversion.
- For `AutoTag`, `Save` and `SaveToFile` there are asynchronous variants; their names end in `Async` and they accept a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
