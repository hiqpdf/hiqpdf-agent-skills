---
name: hiqpdf-next-pdf-processor
description: "Read content out of existing PDF documents using the PDF Processor of HiQPdf Next: text from PDF in a selectable layout, searching for text and getting its position on the page, rendering PDF pages as PNG images, extracting the embedded images, plus passwords, page limits and run timeouts."
---

# Extract text, search and render page images with HiQPdf Next

To get the text out of PDF documents, use the PDF to Text Converter component. For Windows x64 targets it ships inside the HiQPdf.Next.PdfProcessor.Windows NuGet package, and for Linux x64 targets inside the HiQPdf.Next.PdfProcessor.Linux package. The HiQPdf.Next.Windows metapackage has a reference to the Windows x64 package, and the HiQPdf.Next.Linux metapackage has one to the package for Linux x64.

All types live in the `HiQPdf.Next` namespace. A single NuGet package, picked by target platform, has to be installed;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

Converting PDF documents to Markdown that keeps headings, lists, tables, links and images is another job of the PDF
Processor. The `hiqpdf-next-to-markdown` skill describes `PdfToMarkdownConverter`, the class that does it.

## Types in this skill

- **`PdfToTextConverter`**: The class that performs the conversion from PDF to text
- **`PdfToTextLayout`**: Selects which layout the extracted text gets
- **`PdfToTextConversionInfo`**: Describes how a PDF to Text conversion ended. The converter fills this object once the conversion is complete, and you read it from the ConversionInfo property of the PDF to Text converter.
- **`FindTextLocation`**: Tells where a text is located on a PDF page
- **`PdfToImageConverter`**: The class that performs the conversion from PDF to image; with it PDF pages become PNG images
- **`PdfPageImage`**: One PDF page rendered as an image
- **`PdfPageImageColorSpace`**: Selects which color space the image of a PDF page uses
- **`PdfToImageConversionInfo`**: Describes how a PDF to Image conversion ended. The converter fills this object once the conversion is complete, and you read it from the ConversionInfo property of the PDF to Image converter.
- **`PdfImagesExtractor`**: The class behind the PDF Images Extractor; with it you take the images out of a PDF document
- **`ExtractedImage`**: One image that was taken out of a PDF page
- **`PdfImagesExtractionInfo`**: Describes how an extraction of images from a PDF ended. The extractor fills this object once the conversion is complete, and you read it from the ExtractionInfo property of the PDF Images Extractor.
- **`PdfProcessorImageType`**: Lists the image formats that PDF processor operations can work with
- **`PdfProcessorGlobalSettings`**: Global settings; they configure how the library behaves inside the application
- **`PdfProcessorInstallation`**: Reports details about how the PDF processor is installed globally

In total there are 14 types exposing 161 public members. Open `references/api.md` to see every member together
with its shipped summary, and never guess a member name that this list does not contain.

## PDF to text conversion

### Creating the PDF to Text converter

```csharp
// Create a new PDF to Text converter instance
PdfToTextConverter pdfToTextConverter = new PdfToTextConverter();
```

### PDFs protected by a password

```csharp
pdfToTextConverter.UserPassword = userPasswordString;
pdfToTextConverter.OwnerPassword = ownerPasswordString;
```

```csharp
string extractedText = pdfToTextConverter.ConvertToText(inputPdfStream);
string extractedText = pdfToTextConverter.ConvertToText(inputPdfFile);
```

```csharp
string extractedText = pdfToTextConverter.ConvertToText(inputPdfStream, startPageNumber);
string extractedText = pdfToTextConverter.ConvertToText(inputPdfFile, startPageNumber);
```

For the 20 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-pdf-to-text.htm

## Text search in PDF

Searching for text in PDF documents is also done with the PDF to Text Converter component, which returns where the found text is located in the PDF documents and the rectangle that bounds it. When the target is Windows x64, the component comes from the HiQPdf.Next.PdfProcessor.Windows https://www.nuget.org/packages/HiQPdf.Next.PdfProcessor.Windows NuGet package. When the target is Linux x64, it comes from the HiQPdf.Next.PdfProcessor.Linux https://www.nuget.org/packages/HiQPdf.Next.PdfProcessor.Linux package. The HiQPdf.Next.Windows https://www.nuget.org/packages/HiQPdf.Next.Windows metapackage holds a reference to the first of them and the HiQPdf.Next.Linux https://www.nuget.org/packages/HiQPdf.Next.Linux metapackage to the second.

### Creating the converter used for the search

```csharp
// Create a new PDF to Text converter instance
PdfToTextConverter pdfToTextConverter = new PdfToTextConverter();
```

### Opening password protected PDFs

```csharp
pdfToTextConverter.UserPassword = userPasswordString;
pdfToTextConverter.OwnerPassword = ownerPasswordString;
```

### Finding the text

```csharp
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfStream, textToFindString, caseSensitive, wholeWord);
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfFile, textToFindString, caseSensitive, wholeWord);
```

```csharp
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfStream, textToFindString, startPageNumber, caseSensitive, wholeWord);
FindTextLocation[] findTextLocations = pdfToTextConverter.FindText(inputPdfFile, textToFindString, startPageNumber, caseSensitive, wholeWord);
```

For the 18 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/search-for-text-in-pdf.htm

## PDF pages as images

To turn PDF pages into PNG images, use the PDF to Image Converter component. The HiQPdf.Next.PdfProcessor.Windows https://www.nuget.org/packages/HiQPdf.Next.PdfProcessor.Windows NuGet package contains it for Windows x64 targets, and the HiQPdf.Next.PdfProcessor.Linux https://www.nuget.org/packages/HiQPdf.Next.PdfProcessor.Linux package contains it for Linux x64 targets. A reference to the Windows x64 package exists in the HiQPdf.Next.Windows https://www.nuget.org/packages/HiQPdf.Next.Windows metapackage, and a reference to the Linux x64 package in the HiQPdf.Next.Linux https://www.nuget.org/packages/HiQPdf.Next.Linux metapackage.

### Creating the PDF to Image converter

```csharp
// Create a new PDF to Image converter instance
PdfToImageConverter pdfToImageConverter = new PdfToImageConverter();
```

### Password protected input

```csharp
pdfToImageConverter.UserPassword = userPasswordString;
pdfToImageConverter.OwnerPassword = ownerPasswordString;
```

```csharp
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfStream);
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfFile);
```

```csharp
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfStream, startPageNumber);
PdfPageImage[] pdfPageImages = pdfToImageConverter.ConvertToImages(inputPdfFile, startPageNumber);
```

For the 27 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-pdf-pages-to-images.htm

## Image extraction from PDF

Among the components of the library, the PDF Images Extractor is the one that returns in PNG format the images found in PDF documents. Install the HiQPdf.Next.PdfProcessor.Windows https://www.nuget.org/packages/HiQPdf.Next.PdfProcessor.Windows NuGet package to have it on Windows x64, or the HiQPdf.Next.PdfProcessor.Linux https://www.nuget.org/packages/HiQPdf.Next.PdfProcessor.Linux package to have it on Linux x64. Both are also referenced from metapackages: the HiQPdf.Next.Windows https://www.nuget.org/packages/HiQPdf.Next.Windows metapackage points to the Windows x64 one and the HiQPdf.Next.Linux https://www.nuget.org/packages/HiQPdf.Next.Linux metapackage to the Linux x64 one.

### Creating the PDF Images Extractor

```csharp
 // Create the PDF Images Extractor instance with default options
PdfImagesExtractor pdfImagesExtractor = new PdfImagesExtractor();
```

### Passwords of protected PDFs

```csharp
pdfImagesExtractor.UserPassword = userPasswordString;
pdfImagesExtractor.OwnerPassword = ownerPasswordString;
```

```csharp
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfStream);
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfFile);
```

```csharp
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfStream, startPageNumber);
ExtractedImage[][] extractedImages = pdfImagesExtractor.ExtractImages(inputPdfFile, startPageNumber);
```

For the 24 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/extract-images-from-pdf.htm

## Rules valid for all the samples above

- A converter instance works for one conversion only. Construct another converter whenever you convert again,
  because the instance throws if it is called a second time.
- Set the static field `Licensing.SerialNumber` a single time in each process, and do it before the first conversion runs.
- For asynchronous code, use the variant of a conversion method whose name ends in `Async`; all of them accept a
  `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
