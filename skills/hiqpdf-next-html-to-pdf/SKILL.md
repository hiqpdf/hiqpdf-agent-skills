---
name: hiqpdf-next-html-to-pdf
description: "Turn URLs and HTML strings into PDF from .NET code with the HiQPdf Next HtmlToPdf class: conversion methods with their async variants, converter options, the conversion delay and manual triggering, SVG, conversion of the current ASP.NET page, conversion information and PdfException errors. By default a new converter lays the HTML out as a 1024 pixel browser window would and prints it on an A4 page; for the page layout see hiqpdf-next-page-setup. Use this skill first for every HTML to PDF task in C#."
---

# HiQPdf Next: converting HTML to PDF

Web pages and HTML strings become PDF documents with the HTML to PDF Converter. A Chromium engine included in the NuGet package does the HTML rendering. For that reason HTML5, CSS3, JavaScript, web fonts and SVG look the same as in the Chrome browser, and the server needs no installed browser. Through the `HtmlToImage` class, this component also converts HTML to images.

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`HtmlToPdf`**: The main class of the HTML to PDF Converter. Its methods create a PDF document either from the web page found at a URL or from an HTML string, and the result is saved to a file or to a memory buffer. The layout of a new converter is the one that FitBrowserWindowToPage sets: portrait A4 pages, HTML laid out as a 1024 pixel browser window does it and then scaled to the width of the page. Call one of the other layout methods to change that. Besides the core library, the matching core runtime must be installed for the HTML to PDF conversion features to work. The recommended minimum is the HTML to PDF Converter NuGet package (or a meta-package that depends on it), because it brings the right dependencies for every HTML conversion feature of the core library.
- **`Document`**: Groups the options that control how the PDF document is rendered. In the HtmlToPdf class there is a reference to an object of th...
- **`PdfPadding`**: The padding that a PDF element has.
- **`ConversionTriggerMode`**: Lists the ways in which the conversion can be triggered once the converter has loaded the page
- **`HtmlToPdfConversionInfo`**: Describes what an HTML to PDF conversion produced. The HTML to PDF converter exposes the object through its ConversionInfo property and fills it when the conversion has finished. Details on the generated pages, the inserted pages and the total output are found in it
- **`PdfDocumentCreateSettings`**: The configuration settings applied when a PDF document is created
- **`PdfException`**

Types: 7. Public members: 126. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

Every error of the library is reported through a `PdfException`. Its message names what failed and also states what was
wrong whenever the input or the environment caused the failure. Once a conversion is done, read `ConversionInfo` for the
pages generated from the HTML, the pages inserted before and after them, the total page count and the zoom that was drawn.

## Overview of the HTML to PDF Converter

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-converter-overview.htm

## Options of the HTML to PDF Converter

Many options of HiQPdf HTML to PDF Converter control the internal HTML viewer and the properties of the PDF document. Below, the options that matter most are listed in several categories.

`references/examples.md` has the full code for this topic (samples: 2).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-options.htm

## Converting the current HTML page to PDF

The current HTML page can be saved as PDF with HiQPdf HTML to PDF Converter. Every value entered in the HTML form is captured in the PDF page as well.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/preserve-html-form-values.htm

## Choosing the conversion triggering mode

An HTML to PDF conversion has two main stages. The internal HTML viewer loads the HTML document during the first stage. The second stage begins once loading has finished, and it renders the HTML content to a PDF document or to an image. Not every HTML document has a clearly defined moment at which its loading is finished. A page may, for example, run scripts that keep updating the HTML document. With a triggering mode the converter can decide at which point to treat the HTML page as loaded and to begin the actual rendering to PDF. Set the mode with the `HtmlToPdf.TriggerMode` property. Two triggering modes exist:

```csharp
// Create the PDF converter
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();
// Set the triggering mode
htmlToPdfConverter.TriggerMode = ConversionTriggerMode.Auto;
```

```csharp
// Create the PDF converter
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();
// Set the triggering mode
htmlToPdfConverter.TriggerMode = ConversionTriggerMode.Auto;
```

```csharp
// Create the PDF converter
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();
// Set the triggering mode
htmlToPdfConverter.TriggerMode = ConversionTriggerMode.Manual;
```

`references/examples.md` has the full code for this topic (samples: 6).

A dynamic page can also be waited for with `WaitForSelector`. The conversion then begins as soon as an element that
matches the CSS selector exists in the HTML document. If such an element never appears, the conversion stops with a
navigation timeout error. `HtmlToImage` and `HtmlToMarkdown` have this property too.

```csharp
htmlToPdfConverter.WaitForSelector = "#content-loaded";
```

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/triggering-mode.htm

## Converting HTML that contains SVG to PDF

SVG vector graphics are fully supported by HiQPdf HTML to PDF Converter. Put the SVG code directly in the HTML page, or keep it in an external file that the page references.

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-converter-overview.htm

## Reading the HTML to PDF conversion information

When a conversion has finished, read the `HtmlToPdf.ConversionInfo` property of `HtmlToPdf`. It returns a `HtmlToPdfConversionInfo` object. The object tells how many pages the HTML content produced, how many pages of the table of contents and of external PDF documents were inserted before and after that content, how many pages the generated document has in total, and at what zoom the HTML content was drawn.

### Information about the conversion

```csharp
byte[] outPdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(url);

HtmlToPdfConversionInfo conversionInfo = htmlToPdfConverter.ConversionInfo;
Console.WriteLine("Pages from HTML: {0}", conversionInfo.PagesFromHtml);
Console.WriteLine("Pages inserted before: {0}, after: {1}", conversionInfo.TotalPagesInsertedBefore, conversionInfo.ExternalPagesInsertedAfter);
Console.WriteLine("Total pages: {0}, zoom: {1}%", conversionInfo.TotalPages, conversionInfo.PrintZoom);
```

`references/examples.md` has the full code for this topic (samples: 2).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/retrieve-html-to-pdf-conversion-information.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
