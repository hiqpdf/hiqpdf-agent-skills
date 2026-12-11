---
name: hiqpdf-next-html-element-mapping
description: "Pick with CSS selectors which parts of an HTML page HiQPdf Next converts or leaves out, and find the place of each element in the PDF afterwards: ConvertedElementsSelector, ExcludedElementsSelector, HtmlElementsInfo, the positions in HtmlElementInfo, iframes and hidden elements."
---

# HiQPdf Next: choose HTML elements and get their position in the PDF

To convert just some parts of an HTML page to PDF, give a CSS selector that matches them. The selector determines exactly what content goes into the PDF. The elements it does not select are either removed or only hidden, as you decide.

All types are in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package
to install: `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Types this skill covers

- **`HtmlElementInfo`**: Holds detailed information on the style and the content of one HTML element
- **`HtmlElementInfoCollection`**: A collection of HTML elements that also offers lookup functionality

These are 2 types with 10 public members. For every member and its shipped summary, read
`references/api.md`; if a member name does not appear there, do not guess it.

## Convert selected elements only

The complete code for this topic, 1 sample, is in `references/examples.md`.

The whole topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-convert-to-pdf.htm

## Exclude selected elements

To keep some parts of an HTML page out of the PDF conversion, give a CSS selector that matches them. The selector determines exactly what content is left out of the PDF. The excluded elements are either removed or only hidden, as you decide.

`references/examples.md` holds the 1 sample of this topic, complete.

Documentation page of this topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-exclude-from-pdf.htm

## Reading element positions

A CSS selector also tells the converter for which HTML elements it should report the position in the PDF. Besides that position, more information comes back for each element, for instance its ID, tag name, CSS class and text content. With this data the PDF document generated from HTML can be post-processed in various ways, and you can see how specific HTML elements were rendered in the final PDF. The code sample draws colored borders in the PDF around the retrieved elements, with the color chosen by tag name. Other uses are possible as well, for example attaching a PDF annotation to a specific HTML element.

For the full code of the 2 samples of this topic, open `references/examples.md`.

Read the full topic here: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/retrieve-html-element-positions-in-pdf.htm

- Topic on selecting the HTML elements that are converted to PDF: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-convert-to-pdf.htm
- Topic on selecting the HTML elements that are excluded from the PDF: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-exclude-from-pdf.htm
- Topic on retrieving the positions of HTML elements in the PDF: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/retrieve-html-element-positions-in-pdf.htm

## Rules for every sample

- One converter instance does one conversion. Make a new converter each time,
  because a second call on a used instance throws.
- Set the static field `Licensing.SerialNumber` a single time per process, ahead of any conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
