---
name: hiqpdf-next-pdf-metadata
description: "Define the description of a PDF document and the way viewers open it with HiQPdf Next: title, author, subject, keywords, creator, dates, language of the document, page layout, page mode, behaviour in full screen, order of the text, print scaling that the print dialog proposes, and the remaining viewer preference flags."
---

# HiQPdf Next: document information and viewer preferences

Several PDF viewer preferences can be set with HiQPdf HTML to PDF Converter; a PDF viewer applies them when it displays the generated PDF document. The menu and the toolbar of the viewer can be hidden, the viewer can be told to show the bookmarks, the thumbnails or the attachments at first, and a page layout of one or two columns can be chosen.

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`PdfProperties`**: Sets, for the PDF document that the converter generates, the title, the subject, the keywords, the author and the date of creation
- **`PdfViewer`**: The class of the PDF viewer preferences. It determines how a PDF viewer displays the PDF document that the HTML to PDF converter created
- **`PdfPageLayout`**: Which page layout applies while the document is shown
- **`PdfPageMode`**: Which page mode applies while the document is shown
- **`PdfFullScreenExitMode`**: The page mode that the viewer takes after it leaves full screen
- **`PdfReadingOrder`**: In what reading order the document is displayed
- **`PdfPrintScaling`**: The page scaling that is the default selection in the PDF viewer's print dialog

Types: 7. Public members: 38. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

## Setting PDF viewer preferences for the generated PDF document

### Scaling for printing

```csharp
htmlToPdfConverter.Document.Viewer.PrintScaling = PdfPrintScaling.None;
```

The page scaling that the viewer's print dialog proposes is chosen with `PdfViewer.PrintScaling`.
With `PdfPrintScaling.None` the pages are printed at actual size, which forms, labels and other documents
that are measured on paper require. `PdfPrintScaling.AppDefault` is the default value and lets the viewer decide the scaling.

`references/examples.md` has the full code for this topic (samples: 3).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-viewer-settings.htm

- Setting PDF viewer preferences for the generated PDF document: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-viewer-settings.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
