# Tag PDF for accessibility: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Auto Tag PDF for Accessibility

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/auto-tag-pdf-for-accessibility.htm

### Tag a PDF Document

```csharp
// Load the PDF document to tag
using PdfTagger pdfTagger = new PdfTagger("report.pdf");

// Find the structure of the document and tag its content
pdfTagger.AutoTag();

// Save the tagged document to a file
pdfTagger.SaveToFile("report_tagged.pdf");
```

### PDF Standard, Language and Title

```csharp
// Write the tagged document as PDF/UA-2
pdfTagger.PdfStandard = PdfStandard.PdfUa2;

// The language and the title, for a document that does not declare them
pdfTagger.Language = "en-US";
pdfTagger.Title = "Annual Review";
```

### Images, Charts and Diagrams

```csharp
pdfTagger.ImageAlternativeText = "Illustration";

// Tag the charts and the diagrams as figures
pdfTagger.DrawingsAsFigures = true;

// A text of its own for each chart
pdfTagger.ImageAlternativeTextProvider = figure =>
    figure.IsDrawing ? "Chart on page " + figure.PageNumber : null;
```

### Tagging Result

```csharp
pdfTagger.AutoTag();

PdfTaggingResult result = pdfTagger.Result;
Console.WriteLine($"Headings: {result.Headings}, tables: {result.Tables}, figures: {result.Images.Length}");

// The scanned pages have no text to tag
if (result.PagesWithoutText.Length > 0)
    Console.WriteLine("Pages without text: " + string.Join(", ", result.PagesWithoutText));
```

### Code Sample - Auto Tag PDF for Accessibility

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class AutoTagPdfController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public AutoTagPdfController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> TagPdf(AutoTagPdfViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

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

                outputFileName = Path.GetFileNameWithoutExtension(model.PdfFile.FileName) + "_Tagged.pdf";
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

                outputFileName = Path.GetFileNameWithoutExtension(new Uri(model.PdfFileUrl).AbsolutePath) + "_Tagged.pdf";
            }

            // Load the PDF document to tag. The password is needed only for a password-protected document
            string password = !string.IsNullOrEmpty(model.Password) ? model.Password : null;
            using PdfTagger pdfTagger = new PdfTagger(inputPdfBytes, password);

            // The PDF standard of the tagged document: PDF/UA-1, PDF/UA-2 or a tagged PDF without a standard
            pdfTagger.PdfStandard = model.PdfStandard == "PdfUa2" ? PdfStandard.PdfUa2 :
                model.PdfStandard == "None" ? PdfStandard.None : PdfStandard.PdfUa1;

            // The language of a document that does not declare one. When it is not set, the language is found
            // from the text of the document
            if (!string.IsNullOrWhiteSpace(model.Language))
                pdfTagger.Language = model.Language.Trim();

            // The title of a document that has no title. When it is not set, the first heading is used
            if (!string.IsNullOrWhiteSpace(model.Title))
                pdfTagger.Title = model.Title.Trim();

            // The alternative text of the images and of the drawings. An application can give each image its own
            // text with the ImageAlternativeTextProvider function
            if (!string.IsNullOrWhiteSpace(model.ImageAlternativeText))
                pdfTagger.ImageAlternativeText = model.ImageAlternativeText.Trim();

            // Mark the images as artifacts instead of figures of the document structure
            pdfTagger.ImagesAsArtifacts = model.ImagesAsArtifacts;

            // Tag the charts and the diagrams made of lines and curves as figures
            pdfTagger.DrawingsAsFigures = model.DrawingsAsFigures;

            // Tag the cells of the first row of each table as header cells
            pdfTagger.FirstTableRowIsHeader = model.FirstTableRowIsHeader;

            // Add a bookmark for each heading to a document without bookmarks
            pdfTagger.AddBookmarks = model.AddBookmarks;

            // Leave the fonts the document uses without embedding them as they are instead of embedding them
            pdfTagger.KeepStandardFonts = model.KeepStandardFonts;

            // Replace the tags of a document that is already tagged
            pdfTagger.ReplaceExistingTags = model.ReplaceExistingTags;

            // Find the structure of the document and tag its content
            pdfTagger.AutoTag();

            // Save the tagged document in a memory buffer
            byte[] outPdfBuffer = pdfTagger.Save();

            // Send the tagged PDF document to the browser as a download
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = outputFileName;
            return fileResult;
        }

        private AutoTagPdfViewModel SetViewModel()
        {
            var model = new AutoTagPdfViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "AutoTagPdf".Length);

            model.PdfFileUrl = rootUrl + "/DemoFiles/Pdf/Untagged_Report.pdf";

            return model;
        }
    }
}
```
