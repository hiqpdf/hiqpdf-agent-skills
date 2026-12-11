---
name: hiqpdf-next-html-to-image
description: "Capture a URL or an HTML string as a PNG, JPEG or WebP image from .NET with the HiQPdf Next HtmlToImage class: size of the viewport, capture of the entire page, type and quality of the image, DPI resolution, proxy server and selectors for elements."
---

# HiQPdf Next: converting HTML to an image

Converting HTML pages and HTML strings to raster images in PNG, JPG or WebP format is also possible with HiQPdf Next for .NET, and it is easy to do in only a few lines of code. This section presents the basic settings of the converter.

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`HtmlToImage`**: Its methods create a raster image either from the web page found at a URL or from an HTML string, and the result is saved to a file or to a memory buffer. Besides the core library, the matching core runtime must be installed for the HTML to PDF conversion features to work. The recommended minimum is the HTML to PDF Converter NuGet package (or a meta-package that depends on it), because it brings the right dependencies for every HTML conversion feature of the core library.
- **`ImageType`**: The image formats that can be chosen
- **`ConvertEntirePageMode`**: The available modes for converting the entire HTML page to an image

Types: 3. Public members: 55. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

The image resolution in DPI is given by `Resolution`, and the default is 96. The size of the image is the size of the
content in pixels times `Resolution / 96`, while the page layout stays as it was. A value of 192 therefore produces a
sharper image of the same page.

Some pages fill in their content from JavaScript after loading. For them, set `WaitForSelector`: the conversion begins
once an element that matches the given CSS selector exists in the HTML document. As an alternative, `WaitBeforeConvert`
waits for a number of seconds.

## Overview of the HTML to Image Converter

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-image-converter-overview.htm

## Selecting the HTML elements to convert to an image

To convert only some parts of an HTML page to an image, give a CSS selector. The selector determines exactly what content the image includes, and the elements that are not selected can be either removed or just hidden.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-convert-to-image.htm

## Selecting the HTML elements to leave out of the image

To keep some parts of an HTML page out of the conversion to an image, give a CSS selector. The selector determines exactly what content the image omits, and the excluded elements can be either removed or just hidden.

`references/examples.md` has the full code for this topic (samples: 1).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-exclude-from-image.htm

- Overview of the HTML to Image Converter: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-image-converter-overview.htm
- Selecting the HTML elements to convert to an image: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-convert-to-image.htm
- Selecting the HTML elements to leave out of the image: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-exclude-from-image.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
