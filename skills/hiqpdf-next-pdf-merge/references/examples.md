# Merging and combining PDFs: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Convert Multiple HTML to a Single PDF

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/merge-multiple-html-to-pdf.htm

### Demo Source Code

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;
using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class MergeMultipleHtmlToPdfController : Controller
    {
        public IActionResult Index()
        {
            var model = new MergeMultipleHtmlToPdfViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult MergePdf(MergeMultipleHtmlToPdfViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // The PDF document that receives the HTML documents: its page size and margins apply to all of them
            PdfDocumentCreateSettings pdfCreateSettings = new PdfDocumentCreateSettings()
            {
                PageSize = GetSelectedPageSize(model.PageSize),
                PageOrientation = GetSelectedPageOrientation(model.PageOrientation),
                Margins = new PdfMargins(model.LeftMargin, model.RightMargin, model.TopMargin, model.BottomMargin)
            };

            using PdfDocument pdfDocument = new PdfDocument(pdfCreateSettings);

            // Set the document security
            pdfDocument.Security.OpenPassword = model.OpenPassword;
            pdfDocument.Security.AllowPrinting = model.AllowPrinting;

            // One table of contents for the whole document, generated when the document is saved from the headings
            // of all the HTML documents added to it
            bool documentToc = model.TableOfContents == "Document";
            pdfDocument.TableOfContents.Enabled = documentToc;

            bool startOnNewPage = model.SecondDocumentStart == "NewPage";

            // Create the list of URLs to convert
            List<string> urlsToConvert = new List<string>() {
                model.Url1,
                model.Url2
            };

            // The position where the next HTML document starts in the current page
            float crtYPos = 0;

            for (int i = 0; i < urlsToConvert.Count; i++)
            {
                if (i > 0 && (startOnNewPage || crtYPos >= pdfDocument.ContentHeight))
                {
                    // The next HTML document starts at the top of a new page, as asked or because the previous
                    // one ended at the bottom of its last page
                    pdfDocument.AddPage();
                    crtYPos = 0;
                }

                // The HTML document starts at the current position and continues on as many new pages as it needs
                PdfHtmlElement htmlElement = new PdfHtmlElement(urlsToConvert[i]);
                htmlElement.Y = crtYPos;

                // Set the HTML to PDF Converter options of the element
                SetHtmlToPdfConverterOptions(htmlElement.Converter, pdfDocument, model);

                if (model.TableOfContents == "EachDocument")
                {
                    // Each HTML document has its own table of contents, inline at its start or on separate pages
                    // before it. The page numbers of the table count the pages already in the document
                    htmlElement.Converter.Document.GenerateTableOfContents = true;
                    htmlElement.Converter.Document.TableOfContents.Inline = !startOnNewPage || model.TocPlacement == "Inline";
                    htmlElement.Converter.Document.TableOfContents.PageNumbersOffset = pdfDocument.PageNumber - 1;
                }

                // Render the HTML document in the PDF document
                PdfHtmlRenderInfo renderInfo = pdfDocument.AddHtml(htmlElement);

                // The next HTML document starts below the rendered content of the last page
                crtYPos = renderInfo.LastPageRectangle.Bounds.Bottom;
            }

            // Save the PDF document in a memory buffer
            byte[] outPdfBuffer = pdfDocument.Save();

            // Send the PDF file to browser
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "Convert_Multiple_HTML.pdf";
            return fileResult;
        }

        private void SetHtmlToPdfConverterOptions(HtmlToPdf htmlToPdfConverter, PdfDocument pdfDocument, MergeMultipleHtmlToPdfViewModel model)
        {
            // set browser height if specified, otherwise use the default
            if (model.BrowserHeight.HasValue)
                htmlToPdfConverter.BrowserHeight = model.BrowserHeight.Value;

            // Set an additional delay, in seconds, to wait for asynchronous content after the initial load
            // The default value is 0
            htmlToPdfConverter.WaitBeforeConvert = model.WaitTime;

            // Set the maximum time, in seconds, to wait for the HTML page to load
            // The default value is 120 seconds
            htmlToPdfConverter.HtmlLoadedTimeout = model.LoadHtmlTimeout;

            // Set the page layout: how the width at which the HTML is laid out relates to the width of the document pages.
            // The pages of the element have the size, the orientation and the margins of the document
            PdfPageSize pageSize = pdfDocument.PageSize;
            switch (model.PageLayout)
            {
                case "LayoutAtPageWidth":
                    // The HTML is laid out at the content width of the page, one CSS pixel being 0.75 points.
                    // For HTML templates designed for the paper size
                    htmlToPdfConverter.LayoutAtPageWidth(pageSize);
                    break;
                default:
                    // The HTML is laid out as in a browser window of the given width and the result is scaled to the
                    // content width of the page, so a responsive site keeps its desktop layout. This is the default
                    // layout of the converter, with a 1024 pixel window
                    htmlToPdfConverter.FitBrowserWindowToPage(pageSize, windowWidth: model.BrowserWidth);
                    break;
            }

            // Enable the creation of a hierarchy of bookmarks from H1 to H6 tags. The bookmarks of all the HTML documents
            // join the outline of the PDF document
            htmlToPdfConverter.Document.GenerateDocumentOutline = model.AutoBookmarks;
        }

        private PdfPageSize GetSelectedPageSize(string pageSize)
        {
            switch (pageSize)
            {
                case "A0":
                    return PdfPageSize.A0;
                case "A1":
                    return PdfPageSize.A1;
                case "A10":
                    return PdfPageSize.A10;
                case "A2":
                    return PdfPageSize.A2;
                case "A3":
                    return PdfPageSize.A3;
                case "A4":
                    return PdfPageSize.A4;
                case "A5":
                    return PdfPageSize.A5;
                case "A6":
                    return PdfPageSize.A6;
                case "A7":
                    return PdfPageSize.A7;
                case "A8":
                    return PdfPageSize.A8;
                case "A9":
                    return PdfPageSize.A9;
                case "ArchA":
                    return PdfPageSize.ArchA;
                case "ArchB":
                    return PdfPageSize.ArchB;
                case "ArchC":
                    return PdfPageSize.ArchC;
                case "ArchD":
                    return PdfPageSize.ArchD;
                case "ArchE":
                    return PdfPageSize.ArchE;
                case "B0":
                    return PdfPageSize.B0;
                case "B1":
                    return PdfPageSize.B1;
                case "B2":
                    return PdfPageSize.B2;
                case "B3":
                    return PdfPageSize.B3;
                case "B4":
                    return PdfPageSize.B4;
                case "B5":
                    return PdfPageSize.B5;
                case "Flsa":
                    return PdfPageSize.Flsa;
                case "HalfLetter":
                    return PdfPageSize.HalfLetter;
                case "Ledger":
                    return PdfPageSize.Ledger;
                case "Legal":
                    return PdfPageSize.Legal;
                case "Letter":
                    return PdfPageSize.Letter;
                case "Letter11x17":
                    return PdfPageSize.Letter11x17;
                case "Note":
                    return PdfPageSize.Note;
                default:
                    return PdfPageSize.A4;
            }
        }

        private PdfPageOrientation GetSelectedPageOrientation(string pageOrientation)
        {
            return pageOrientation == "Portrait" ?
                PdfPageOrientation.Portrait : PdfPageOrientation.Landscape;
        }
    }
}
```

## Merge PDF Documents

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/merge-pdf-documents.htm

### Add Documents and Pages

```csharp
using PdfMerge pdfMerge = new PdfMerge();

// The add methods return the number of the first added page in the merged document
int firstDocumentPage = pdfMerge.AddPdf(firstPdfBytes);

// A blank page between the documents
int blankPage = pdfMerge.AddBlankPage(PdfPageSize.A4, PdfPageOrientation.Portrait);

// Selected pages of the second document, in the order of the ranges
int secondDocumentPage = pdfMerge.AddPdfPages(secondPdfBytes, "1,3-", null);

byte[] mergedPdf = pdfMerge.Save();
```

### Form Fields and Bookmarks

```csharp
pdfMerge.KeepFieldsSeparate = true;
pdfMerge.KeepSourceBookmarks = true;
pdfMerge.Bookmarks.Add("First document", firstDocumentPage, PdfLinkPageLocation.FitPage());
pdfMerge.Bookmarks.Add("Second document", secondDocumentPage, PdfLinkPageLocation.FitPage());
```

### Properties of the Merged Document

```csharp
pdfMerge.Properties.Title = "Merged Document";
pdfMerge.OpenAction = new PdfGoToPageAction(secondDocumentPage, PdfLinkPageLocation.FitPage());

PdfHtmlTemplate footer = pdfMerge.AddHtmlTemplate(0, 0, 300, 30,
    "<div style=\"font-family: Arial; font-size: 10px;\">Page {page_number} of {total_pages}</div>", null);
footer.HorizontalAlign = PdfTemplateHorizontalAlign.Center;
footer.VerticalAlign = PdfTemplateVerticalAlign.Bottom;
```

### Code Sample - Merge PDF Documents

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class MergePdfDocumentsController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;

        public MergePdfDocumentsController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> MergePdf(MergePdfDocumentsViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            byte[] firstPdfBytes = await ReadInputPdf(model.FirstPdfFile, model.FirstPdfFileUrl);
            byte[] secondPdfBytes = await ReadInputPdf(model.SecondPdfFile, model.SecondPdfFileUrl);
            string firstPassword = string.IsNullOrEmpty(model.FirstPassword) ? null : model.FirstPassword;
            string secondPassword = string.IsNullOrEmpty(model.SecondPassword) ? null : model.SecondPassword;

            using PdfMerge pdfMerge = new PdfMerge();

            // The bookmarks of the merged documents are copied in the merged document, under the bookmarks added below
            pdfMerge.KeepSourceBookmarks = model.KeepSourceBookmarks;

            // The fields with the same name in several merged documents are renamed, so each copy keeps its own value;
            // otherwise they become one field with the same value in all the copies
            pdfMerge.KeepFieldsSeparate = model.KeepFieldsSeparate;

            // The form fields and annotations of the merged document become static content
            pdfMerge.Flatten = model.FlattenMergedPdf;

            pdfMerge.Properties.Title = model.DocumentTitle;

            // The first document, all its pages or the pages of the given ranges. The add methods return the number
            // of the first added page in the merged document
            int firstDocumentPage = AddPdf(pdfMerge, firstPdfBytes, model.FirstPageRanges, firstPassword);
            AddBookmark(pdfMerge, model.AddDocumentBookmarks, "First document", firstDocumentPage);

            if (model.AddBlankPage)
            {
                // A blank page of the given size between the documents
                int blankPage = pdfMerge.AddBlankPage(SelectedPdfPageSize(model.BlankPageSize), SelectedPdfPageOrientation(model.BlankPageOrientation));
                AddBookmark(pdfMerge, model.AddDocumentBookmarks, "Blank page", blankPage);
            }

            if (model.AddImagePage)
            {
                // A page displaying an image: the page has the size of the image, or the image is fitted in a page of the given size
                string imagePath = Path.Combine(GetDemoFilesPath(), "Images", "image.jpg");
                int imagePage = model.FitImageInPage
                    ? pdfMerge.AddImagePage(imagePath, PdfPageSize.A4, PdfPageOrientation.Portrait)
                    : pdfMerge.AddImagePage(imagePath);
                AddBookmark(pdfMerge, model.AddDocumentBookmarks, "Image page", imagePage);
            }

            int secondDocumentPage = AddPdf(pdfMerge, secondPdfBytes, model.SecondPageRanges, secondPassword);
            AddBookmark(pdfMerge, model.AddDocumentBookmarks, "Second document", secondDocumentPage);

            if (model.AddSecondPdfTwice)
            {
                int copyPage = AddPdf(pdfMerge, secondPdfBytes, model.SecondPageRanges, secondPassword);
                AddBookmark(pdfMerge, model.AddDocumentBookmarks, "Second document, copy", copyPage);
            }

            if (model.AddHeaderFooter)
            {
                // A template is drawn in all the pages of the merged document; the page number variables are replaced in each page
                PdfHtmlTemplate footer = pdfMerge.AddHtmlTemplate(0, 0, 300, 30,
                    "<div style=\"font-family: Arial; font-size: 10px; color: #606060;\">Merged document, page {page_number} of {total_pages}</div>", null);
                footer.HorizontalAlign = PdfTemplateHorizontalAlign.Center;
                footer.VerticalAlign = PdfTemplateVerticalAlign.Bottom;
            }

            switch (model.OpenAction)
            {
                case "SecondDocument":
                    // The merged document opens at the first page of the second document
                    pdfMerge.OpenAction = new PdfGoToPageAction(secondDocumentPage, PdfLinkPageLocation.FitPage());
                    break;
                case "LastPage":
                    pdfMerge.OpenAction = new PdfGoToPageAction(pdfMerge.PageCount, PdfLinkPageLocation.FitWidth(0));
                    break;
                case "JavaScript":
                    pdfMerge.OpenAction = new PdfJavaScriptAction("app.alert('The merged document has " + pdfMerge.PageCount + " pages');");
                    break;
            }

            byte[] outPdfBuffer = pdfMerge.Save();

            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "MergePdfDocuments.pdf";
            return fileResult;
        }

        // Adds all the pages of a document, or the pages of the given ranges, and returns the number of the first
        // added page in the merged document
        private static int AddPdf(PdfMerge pdfMerge, byte[] pdfBytes, string pageRanges, string password)
        {
            if (string.IsNullOrWhiteSpace(pageRanges))
                return pdfMerge.AddPdf(pdfBytes, password);

            return pdfMerge.AddPdfPages(pdfBytes, pageRanges.Trim(), password);
        }

        private static void AddBookmark(PdfMerge pdfMerge, bool addBookmarks, string title, int pageNumber)
        {
            if (addBookmarks)
                pdfMerge.Bookmarks.Add(title, pageNumber, PdfLinkPageLocation.FitPage());
        }

        private static PdfPageSize SelectedPdfPageSize(string selectedValue)
        {
            switch (selectedValue)
            {
                case "A3": return PdfPageSize.A3;
                case "A5": return PdfPageSize.A5;
                case "Letter": return PdfPageSize.Letter;
                case "Legal": return PdfPageSize.Legal;
                case "Ledger": return PdfPageSize.Ledger;
                default: return PdfPageSize.A4;
            }
        }

        private static PdfPageOrientation SelectedPdfPageOrientation(string selectedValue)
        {
            return selectedValue == "Landscape" ? PdfPageOrientation.Landscape : PdfPageOrientation.Portrait;
        }

        private async Task<byte[]> ReadInputPdf(IFormFile pdfFile, string pdfFileUrl)
        {
            // If an uploaded file exists, use it with priority
            if (pdfFile != null && pdfFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await pdfFile.CopyToAsync(ms);
                    return ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded PDF file", ex);
                }
            }

            // Otherwise, fall back to the URL
            string pdfUrl = pdfFileUrl?.Trim();
            if (string.IsNullOrWhiteSpace(pdfUrl))
                throw new Exception("No PDF file provided: upload a file or specify a URL");

            try
            {
                if (pdfUrl.StartsWith("file://", StringComparison.OrdinalIgnoreCase))
                {
                    string localPath = new Uri(pdfUrl).LocalPath;
                    return await System.IO.File.ReadAllBytesAsync(localPath);
                }

                using var httpClient = new System.Net.Http.HttpClient();
                return await httpClient.GetByteArrayAsync(pdfUrl);
            }
            catch (Exception ex)
            {
                throw new Exception("Could not download the PDF file from URL", ex);
            }
        }

        private MergePdfDocumentsViewModel SetViewModel()
        {
            var model = new MergePdfDocumentsViewModel();

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder
            {
                Scheme = request.Scheme,
                Host = request.Host.Host,
                Path = request.PathBase.ToString() + request.Path.ToString(),
                Query = request.QueryString.ToString()
            };
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "MergePdfDocuments".Length);

            model.FirstPdfFileUrl = rootUrl + "/DemoFiles/Pdf/Multi_Page_Document.pdf";
            model.SecondPdfFileUrl = rootUrl + "/DemoFiles/Pdf/PDF_Form.pdf";

            return model;
        }

        private string GetDemoFilesPath() => m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/";
    }
}
```
