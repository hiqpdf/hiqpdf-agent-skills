---
name: hiqpdf-next-to-markdown
description: "Turn HTML, Word, Excel, RTF and PDF sources into Markdown text from .NET code using HiQPdf Next: URLs and HTML strings go through HtmlToMarkdown, DOCX, XLSX and RTF files through WordToMarkdownConverter, ExcelToMarkdownConverter and RtfToMarkdownConverter, any PDF through PdfToMarkdownConverter and tagged PDF such as PDF/UA through TaggedPdfToMarkdownConverter; the output keeps headings, lists, tables, links and code, images can be left out, embedded or saved as files, page ranges and password protected documents are handled, and the resulting Markdown can be stored, indexed or handed to AI tools and language models."
---

# Markdown conversion with HiQPdf Next

Use HiQPdf Next when a web page, a HTML string, a Word, Excel or RTF document or a PDF document has to become Markdown text. The output expresses in Markdown syntax the headings, paragraphs, lists, tables, links, images and code found in the source, so storing the content, indexing it or handing it to AI tools is simple. A separate converter class exists for every kind of source, and all of them are used alike. First create the converter, next set the few options you need, then call a conversion method. That method either gives back a string holding the Markdown or saves it in a UTF-8 encoded file.

All types live in the `HiQPdf.Next` namespace. A single NuGet package, picked by target platform, has to be installed;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Types in this skill

- **`HtmlToMarkdown`**: Produces Markdown out of a HTML string or out of the web page found at a URL. Markdown syntax is used for the headings, paragraphs, lists, tables, links, images, quotes and code that the HTML document contains. You get the Markdown text back as a string or have it saved in a file. This conversion needs the runtime that the HTML to PDF conversion also needs
- **`MarkdownImageMode`**: Enumeration that selects the form in which Markdown output carries the images of a HTML document
- **`WordToMarkdownConverter`**: Produces Markdown text out of Word (.docx) documents and keeps the headings, lists, tables, links, notes and pictures they contain
- **`WordToMarkdownImageMode`**: Selects how Markdown output represents the pictures found in a Word document
- **`ExcelToMarkdownConverter`**: Produces Markdown text out of Excel (.xlsx) workbooks, where tables hold what every worksheet contains
- **`ExcelToMarkdownImageMode`**: Selects how Markdown output represents the pictures found in an Excel workbook
- **`RtfToMarkdownConverter`**: Produces Markdown text out of RTF documents and keeps the headings, lists, tables, links, notes and pictures they contain
- **`RtfToMarkdownImageMode`**: Selects how Markdown output represents the pictures found in an RTF document
- **`PdfToMarkdownConverter`**: Produces Markdown out of PDF documents. Markdown syntax is used for the headings, paragraphs, lists, tables, code and links that the converter detects in the page text. One instance of the converter serves one conversion only
- **`PdfToMarkdownImageMode`**: Selects how Markdown output represents the images found in a PDF document
- **`TaggedPdfToMarkdownConverter`**: Produces Markdown out of tagged PDF documents. Markdown syntax is used for the headings, paragraphs, lists, tables, links, quotes and code that the document contains. When the document has no tags, the output consists of text paragraphs
- **`TaggedPdfToMarkdownImageMode`**: Selects how Markdown output represents the figure images found in a tagged PDF document

In total there are 12 types exposing 171 public members. Open `references/api.md` to see every member together
with its shipped summary, and never guess a member name that this list does not contain.

## Which converter to use

| Input | Converter class | Component, package | Methods that convert |
|---|---|---|---|
| HTML string or web page | `HtmlToMarkdown` | HTML to PDF Converter, `HiQPdf.Next.HtmlToPdf.<Platform>` | `ConvertUrlToMarkdown(url)`, `ConvertHtmlToMarkdown(html, baseUrl)`, `ConvertUrlToFile`, `ConvertHtmlToFile` |
| Word document (DOCX) | `WordToMarkdownConverter` | Word to PDF, `HiQPdf.Next.WordToPdf.<Platform>` | `ConvertToMarkdown(file or bytes)`, `ConvertToMarkdownFile(file or bytes, markdownFile)` |
| Excel workbook (XLSX) | `ExcelToMarkdownConverter` | Excel to PDF, `HiQPdf.Next.ExcelToPdf.<Platform>` | `ConvertToMarkdown(file or bytes)`, `ConvertToMarkdownFile(file or bytes, markdownFile)` |
| RTF document | `RtfToMarkdownConverter` | RTF to PDF, `HiQPdf.Next.RtfToPdf.<Platform>` | `ConvertToMarkdown(bytes)`, `ConvertFileToMarkdown`, `ConvertStreamToMarkdown`, `ConvertStringToMarkdown`, plus a `...File` variant of each |
| PDF with or without tags | `PdfToMarkdownConverter` | PDF Processor, `HiQPdf.Next.PdfProcessor.<Platform>` | `ConvertToMarkdown(bytes, stream or file)`; a start page or a page range can be added |
| Tagged PDF, PDF/UA for example | `TaggedPdfToMarkdownConverter` | Core, `HiQPdf.Next.Core.<Platform>` | `ConvertToMarkdown(bytes, stream or file)`; a start page or a page range can be added |

All six converters come with any of the full platform packages: `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux`, `HiQPdf.Next.MacOS`
or one of the ARM64 variants. For asynchronous code, each conversion method also exists under a name that ends in `Async` and
accepts a `CancellationToken`. An instance of `HtmlToMarkdown` or `PdfToMarkdownConverter` can convert once only, and an
exception is thrown if you convert again with it. To have code that is correct with all six classes, construct a fresh
converter object before each conversion.

- **HTML**: as in the conversion to PDF, the converter first loads the page together with its CSS and JavaScript and only
  then converts it. The runtime is identical and so are the loading options: `BrowserWidth`, `WaitBeforeConvert`,
  `WaitForSelector`, `ConversionTriggerMode`, `HttpHeaders`, `HttpCookies`, `HttpAuthentication`, `NetworkProxy`. To convert
  just one part of the page set `ConvertedElementsSelector`, and to leave elements out set `ExcludedElementsSelector`. Links
  keep their addresses while `IncludeLinks` is `true`, which is the default.
- **Word and RTF**: the output contains the headings, lists, tables, links, notes and pictures found in the document. For a
  Word document protected by a password, give the password in `OpenPassword`.
- **Excel**: every worksheet becomes Markdown tables placed under a heading that carries the worksheet name, and the cell
  values appear the way Excel shows them. The available options are `ConvertOnlyFirstWorksheet`, `DisplayWorksheetTitle`,
  `RecalculateFormulas` and `OpenPassword`.
- **PDF**: tags are not required in the document, because `PdfToMarkdownConverter` detects headings, lists, tables, code and
  links by analyzing the page text and the lines drawn on the pages. Three options default to `true`: `DetectTables`,
  `IncludeLinks` and `RemoveHeadersAndFooters`. The remaining ones are `MaxPageCount`, `UserPassword`, `OwnerPassword` and
  `RunTimeoutSec`, whose default is 60 seconds. The first page has the number 1.
- **Tagged PDF**: the structure written by `TaggedPdfToMarkdownConverter` is exactly the one defined by the document tags.
  Read `DocumentStructureUsed` once the conversion ends to learn whether the tags were used. Without tags the output is
  only text paragraphs. For such a document choose `PdfToMarkdownConverter`, or add the tags beforehand using `PdfTagger`
  (`hiqpdf-next-pdf-tagging`).

## How images are written

The `ImageMode` property exists on all converters, and every converter defines a separate enumeration for it.

| Converter class | Enumeration type | Default value | Remaining values |
|---|---|---|---|
| `HtmlToMarkdown` | `MarkdownImageMode` | `Link`: the URL together with the alternative text | `None`, `KeepSource`, `Embed` |
| `WordToMarkdownConverter` | `WordToMarkdownImageMode` | `None`: just the alternative text | `Embed`, `File` |
| `ExcelToMarkdownConverter` | `ExcelToMarkdownImageMode` | `None`: just the alternative text | `Embed`, `File` |
| `RtfToMarkdownConverter` | `RtfToMarkdownImageMode` | `None`: no pictures in the output | `Embed`, `File` |
| `PdfToMarkdownConverter` | `PdfToMarkdownImageMode` | `None`: images are skipped | `Embed`, `File` |
| `TaggedPdfToMarkdownConverter` | `TaggedPdfToMarkdownImageMode` | `None`: just the alternative text that the figures have | `Embed`, `File` |

With `Embed` the Markdown text itself holds the image data and therefore depends on no other files. With `File` the images
are saved as files inside the folder set in `ImagesFolder`. A file name consists of `ImageFileName`, whose default is
`image`, and a number after it. The Markdown links point either to the folder name or to the path set in `ImagesLinkPath`.

A single serial number is valid for every converter listed here; assign it one time to `Licensing.SerialNumber` (`hiqpdf-licensing`).

## From HTML to Markdown

HTML pages and HTML strings can be turned into Markdown text by HiQPdf Next for .NET. In the result, Markdown syntax expresses the headings, paragraphs, lists, tables, code blocks, links and images that the HTML document has. Content in this form is simple to store, to index and to give to AI tools.

### Using the HtmlToMarkdown class for the conversion

```csharp
// Create a HTML to Markdown converter object with default settings
HtmlToMarkdown htmlToMarkdownConverter = new HtmlToMarkdown();

// Convert the web page to a Markdown string
string markdown = htmlToMarkdownConverter.ConvertUrlToMarkdown("https://www.example.com");
```

```csharp
// Create a HTML to Markdown converter object with default settings
HtmlToMarkdown htmlToMarkdownConverter = new HtmlToMarkdown();

// Convert the HTML string to a Markdown string
// The base URL is used to resolve the relative URLs found in the HTML string
string markdown = htmlToMarkdownConverter.ConvertHtmlToMarkdown("<h1>Title</h1><p>The first paragraph</p>", "https://www.example.com/");
```

```csharp
HtmlToMarkdown htmlToMarkdownConverter = new HtmlToMarkdown();

// Convert the web page and write the Markdown text to a file
htmlToMarkdownConverter.ConvertUrlToFile("https://www.example.com", "page.md");
```

### Options of the Markdown output

```csharp
// Write the text of the links without their addresses
htmlToMarkdownConverter.IncludeLinks = false;

// Embed the images in the Markdown text
htmlToMarkdownConverter.ImageMode = MarkdownImageMode.Embed;
```

For the 8 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-html-to-markdown.htm

## From Word DOCX to Markdown

With the Word to Markdown Converter, a Word DOCX document becomes Markdown text that keeps its headings, lists, tables, links, notes, formulas and pictures.

### Converting a Word document

```csharp
// Create a Word to Markdown converter instance
WordToMarkdownConverter wordToMarkdownConverter = new WordToMarkdownConverter();

// Convert the Word file to a Markdown string
string markdown = wordToMarkdownConverter.ConvertToMarkdown("document.docx");
```

```csharp
WordToMarkdownConverter wordToMarkdownConverter = new WordToMarkdownConverter();

// Convert the Word document and write the Markdown text to a file encoded as UTF-8
wordToMarkdownConverter.ConvertToMarkdownFile(wordBytes, "document.md");
```

### Document pictures in Word

```csharp
wordToMarkdownConverter.ImageMode = WordToMarkdownImageMode.Embed;
```

```csharp
wordToMarkdownConverter.ImageMode = WordToMarkdownImageMode.File;

// The folder where the image files are saved
wordToMarkdownConverter.ImagesFolder = "output/document_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
wordToMarkdownConverter.ImagesLinkPath = "document_images";
wordToMarkdownConverter.ImageFileName = "picture";
```

For the 7 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-word-docx-to-markdown.htm

## From Excel XLSX to Markdown

With the Excel to Markdown Converter, an Excel XLSX workbook becomes Markdown text. Every worksheet has its cells placed in Markdown tables, and each value looks the way Excel displays it.

### Converting an Excel workbook

```csharp
// Create an Excel to Markdown converter instance
ExcelToMarkdownConverter excelToMarkdownConverter = new ExcelToMarkdownConverter();

// Convert the Excel file to a Markdown string
string markdown = excelToMarkdownConverter.ConvertToMarkdown("workbook.xlsx");
```

```csharp
ExcelToMarkdownConverter excelToMarkdownConverter = new ExcelToMarkdownConverter();

// Convert the Excel workbook and write the Markdown text to a file encoded as UTF-8
excelToMarkdownConverter.ConvertToMarkdownFile(excelBytes, "workbook.md");
```

### Worksheet pictures

```csharp
excelToMarkdownConverter.ImageMode = ExcelToMarkdownImageMode.Embed;
```

```csharp
excelToMarkdownConverter.ImageMode = ExcelToMarkdownImageMode.File;

// The folder where the image files are saved
excelToMarkdownConverter.ImagesFolder = "output/workbook_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
excelToMarkdownConverter.ImagesLinkPath = "workbook_images";
excelToMarkdownConverter.ImageFileName = "picture";
```

For the 9 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-excel-xlsx-to-markdown.htm

## From RTF to Markdown

With the RTF to Markdown Converter, an RTF document becomes Markdown text that keeps its headings, lists, tables, links, notes and pictures.

### Converting an RTF document

```csharp
// Create an RTF to Markdown converter instance
RtfToMarkdownConverter rtfToMarkdownConverter = new RtfToMarkdownConverter();

// Convert the RTF file to a Markdown string
string markdown = rtfToMarkdownConverter.ConvertFileToMarkdown("document.rtf");
```

```csharp
RtfToMarkdownConverter rtfToMarkdownConverter = new RtfToMarkdownConverter();

// Convert the RTF document and write the Markdown text to a file encoded as UTF-8
rtfToMarkdownConverter.ConvertToMarkdownFile(rtfBytes, "document.md");
```

```csharp
// Convert the RTF document read from a stream
string markdownFromStream = rtfToMarkdownConverter.ConvertStreamToMarkdown(rtfStream);

// Convert the RTF content given as a string
string markdownFromString = rtfToMarkdownConverter.ConvertStringToMarkdown(rtfContent);
```

### Document pictures in RTF

```csharp
rtfToMarkdownConverter.ImageMode = RtfToMarkdownImageMode.Embed;
```

For the 7 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-rtf-to-markdown.htm

## From PDF to Markdown

Use the PDF to Markdown Converter component to get what a PDF document contains as Markdown text. No tags are needed in the PDF document: the component detects headings, lists, tables, code and links by looking at the page text and at the lines that are drawn on the pages.

### Creating the PDF to Markdown converter

```csharp
// Create a new PDF to Markdown converter instance
PdfToMarkdownConverter pdfToMarkdownConverter = new PdfToMarkdownConverter();
```

### Options for the Markdown text

```csharp
// Write the tables as plain text
pdfToMarkdownConverter.DetectTables = false;

// Write the text of the links without their addresses
pdfToMarkdownConverter.IncludeLinks = false;

// Keep the page headers and footers in the Markdown text
pdfToMarkdownConverter.RemoveHeadersAndFooters = false;
```

### Image handling

```csharp
pdfToMarkdownConverter.ImageMode = PdfToMarkdownImageMode.Embed;
```

```csharp
pdfToMarkdownConverter.ImageMode = PdfToMarkdownImageMode.File;

// The folder where the PNG files are saved
pdfToMarkdownConverter.ImagesFolder = "output/report_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
pdfToMarkdownConverter.ImagesLinkPath = "report_images";
pdfToMarkdownConverter.ImageFileName = "figure";
```

For the 10 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-pdf-to-markdown.htm

## From tagged PDF to Markdown

Use the Tagged PDF to Markdown Converter to get what a tagged PDF document contains as Markdown text. In a tagged PDF document, a PDF/UA document for instance, the headings, paragraphs, lists, tables and links are marked. From these marks the converter builds a Markdown structure identical to the one that the document author defined.

### Converting a tagged PDF

```csharp
// Create a tagged PDF to Markdown converter instance
TaggedPdfToMarkdownConverter taggedPdfToMarkdownConverter = new TaggedPdfToMarkdownConverter();

// Convert the PDF file to a Markdown string
string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf");
```

```csharp
TaggedPdfToMarkdownConverter taggedPdfToMarkdownConverter = new TaggedPdfToMarkdownConverter();

string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown(pdfBytes);

// Write the Markdown text to a file encoded as UTF-8
File.WriteAllText("document.md", markdown);
```

### Selecting the pages

```csharp
// Convert the pages from 2 to 5
string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 2, 5);

// Convert from the page 3 to the end of the document
string markdownFromPage = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 3);
```

```csharp
taggedPdfToMarkdownConverter.MaxPageCount = 10;
```

For the 10 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-tagged-pdf-to-markdown.htm

## Rules valid for all the samples above

- Each conversion needs a converter of its own, because an `HtmlToMarkdown` or `PdfToMarkdownConverter` instance throws
  when it is called a second time.
- Set the static field `Licensing.SerialNumber` a single time in each process, and do it before the first conversion runs.
- For asynchronous code, use the variant of a conversion method whose name ends in `Async`; all of them accept a
  `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
