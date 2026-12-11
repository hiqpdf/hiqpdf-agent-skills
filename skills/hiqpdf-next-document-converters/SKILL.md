---
name: hiqpdf-next-document-converters
description: "Convert Word DOCX, Excel XLSX, RTF and Markdown files into PDF from .NET code using HiQPdf Next: the WordToPdfConverter, ExcelToPdfConverter, RtfToPdfConverter and MarkdownToPdfConverter classes with the document options of each, fonts taken from the document itself or supplied as font files, headers and footers defined in the document, Excel print layout with its print area and page breaks, Word and Excel documents opened with a password, headings turned into bookmarks, PDF/A and PDF/UA output, electronic invoices and attachments, plus Word, Excel, RTF and Markdown content placed in a PdfDocument through AddWord, AddExcel, AddRtf and AddMarkdown."
---

# HiQPdf Next: PDF from Word, Excel, RTF and Markdown

To turn a DOCX Word document into a PDF, use the Word to PDF Converter component.

The namespace is `HiQPdf.Next`. Every target platform has its own NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`; install a single one of them.

## Types in this skill

- **`WordToPdfConverter`**: Converts Word (.docx) documents into PDF. The output can be customized through options, among them metadata, security and viewer preferences
- **`WordToPdfDocumentOptions`**: Holds the options that decide how the PDF document gets rendered. An object of this type is referenced by the WordToPdfConverter class
- **`ExcelToPdfConverter`**: Converts Excel (.xlsx) documents into PDF. The output can be customized through options, among them metadata, security and viewer preferences
- **`ExcelToPdfDocumentOptions`**: Holds the options that decide how the PDF document gets rendered. An object of this type is referenced by the ExcelToPdfConverter class
- **`RtfToPdfConverter`**: Converts RTF documents into PDF. The output can be customized through options, among them metadata, security and viewer preferences
- **`RtfToPdfDocumentOptions`**: Holds the options that decide how the PDF document gets rendered. An object of this type is referenced by the RtfToPdfConverter class
- **`MarkdownToPdfConverter`**: Converts Markdown documents into PDF. The output can be customized through options, among them metadata, security and viewer preferences
- **`MarkdownToPdfDocumentOptions`**: Holds the options that decide how the PDF document gets rendered. An object of this type is referenced by the MarkdownToPdfConverter class
- **`WordToPdfConversionInfo`**: Reports the outcome of a Word to PDF conversion, namely which pages were produced and which pages were inserted ahead of those and behind those
- **`PdfWordElement`**: Places a Word document on the pages of a PDF document under construction. Rendering begins at a given position on the current page and continues over however many new pages are required. The layout stays within the PDF document margins, and the structure, headings, links and images of the source are preserved
- **`WordPdfDocumentExtensions`**: Draws Word documents on the pages that belong to a PdfDocument
- **`ExcelToPdfConversionInfo`**: Reports the outcome of an Excel to PDF conversion, namely which pages were produced and which pages were inserted ahead of those and behind those
- **`PdfExcelElement`**: Places an Excel workbook on the pages of a PDF document under construction. Rendering begins at a given position on the current page and continues over however many new pages are required. The layout stays within the PDF document margins, and the worksheet formatting, images and shapes are preserved
- **`ExcelPdfDocumentExtensions`**: Draws Excel workbooks on the pages that belong to a PdfDocument
- **`RtfToPdfConversionInfo`**: Reports the outcome of an RTF to PDF conversion, namely which pages were produced and which pages were inserted ahead of those and behind those
- **`PdfRtfElement`**: Places an RTF document on the pages of a PDF document under construction. Rendering begins at a given position on the current page and continues over however many new pages are required. The layout stays within the PDF document margins, and the formatting, headings, links and images of the source are preserved
- **`RtfPdfDocumentExtensions`**: Draws RTF documents on the pages that belong to a PdfDocument
- **`MarkdownToPdfConversionInfo`**: Reports the outcome of a Markdown to PDF conversion, namely which pages were produced and which pages were inserted ahead of those and behind those
- **`PdfMarkdownElement`**: Places a Markdown document on the pages of a PDF document under construction. Rendering begins at a given position on the current page and continues over however many new pages are required. The layout stays within the PDF document margins, and the structure, headings, links, code blocks and images of the source are preserved
- **`MarkdownPdfDocumentExtensions`**: Draws Markdown documents on the pages that belong to a PdfDocument
- **`PdfContentRenderInfo`**: Tells where in the document some content spanning one page or several ended up, that is which pages it takes and what area is covered on every such page

This skill covers 21 types with 304 public members. For every member and its shipped
summary, read `references/api.md`. When a member name is missing from that file, never guess it.

| Goal | API to use |
|---|---|
| Turn an entire document into a PDF | `WordToPdfConverter`, `ExcelToPdfConverter`, `RtfToPdfConverter`, `MarkdownToPdfConverter` |
| Place a document, starting at some position and continuing across pages, inside a `PdfDocument` that code builds | `pdfDocument.AddWord(new PdfWordElement(...))`, `AddExcel(PdfExcelElement)`, `AddRtf(PdfRtfElement)`, `AddMarkdown(PdfMarkdownElement)` |
| Choose the document fonts | Every converter has `FontFiles` and `FallbackFontFiles`; to use fonts that the DOCX embeds, set `WordToPdfConverter.UseEmbeddedFonts` |
| Keep the header and footer that a Word, Excel or RTF document defines | `WordToPdfDocumentOptions.UseHeaderFooterFromWord`, `ExcelToPdfDocumentOptions.UseHeaderFooterFromExcel`, `RtfToPdfDocumentOptions.UseHeaderFooterFromRtf` |
| Lay out Excel worksheets the way Excel prints them, honoring print area, manual page breaks and repeated rows | `ExcelToPdfDocumentOptions.UsePrintLayoutFromExcel` and `UsePrintSettingsFromExcel`; the default value for both is `true` |
| Calculate once more the formula results stored in an Excel workbook | `ExcelToPdfDocumentOptions.RecalculateFormulas`; its default value is `false` |
| Open a Word or Excel document that requires a password | `OpenPassword`, found on `WordToPdfConverter`, `ExcelToPdfConverter`, `PdfWordElement` and `PdfExcelElement` |
| Turn document headings into bookmarks | `GenerateDocumentOutline`, a member of the document options for Word, RTF and Markdown |
| Handle pictures and tables that are wide | The document options property `FitWideContentToPage` |
| Produce PDF/A or PDF/UA, attach files, add bookmarks, set an open action, embed an electronic invoice | `PdfStandard`, `AddFileAttachment`, `Bookmarks`, `OpenAction`, `AddElectronicInvoice`, all found in the document options (`converter.PdfDocumentOptions`) |
| Read the page counts once a conversion is done | Every converter exposes `ConversionInfo` |
| Get Markdown text rather than a PDF | `WordToMarkdownConverter`, `ExcelToMarkdownConverter`, `RtfToMarkdownConverter` (`hiqpdf-next-to-markdown`) |

The `PdfDocument` extension method ships with its converter package too (`HiQPdf.Next.WordToPdf.<Platform>` and its
siblings). A full platform package (`HiQPdf.Next.Windows`, ...) contains every one of these methods.

## Word DOCX to PDF Conversion

### Instantiate the Word to PDF Converter

```csharp
// Create a new Word to PDF converter instance
WordToPdfConverter wordToPdfConverter = new WordToPdfConverter();
```

### Page Settings for the PDF

```csharp
wordToPdfConverter.PdfDocumentOptions.UsePageSettingsFromWord = false;
wordToPdfConverter.PdfDocumentOptions.PageSize = PdfPageSize.A4;
wordToPdfConverter.PdfDocumentOptions.PageOrientation = PdfPageOrientation.Landscape;
wordToPdfConverter.PdfDocumentOptions.Margins.Left = 20;
wordToPdfConverter.PdfDocumentOptions.Margins.Right = 20;
wordToPdfConverter.PdfDocumentOptions.Margins.Top = 30;
wordToPdfConverter.PdfDocumentOptions.Margins.Bottom = 30;
```

This topic has 19 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-word-docx-to-pdf.htm

## Excel XLSX to PDF Conversion

To turn an XLSX Excel document into a PDF, use the Excel to PDF Converter component.

### Instantiate the Excel to PDF Converter

```csharp
// Create a new Excel to PDF converter instance
ExcelToPdfConverter excelToPdfConverter = new ExcelToPdfConverter();
```

### Page Settings for the PDF

```csharp
excelToPdfConverter.PdfDocumentOptions.UsePageSettingsFromExcel = true;
excelToPdfConverter.PdfDocumentOptions.UseFirstWorksheetPageSettings = true;
```

```csharp
excelToPdfConverter.PdfDocumentOptions.UsePageSettingsFromExcel = false;
excelToPdfConverter.PdfDocumentOptions.PageSize = PdfPageSize.A4;
excelToPdfConverter.PdfDocumentOptions.PageOrientation = PdfPageOrientation.Landscape;
excelToPdfConverter.PdfDocumentOptions.Margins.Left = 20;
excelToPdfConverter.PdfDocumentOptions.Margins.Right = 20;
excelToPdfConverter.PdfDocumentOptions.Margins.Top = 30;
excelToPdfConverter.PdfDocumentOptions.Margins.Bottom = 30;
```

### Choose Between the First Worksheet Alone and Every Worksheet

```csharp
excelToPdfConverter.PdfDocumentOptions.ConvertOnlyFirstWorksheet = false;
excelToPdfConverter.PdfDocumentOptions.PageBreakBetweenWorksheets = true;
```

### Excel Print Layout, Print Settings, Header and Footer

Unless you change the options, a worksheet comes out in the PDF the way Excel would print it. Columns and rows get the
sizes they have in the printed worksheet, either at the print scale of the worksheet or fitted to the page count it
requests. Columns too wide for one page go on to the following pages. Nothing outside the print area is converted. Every
manual page break begins a new PDF page. Rows marked to repeat at the top appear on every page. The worksheet header and
footer are drawn together with their page numbers. A separate option, `true` unless you change it, governs each of these
behaviors:

```csharp
// Each worksheet takes the width of the page, with the columns in their proportions
excelToPdfConverter.PdfDocumentOptions.UsePrintLayoutFromExcel = false;

// Convert the whole content of the worksheets, without the print area, the page breaks and the repeated rows
excelToPdfConverter.PdfDocumentOptions.UsePrintSettingsFromExcel = false;

// Do not render the header and footer of the worksheet
excelToPdfConverter.PdfDocumentOptions.UseHeaderFooterFromExcel = false;
```

The converter ignores the worksheet header and footer in two cases: if the converter options define a header or a
footer, or if headers or footers differ from one worksheet of the workbook to another. `PdfExcelElement` has other
defaults. There `UsePrintSettingsFromExcel` starts as `true` and `UsePrintLayoutFromExcel` starts as `false`, so each
worksheet is as wide as the content area.

### Formula Recalculation and Workbooks with a Password

```csharp
// Calculate the formulas again instead of showing the results stored in the workbook
excelToPdfConverter.PdfDocumentOptions.RecalculateFormulas = true;

// The password of a workbook protected with a password to open
excelToPdfConverter.OpenPassword = "password";
```

In most cases you can leave `RecalculateFormulas` alone. Turn it on if the workbook was saved with stale values, or if
the functions returning the current date and time should report the moment of the conversion. For a Word document
protected with a password, `WordToPdfConverter.OpenPassword` does the same job.

This topic has 26 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-excel-xlsx-to-pdf.htm

## RTF to PDF Conversion

To turn an RTF document into a PDF, use the RTF to PDF Converter component.

### Instantiate the RTF to PDF Converter

```csharp
// Create a new RTF to PDF converter instance
RtfToPdfConverter rtfToPdfConverter = new RtfToPdfConverter();
```

### Page Settings for the PDF

```csharp
rtfToPdfConverter.PdfDocumentOptions.UsePageSettingsFromRtf = false;
rtfToPdfConverter.PdfDocumentOptions.PageSize = PdfPageSize.A4;
rtfToPdfConverter.PdfDocumentOptions.PageOrientation = PdfPageOrientation.Landscape;
rtfToPdfConverter.PdfDocumentOptions.Margins.Left = 20;
rtfToPdfConverter.PdfDocumentOptions.Margins.Right = 20;
rtfToPdfConverter.PdfDocumentOptions.Margins.Top = 30;
rtfToPdfConverter.PdfDocumentOptions.Margins.Bottom = 30;
```

This topic has 26 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-rtf-to-pdf.htm

## Markdown to PDF Conversion

To turn a Markdown document into a PDF, use the Markdown to PDF Converter component.

### Instantiate the Markdown to PDF Converter

```csharp
// Create a new Markdown to PDF converter instance
MarkdownToPdfConverter markdownToPdfConverter = new MarkdownToPdfConverter();
```

### Page Settings for the PDF

```csharp
markdownToPdfConverter.PdfDocumentOptions.PageSize = PdfPageSize.A4;
markdownToPdfConverter.PdfDocumentOptions.PageOrientation = PdfPageOrientation.Landscape;
markdownToPdfConverter.PdfDocumentOptions.Margins.Left = 20;
markdownToPdfConverter.PdfDocumentOptions.Margins.Right = 20;
markdownToPdfConverter.PdfDocumentOptions.Margins.Top = 30;
markdownToPdfConverter.PdfDocumentOptions.Margins.Bottom = 30;
```

### Use Your Own Style Sheet

```csharp
markdownToPdfConverter.PdfDocumentOptions.StyleSheet = @"
h1 {
    font-size: 24pt;
    color: #0b57d0;
}
";
```

```csharp
byte[] inputMarkdownBytes = System.IO.File.ReadAllBytes(markdownFilePath);
string markdownString = Encoding.UTF8.GetString(inputMarkdownBytes);
string baseUrl = "file://" + markdownFilePath;
```

This topic has 16 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-markdown-to-pdf.htm

## Word Documents Placed in PDF Documents

When you build a PDF document with the `PdfDocument` class, you can place a Word document on its pages, among the text, the images and whatever other elements your code adds. Rendering begins at a chosen position on the current page and goes on over however many new pages are required, always within the PDF document margins. Structure, headings, links and images of the Word document are all preserved.

### Where the Content Goes, How Wide and at What Zoom

```csharp
PdfWordElement wordElement = new PdfWordElement(inputWordBytes)
{
    X = 0,
    Y = crtYPos,
    // 0 extends the content to the right margin of the page
    Width = 0,
    Zoom = 100,
    GenerateDocumentOutline = true
};

PdfContentRenderInfo wordRenderInfo = pdfDocument.AddWord(wordElement);
```

### What the Rendering Returns

```csharp
// The rendered area reported for the last page places the elements after the content
crtYPos = wordRenderInfo.LastPageRectangle.Bounds.Bottom + 15;

PdfTextElement closingElement = new PdfTextElement("This text was added after the Word content", textFont)
{
    X = 0,
    Y = crtYPos,
    Width = pdfDocument.ContentWidth
};
pdfDocument.AddText(closingElement);
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-word-documents-to-pdf-documents.htm

## Excel Workbooks Placed in PDF Documents

When you build a PDF document with the `PdfDocument` class, you can place an Excel workbook on its pages, among the text, the images and whatever other elements your code adds. The worksheets begin at a chosen position on the current page and go on over however many new pages are required, always within the PDF document margins. Formatting, images and shapes of the workbook are all preserved in the worksheets.

### Where the Content Goes, How Wide and at What Zoom

```csharp
PdfExcelElement excelElement = new PdfExcelElement(inputExcelBytes)
{
    X = 0,
    Y = crtYPos,
    // 0 extends the content to the right margin of the page
    Width = 0,
    Zoom = 100
};

PdfContentRenderInfo excelRenderInfo = pdfDocument.AddExcel(excelElement);
```

This topic has 2 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-excel-workbooks-to-pdf-documents.htm

## RTF Documents Placed in PDF Documents

When you build a PDF document with the `PdfDocument` class, you can place an RTF document on its pages, among the text, the images and whatever other elements your code adds. Rendering begins at a chosen position on the current page and goes on over however many new pages are required, always within the PDF document margins. Formatting, headings, links and images of the RTF document are all preserved.

### Supplying the RTF Content

```csharp
// A RTF string is given to the element as it is
PdfRtfElement rtfElement = new PdfRtfElement(rtfString);

// The content of a RTF file
PdfRtfElement rtfFileElement = new PdfRtfElement(inputRtfBytes);
```

### Where the Content Goes, How Wide and at What Zoom

```csharp
rtfElement.X = 0;
rtfElement.Y = crtYPos;
// 0 extends the content to the right margin of the page
rtfElement.Width = 0;
rtfElement.Zoom = 100;
// The headings of the RTF document join the outline of the PDF document
rtfElement.GenerateDocumentOutline = true;

PdfContentRenderInfo rtfRenderInfo = pdfDocument.AddRtf(rtfElement);
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-rtf-documents-to-pdf-documents.htm

## Markdown Content Placed in PDF Documents

When you build a PDF document with the `PdfDocument` class, you can place Markdown content on its pages, among the text, the images and whatever other elements your code adds. Rendering begins at a chosen position on the current page and goes on over however many new pages are required, always within the PDF document margins. Structure, headings, links, code blocks and images of the Markdown content are all preserved.

### Supplying the Markdown Content

```csharp
// A Markdown string with a base URL for its relative links and images
PdfMarkdownElement markdownElement = new PdfMarkdownElement(markdownString, baseUrl);

// A Markdown file
PdfMarkdownElement markdownFileElement = new PdfMarkdownElement(markdownFilePath);
```

### Where the Content Goes, How Wide and at What Zoom

```csharp
markdownElement.X = 0;
markdownElement.Y = crtYPos;
// 0 extends the content to the right margin of the page
markdownElement.Width = 0;
markdownElement.Zoom = 100;
// The CSS applied to the rendered Markdown content
markdownElement.StyleSheet = styleSheet;
// The headings of the Markdown content join the outline of the PDF document
markdownElement.GenerateDocumentOutline = true;

PdfContentRenderInfo markdownRenderInfo = pdfDocument.AddMarkdown(markdownElement);
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-markdown-content-to-pdf-documents.htm

## Document Fonts in Word to PDF Conversion

Three font sources are available to the Word to PDF Converter when it draws the text of a document: fonts installed on the machine, fonts that the author stored inside the Word document, and font files that you pass to the converter. As a result, the text looks unchanged even on a server that lacks the fonts the document uses.

### Fonts Embedded in the Word Document

```csharp
wordToPdfConverter.UseEmbeddedFonts = true;
```

### Supply Font Files

```csharp
wordToPdfConverter.FontFiles.Add(Path.Combine(fontsPath, "DejaVuSerif.ttf"));
```

### Supply Fallback Font Files

```csharp
wordToPdfConverter.FallbackFontFiles.Add(Path.Combine(fontsPath, "NotoSansArabic-Regular.ttf"));
```

This topic has 4 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-word-to-pdf-with-document-fonts.htm

## Document Headers and Footers in Word to PDF Conversion

On the PDF pages, the Word to PDF Converter reproduces the running header and footer that the Word document defines. Page number fields and page count fields inside them are kept, and so is a different first page if the document defines one. To switch this feature on or off, set the `WordToPdfDocumentOptions.UseHeaderFooterFromWord` property; its default value is true.

### Keep the Word Document Header and Footer

```csharp
wordToPdfConverter.PdfDocumentOptions.UseHeaderFooterFromWord = true;
```

### Put Another Header or Footer in Place of the Document One

```csharp
wordToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.Html = footerHtml;
wordToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.HtmlBaseUrl = footerHtmlBaseUrl;
wordToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.AutoSizeContentHeight = true;
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-word-to-pdf-with-document-headers-and-footers.htm

## Outline, Open Action and Attachments in Word to PDF Conversion

With the Word to PDF Converter, the headings found in the Word document can become the outline of the resulting PDF document. You can also add bookmarks of your own to that outline, choose which action runs on opening the document, and attach files to it. All these options live on the `WordToPdfDocumentOptions` object that the `WordToPdfConverter.PdfDocumentOptions` property returns. The Excel, RTF and Markdown to PDF converters offer the bookmark, open action and attachment options as well. Building the outline out of headings is offered by the RTF and Markdown to PDF converters too.

### Build the Outline out of the Headings in the Document

```csharp
wordToPdfConverter.PdfDocumentOptions.GenerateDocumentOutline = true;
```

### Bookmarks of Your Own

```csharp
// Bookmarks added to the outline after the ones created from the headings: a bookmark to
// a page location with a child bookmark and a bookmark opening a web address
PdfBookmark contentBookmark = wordToPdfConverter.PdfDocumentOptions.Bookmarks.Add(
    "Converted Word document", firstContentPage, PdfLinkPageLocation.FitWidth(0));
contentBookmark.Bold = true;
contentBookmark.Color = PdfColor.DarkBlue;
contentBookmark.Children.Add("Top of the first page, zoomed", firstContentPage, PdfLinkPageLocation.AtCoordinates(0, 0, 1.5f));

wordToPdfConverter.PdfDocumentOptions.Bookmarks.AddUrl("Library web site", "https://www.hiqpdf.com");
```

### Choose the Open Action

```csharp
// The action executed when the document is opened: go to the first page of the
// converted content, fit to the page width
wordToPdfConverter.PdfDocumentOptions.OpenAction = new PdfGoToPageAction(firstContentPage, PdfLinkPageLocation.FitWidth(0));
```

### File Attachments for the Document

```csharp
// Attach the source Word document to the generated PDF. The attachment appears in the
// Attachments panel of the PDF viewer
PdfFileAttachment attachment = PdfFileAttachment.FromBytes(inputWordBytes, "Source_Document.docx");
attachment.Description = "The Word document the PDF was generated from";
wordToPdfConverter.PdfDocumentOptions.AddFileAttachment(attachment);

// The panel shown by the viewer when the document is opened
wordToPdfConverter.PdfDocumentOptions.Viewer.PageMode = PdfPageMode.Attachments;
```

This topic has 5 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-word-to-pdf-with-outline-open-action-and-attachments.htm

## Document Headers and Footers in RTF to PDF Conversion

On the PDF pages, the RTF to PDF Converter reproduces the running header and footer that the RTF document defines. Page number fields and page count fields inside them are kept, and so is a different first page if the document defines one. To switch this feature on or off, set the `RtfToPdfDocumentOptions.UseHeaderFooterFromRtf` property; its default value is true.

### Keep the RTF Document Header and Footer

```csharp
rtfToPdfConverter.PdfDocumentOptions.UseHeaderFooterFromRtf = true;
```

### Put Another Header or Footer in Place of the Document One

```csharp
rtfToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.Html = footerHtml;
rtfToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.HtmlBaseUrl = footerHtmlBaseUrl;
rtfToPdfConverter.PdfDocumentOptions.PdfHtmlFooter.AutoSizeContentHeight = true;
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-rtf-to-pdf-with-document-headers-and-footers.htm

## Rules for all the samples in this skill

- A converter instance works for one conversion only. For each conversion, construct a fresh converter,
  because calling the same instance a second time throws.
- The `Licensing.SerialNumber` field is static. Assign it a single time in each process, ahead of the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles at https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
