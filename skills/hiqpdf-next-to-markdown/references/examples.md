# Convert to Markdown: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Convert HTML to Markdown

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-html-to-markdown.htm

### Convert HTML to Markdown Using the HtmlToMarkdown Class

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

### Markdown Options

```csharp
// Write the text of the links without their addresses
htmlToMarkdownConverter.IncludeLinks = false;

// Embed the images in the Markdown text
htmlToMarkdownConverter.ImageMode = MarkdownImageMode.Embed;
```

```csharp
// Convert only the main content of the page
htmlToMarkdownConverter.ConvertedElementsSelector = "main";

// Leave the navigation and the footer out of the Markdown
htmlToMarkdownConverter.ExcludedElementsSelector = "nav, footer";
```

### HTML Loading Options

```csharp
// Start the conversion after the element with the given CSS selector is present in the page
htmlToMarkdownConverter.WaitForSelector = "#content-loaded";
```

### Asynchronous HTML to Markdown Methods

```csharp
HtmlToMarkdown htmlToMarkdownConverter = new HtmlToMarkdown();

string markdown = await htmlToMarkdownConverter.ConvertUrlToMarkdownAsync("https://www.example.com", cancellationToken);
```

### Code Sample - Convert HTML to Markdown

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Text;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class HtmlToMarkdownController : Controller
    {
        public IActionResult Index()
        {
            var model = new HtmlToMarkdownViewModel();

            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToMarkdown(HtmlToMarkdownViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // create the HTML to Markdown converter
            HtmlToMarkdown htmlToMarkdownConverter = new HtmlToMarkdown();

            // set browser width
            htmlToMarkdownConverter.BrowserWidth = model.BrowserWidth;

            // write the links of the HTML document as Markdown links
            htmlToMarkdownConverter.IncludeLinks = model.IncludeLinks;

            // set how the images of the HTML document are written in Markdown
            htmlToMarkdownConverter.ImageMode = SelectedImageMode(model.ImageMode);

            // set wait time before starting conversion
            htmlToMarkdownConverter.WaitBeforeConvert = model.WaitTime;

            // set HTML Load timeout
            htmlToMarkdownConverter.HtmlLoadedTimeout = model.LoadHtmlTimeout;

            string markdown = null;
            if (model.UrlOrHtmlCode == "ConvertUrl")
            {
                // convert URL
                string url = model.Url;

                markdown = htmlToMarkdownConverter.ConvertUrlToMarkdown(url);
            }
            else
            {
                // convert HTML code
                string htmlCode = model.HtmlCode;
                string baseUrl = model.BaseUrl;

                markdown = htmlToMarkdownConverter.ConvertHtmlToMarkdown(htmlCode ?? string.Empty, baseUrl);
            }

            // send the Markdown file to browser
            FileResult fileResult = new FileContentResult(Encoding.UTF8.GetBytes(markdown), "text/markdown; charset=utf-8");
            fileResult.FileDownloadName = "HtmlToMarkdown.md";

            return fileResult;
        }

        private MarkdownImageMode SelectedImageMode(string selectedValue)
        {
            switch (selectedValue)
            {
                case "None":
                    return MarkdownImageMode.None;
                case "KeepSource":
                    return MarkdownImageMode.KeepSource;
                case "Embed":
                    return MarkdownImageMode.Embed;
                default:
                    return MarkdownImageMode.Link;
            }
        }
    }
}
```

## Convert Word DOCX to Markdown

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-word-docx-to-markdown.htm

### Convert a Word Document to Markdown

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

### Pictures of the Document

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

### Open Password Protected Documents

```csharp
wordToMarkdownConverter.OpenPassword = "open-password";
```

### Asynchronous Methods

```csharp
string markdown = await wordToMarkdownConverter.ConvertToMarkdownAsync(wordBytes, cancellationToken);
```

### Code Sample - Convert Word DOCX to Markdown

```csharp
using System;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class WordToMarkdownController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public WordToMarkdownController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> ConvertWordToMarkdown(WordToMarkdownViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create the Word to Markdown converter instance with default options
            WordToMarkdownConverter wordToMarkdownConverter = new WordToMarkdownConverter();

            // Optionally set the password to open a password-protected Word document
            if (!string.IsNullOrEmpty(model.OpenPassword))
                wordToMarkdownConverter.OpenPassword = model.OpenPassword;

            // Write the pictures as their alternative text or embed their images in the Markdown text
            wordToMarkdownConverter.ImageMode = model.ImageMode == "Embed" ? WordToMarkdownImageMode.Embed : WordToMarkdownImageMode.None;

            byte[] inputWordBytes = null;
            string outputFileName = null;

            // If an uploaded file exists, use it with priority
            if (model.WordFile != null && model.WordFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await model.WordFile.CopyToAsync(ms);
                    inputWordBytes = ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded Word file", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.WordFile.FileName) + ".md";
            }
            else
            {
                // Otherwise, fall back to the URL
                string wordUrl = model.WordFileUrl?.Trim();
                if (string.IsNullOrWhiteSpace(wordUrl))
                    throw new Exception("No Word file provided: upload a file or specify a URL");

                try
                {
                    if (wordUrl.StartsWith("file://", StringComparison.OrdinalIgnoreCase))
                    {
                        string localPath = new Uri(wordUrl).LocalPath;
                        inputWordBytes = await System.IO.File.ReadAllBytesAsync(localPath);
                    }
                    else
                    {
                        using var httpClient = new System.Net.Http.HttpClient();
                        inputWordBytes = await httpClient.GetByteArrayAsync(wordUrl);
                    }
                }
                catch (Exception ex)
                {
                    throw new Exception("Could not download the Word file from URL", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.WordFileUrl) + ".md";
            }

            // Convert the Word document to Markdown
            string markdown = wordToMarkdownConverter.ConvertToMarkdown(inputWordBytes);

            // Encode the Markdown text as UTF-8 bytes
            byte[] outputMarkdownBytes = Encoding.UTF8.GetBytes(markdown);

            // Return the Markdown text as a downloadable file
            return File(outputMarkdownBytes, "text/markdown; charset=utf-8", outputFileName);
        }

        private WordToMarkdownViewModel SetViewModel()
        {
            var model = new WordToMarkdownViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "WordToMarkdown".Length);

            model.WordFileUrl = rootUrl + "/DemoFiles/Word/Word_Document.docx";

            return model;
        }
    }
}
```

## Convert Excel XLSX to Markdown

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-excel-xlsx-to-markdown.htm

### Convert an Excel Workbook to Markdown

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

### Pictures of the Worksheets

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

### Worksheets to Convert

```csharp
excelToMarkdownConverter.ConvertOnlyFirstWorksheet = true;
excelToMarkdownConverter.DisplayWorksheetTitle = false;
```

### Values of the Formulas

```csharp
excelToMarkdownConverter.RecalculateFormulas = true;
```

### Open Password Protected Workbooks

```csharp
excelToMarkdownConverter.OpenPassword = "open-password";
```

### Asynchronous Methods

```csharp
string markdown = await excelToMarkdownConverter.ConvertToMarkdownAsync(excelBytes, cancellationToken);
```

### Code Sample - Convert Excel XLSX to Markdown

```csharp
using System;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class ExcelToMarkdownController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public ExcelToMarkdownController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> ConvertExcelToMarkdown(ExcelToMarkdownViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create the Excel to Markdown converter instance with default options
            ExcelToMarkdownConverter excelToMarkdownConverter = new ExcelToMarkdownConverter();

            // Optionally set the password to open a password-protected Excel workbook
            if (!string.IsNullOrEmpty(model.OpenPassword))
                excelToMarkdownConverter.OpenPassword = model.OpenPassword;

            // Set whether to convert only the first worksheet or all the worksheets of the workbook
            excelToMarkdownConverter.ConvertOnlyFirstWorksheet = model.ConvertOnlyFirstWorksheet;

            // Set whether the name of each worksheet is written as a heading before its content
            excelToMarkdownConverter.DisplayWorksheetTitle = model.DisplayWorksheetTitle;

            // Set whether the formulas are calculated again during the conversion
            excelToMarkdownConverter.RecalculateFormulas = model.RecalculateFormulas;

            // Write the pictures as their alternative text or embed their images in the Markdown text
            excelToMarkdownConverter.ImageMode = model.ImageMode == "Embed" ? ExcelToMarkdownImageMode.Embed : ExcelToMarkdownImageMode.None;

            byte[] inputExcelBytes = null;
            string outputFileName = null;

            // If an uploaded file exists, use it with priority
            if (model.ExcelFile != null && model.ExcelFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await model.ExcelFile.CopyToAsync(ms);
                    inputExcelBytes = ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded Excel file", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.ExcelFile.FileName) + ".md";
            }
            else
            {
                // Otherwise, fall back to the URL
                string excelUrl = model.ExcelFileUrl?.Trim();
                if (string.IsNullOrWhiteSpace(excelUrl))
                    throw new Exception("No Excel file provided: upload a file or specify a URL");

                try
                {
                    if (excelUrl.StartsWith("file://", StringComparison.OrdinalIgnoreCase))
                    {
                        string localPath = new Uri(excelUrl).LocalPath;
                        inputExcelBytes = await System.IO.File.ReadAllBytesAsync(localPath);
                    }
                    else
                    {
                        using var httpClient = new System.Net.Http.HttpClient();
                        inputExcelBytes = await httpClient.GetByteArrayAsync(excelUrl);
                    }
                }
                catch (Exception ex)
                {
                    throw new Exception("Could not download the Excel file from URL", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.ExcelFileUrl) + ".md";
            }

            // Convert the Excel workbook to Markdown
            string markdown = excelToMarkdownConverter.ConvertToMarkdown(inputExcelBytes);

            // Encode the Markdown text as UTF-8 bytes
            byte[] outputMarkdownBytes = Encoding.UTF8.GetBytes(markdown);

            // Return the Markdown text as a downloadable file
            return File(outputMarkdownBytes, "text/markdown; charset=utf-8", outputFileName);
        }

        private ExcelToMarkdownViewModel SetViewModel()
        {
            var model = new ExcelToMarkdownViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "ExcelToMarkdown".Length);

            model.ExcelFileUrl = rootUrl + "/DemoFiles/Excel/Excel_Document.xlsx";

            return model;
        }
    }
}
```

## Convert RTF to Markdown

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-rtf-to-markdown.htm

### Convert an RTF Document to Markdown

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

### Pictures of the Document

```csharp
rtfToMarkdownConverter.ImageMode = RtfToMarkdownImageMode.Embed;
```

```csharp
rtfToMarkdownConverter.ImageMode = RtfToMarkdownImageMode.File;

// The folder where the image files are saved
rtfToMarkdownConverter.ImagesFolder = "output/document_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
rtfToMarkdownConverter.ImagesLinkPath = "document_images";
rtfToMarkdownConverter.ImageFileName = "picture";
```

### Asynchronous Methods

```csharp
string markdown = await rtfToMarkdownConverter.ConvertToMarkdownAsync(rtfBytes, cancellationToken);
```

### Code Sample - Convert RTF to Markdown

```csharp
using System;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class RtfToMarkdownController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public RtfToMarkdownController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> ConvertRtfToMarkdown(RtfToMarkdownViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create the RTF to Markdown converter instance with default options
            RtfToMarkdownConverter rtfToMarkdownConverter = new RtfToMarkdownConverter();

            // Leave the pictures out or embed their images in the Markdown text
            rtfToMarkdownConverter.ImageMode = model.ImageMode == "Embed" ? RtfToMarkdownImageMode.Embed : RtfToMarkdownImageMode.None;

            byte[] inputRtfBytes = null;
            string outputFileName = null;

            // If an uploaded file exists, use it with priority
            if (model.RtfFile != null && model.RtfFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await model.RtfFile.CopyToAsync(ms);
                    inputRtfBytes = ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded RTF file", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.RtfFile.FileName) + ".md";
            }
            else
            {
                // Otherwise, fall back to the URL
                string rtfUrl = model.RtfFileUrl?.Trim();
                if (string.IsNullOrWhiteSpace(rtfUrl))
                    throw new Exception("No RTF file provided: upload a file or specify a URL");

                try
                {
                    if (rtfUrl.StartsWith("file://", StringComparison.OrdinalIgnoreCase))
                    {
                        string localPath = new Uri(rtfUrl).LocalPath;
                        inputRtfBytes = await System.IO.File.ReadAllBytesAsync(localPath);
                    }
                    else
                    {
                        using var httpClient = new System.Net.Http.HttpClient();
                        inputRtfBytes = await httpClient.GetByteArrayAsync(rtfUrl);
                    }
                }
                catch (Exception ex)
                {
                    throw new Exception("Could not download the RTF file from URL", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.RtfFileUrl) + ".md";
            }

            // Convert the RTF document to Markdown
            string markdown = rtfToMarkdownConverter.ConvertToMarkdown(inputRtfBytes);

            // Encode the Markdown text as UTF-8 bytes
            byte[] outputMarkdownBytes = Encoding.UTF8.GetBytes(markdown);

            // Return the Markdown text as a downloadable file
            return File(outputMarkdownBytes, "text/markdown; charset=utf-8", outputFileName);
        }

        private RtfToMarkdownViewModel SetViewModel()
        {
            var model = new RtfToMarkdownViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "RtfToMarkdown".Length);

            model.RtfFileUrl = rootUrl + "/DemoFiles/Rtf/RTF_Document.rtf";

            return model;
        }
    }
}
```

## Convert PDF to Markdown

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-pdf-to-markdown.htm

### Create the PDF to Markdown Converter

```csharp
// Create a new PDF to Markdown converter instance
PdfToMarkdownConverter pdfToMarkdownConverter = new PdfToMarkdownConverter();
```

### Markdown Options

```csharp
// Write the tables as plain text
pdfToMarkdownConverter.DetectTables = false;

// Write the text of the links without their addresses
pdfToMarkdownConverter.IncludeLinks = false;

// Keep the page headers and footers in the Markdown text
pdfToMarkdownConverter.RemoveHeadersAndFooters = false;
```

### Images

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

### Open Password Protected PDFs

```csharp
pdfToMarkdownConverter.UserPassword = "user-password";
pdfToMarkdownConverter.OwnerPassword = "owner-password";
```

### Converted Page Range Limit

```csharp
pdfToMarkdownConverter.MaxPageCount = 10;
```

### Convert PDF to Markdown

```csharp
string markdown = pdfToMarkdownConverter.ConvertToMarkdown(pdfBytes);
```

```csharp
// Convert the pages 2 to 5
string markdown = pdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 2, 5);
```

### Asynchronous PDF to Markdown Methods

```csharp
PdfToMarkdownConverter pdfToMarkdownConverter = new PdfToMarkdownConverter();

string markdown = await pdfToMarkdownConverter.ConvertToMarkdownAsync(pdfBytes, cancellationToken);
```

### Code Sample - Convert PDF to Markdown

```csharp
using System;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfToMarkdownController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public PdfToMarkdownController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> ConvertPdfToMarkdown(PdfToMarkdownViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create the PDF to Markdown converter instance with default options
            PdfToMarkdownConverter pdfToMarkdownConverter = new PdfToMarkdownConverter();

            // Optionally set the user password to open a password-protected PDF
            if (!string.IsNullOrEmpty(model.UserPassword))
                pdfToMarkdownConverter.UserPassword = model.UserPassword;

            // Optionally set the owner password to open a password-protected PDF
            if (!string.IsNullOrEmpty(model.OwnerPassword))
                pdfToMarkdownConverter.OwnerPassword = model.OwnerPassword;

            // Write the text arranged in rows and columns as Markdown tables
            pdfToMarkdownConverter.DetectTables = model.DetectTables;

            // Write the links of the PDF document as Markdown links
            pdfToMarkdownConverter.IncludeLinks = model.IncludeLinks;

            // Leave out the text repeated at the top and at the bottom of the pages
            pdfToMarkdownConverter.RemoveHeadersAndFooters = model.RemoveHeadersAndFooters;

            // Leave the images out or embed them in the Markdown text
            pdfToMarkdownConverter.ImageMode = model.ImageMode == "Embed" ? PdfToMarkdownImageMode.Embed : PdfToMarkdownImageMode.None;

            // PDF page number to start the conversion from
            int startPageNumber = model.StartPageNumber;

            // PDF page number to end the conversion at
            // If 0, the conversion continues to the end of the document
            int endPageNumber = 0;
            if (model.EndPageNumber.HasValue)
                endPageNumber = model.EndPageNumber.Value;

            byte[] inputPdfBytes = null;
            string outputFileName = null;

            // If an uploaded file exists, use it with priority
            if (model.PdfFile != null && model.PdfFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await model.PdfFile.CopyToAsync(ms);
                    inputPdfBytes = ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded PDF file", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.PdfFile.FileName) + ".md";
            }
            else
            {
                // Otherwise, fall back to the URL
                string pdfUrl = model.PdfFileUrl?.Trim();
                if (string.IsNullOrWhiteSpace(pdfUrl))
                    throw new Exception("No PDF file provided: upload a file or specify a URL");

                try
                {
                    if (pdfUrl.StartsWith("file://", StringComparison.OrdinalIgnoreCase))
                    {
                        string localPath = new Uri(pdfUrl).LocalPath;
                        inputPdfBytes = await System.IO.File.ReadAllBytesAsync(localPath);
                    }
                    else
                    {
                        using var httpClient = new System.Net.Http.HttpClient();
                        inputPdfBytes = await httpClient.GetByteArrayAsync(pdfUrl);
                    }
                }
                catch (Exception ex)
                {
                    throw new Exception("Could not download the PDF file from URL", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.PdfFileUrl) + ".md";
            }

            // Convert the specified PDF page range to Markdown
            string markdown = pdfToMarkdownConverter.ConvertToMarkdown(inputPdfBytes, startPageNumber, endPageNumber);

            // Encode the Markdown text as UTF-8 bytes
            byte[] outputMarkdownBytes = Encoding.UTF8.GetBytes(markdown);

            // Return the Markdown text as a downloadable file
            return File(outputMarkdownBytes, "text/markdown; charset=utf-8", outputFileName);
        }

        private PdfToMarkdownViewModel SetViewModel()
        {
            var model = new PdfToMarkdownViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "PdfToMarkdown".Length);

            model.PdfFileUrl = rootUrl + "/DemoFiles/Pdf/Personal_Data_Document.pdf";

            return model;
        }
    }
}
```

## Convert Tagged PDF to Markdown

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-tagged-pdf-to-markdown.htm

### Convert a Tagged PDF to Markdown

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

### Pages to Convert

```csharp
// Convert the pages from 2 to 5
string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 2, 5);

// Convert from the page 3 to the end of the document
string markdownFromPage = taggedPdfToMarkdownConverter.ConvertToMarkdown("document.pdf", 3);
```

```csharp
taggedPdfToMarkdownConverter.MaxPageCount = 10;
```

### Open Password Protected PDFs

```csharp
taggedPdfToMarkdownConverter.UserPassword = "user-password";
taggedPdfToMarkdownConverter.OwnerPassword = "owner-password";
```

### Images of the Figures

```csharp
taggedPdfToMarkdownConverter.ImageMode = TaggedPdfToMarkdownImageMode.Embed;
```

```csharp
taggedPdfToMarkdownConverter.ImageMode = TaggedPdfToMarkdownImageMode.File;

// The folder where the image files are saved
taggedPdfToMarkdownConverter.ImagesFolder = "output/document_images";

// Optionally set the path used by the links of the Markdown text and the name of the files
taggedPdfToMarkdownConverter.ImagesLinkPath = "document_images";
taggedPdfToMarkdownConverter.ImageFileName = "figure";
```

### Check if the Tags Were Used

```csharp
string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown(pdfBytes);

bool documentWasTagged = taggedPdfToMarkdownConverter.DocumentStructureUsed;
```

### Asynchronous Methods

```csharp
string markdown = await taggedPdfToMarkdownConverter.ConvertToMarkdownAsync(pdfBytes, cancellationToken);
```

### Code Sample - Convert Tagged PDF to Markdown

```csharp
using System;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class TaggedPdfToMarkdownController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public TaggedPdfToMarkdownController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> ConvertTaggedPdfToMarkdown(TaggedPdfToMarkdownViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create the tagged PDF to Markdown converter instance with default options
            TaggedPdfToMarkdownConverter taggedPdfToMarkdownConverter = new TaggedPdfToMarkdownConverter();

            // Optionally set the user password to open a password-protected PDF
            if (!string.IsNullOrEmpty(model.UserPassword))
                taggedPdfToMarkdownConverter.UserPassword = model.UserPassword;

            // Optionally set the owner password to open a password-protected PDF
            if (!string.IsNullOrEmpty(model.OwnerPassword))
                taggedPdfToMarkdownConverter.OwnerPassword = model.OwnerPassword;

            // Leave the images of the figures out or embed them in the Markdown text
            taggedPdfToMarkdownConverter.ImageMode = model.ImageMode == "Embed" ? TaggedPdfToMarkdownImageMode.Embed : TaggedPdfToMarkdownImageMode.None;

            // PDF page number to start the conversion from
            int startPageNumber = model.StartPageNumber;

            // PDF page number to end the conversion at
            // If 0, the conversion continues to the end of the document
            int endPageNumber = 0;
            if (model.EndPageNumber.HasValue)
                endPageNumber = model.EndPageNumber.Value;

            byte[] inputPdfBytes = null;
            string outputFileName = null;

            // If an uploaded file exists, use it with priority
            if (model.PdfFile != null && model.PdfFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await model.PdfFile.CopyToAsync(ms);
                    inputPdfBytes = ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded PDF file", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.PdfFile.FileName) + ".md";
            }
            else
            {
                // Otherwise, fall back to the URL
                string pdfUrl = model.PdfFileUrl?.Trim();
                if (string.IsNullOrWhiteSpace(pdfUrl))
                    throw new Exception("No PDF file provided: upload a file or specify a URL");

                try
                {
                    if (pdfUrl.StartsWith("file://", StringComparison.OrdinalIgnoreCase))
                    {
                        string localPath = new Uri(pdfUrl).LocalPath;
                        inputPdfBytes = await System.IO.File.ReadAllBytesAsync(localPath);
                    }
                    else
                    {
                        using var httpClient = new System.Net.Http.HttpClient();
                        inputPdfBytes = await httpClient.GetByteArrayAsync(pdfUrl);
                    }
                }
                catch (Exception ex)
                {
                    throw new Exception("Could not download the PDF file from URL", ex);
                }

                outputFileName = Path.GetFileNameWithoutExtension(model.PdfFileUrl) + ".md";
            }

            // Convert the PDF document to Markdown using the tags of the document
            string markdown = taggedPdfToMarkdownConverter.ConvertToMarkdown(inputPdfBytes, startPageNumber, endPageNumber);

            // Encode the Markdown text as UTF-8 bytes
            byte[] outputMarkdownBytes = Encoding.UTF8.GetBytes(markdown);

            // Return the Markdown text as a downloadable file
            return File(outputMarkdownBytes, "text/markdown; charset=utf-8", outputFileName);
        }

        private TaggedPdfToMarkdownViewModel SetViewModel()
        {
            var model = new TaggedPdfToMarkdownViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "TaggedPdfToMarkdown".Length);

            model.PdfFileUrl = rootUrl + "/DemoFiles/Pdf/Personal_Data_Document.pdf";

            return model;
        }
    }
}
```
