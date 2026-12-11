# Split PDF documents: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Split PDF Documents

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/split-pdf-documents.htm

### Extract and Remove Pages

```csharp
using PdfSplit pdfSplit = new PdfSplit(inputPdfBytes, null);

// One page, a range of pages and the pages of several ranges
byte[] pagePdf = pdfSplit.ExtractPage(2);
byte[] pagesPdf = pdfSplit.ExtractPages(2, 4);
byte[] rangesPdf = pdfSplit.ExtractPages("1,3-4,6-");

// The loaded document without some pages
byte[] remainingPdf = pdfSplit.RemovePages("2,5");
```

### Split in Several Documents

```csharp
// Two pages per document
List<byte[]> parts = pdfSplit.SplitByPageCount(2);

// One document for each range
List<byte[]> chapters = pdfSplit.SplitByPageRanges(new[] { "1-2", "3-5", "6-" });
```

### Code Sample - Split PDF Documents

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.IO.Compression;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class SplitPdfDocumentsController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;

        public SplitPdfDocumentsController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> SplitPdf(SplitPdfDocumentsViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            byte[] inputPdfBytes = await ReadInputPdf(model);
            string password = !string.IsNullOrEmpty(model.OwnerPassword) ? model.OwnerPassword :
                !string.IsNullOrEmpty(model.UserPassword) ? model.UserPassword : null;

            using PdfSplit pdfSplit = new PdfSplit(inputPdfBytes, password);

            if (model.SetDocumentTitle)
            {
                // The document information, security options and viewer preferences set on the splitter are
                // written in every document it produces; the other properties come from the loaded document
                pdfSplit.Properties.Title = model.DocumentTitle;
            }

            int pageCount = pdfSplit.PageCount;

            switch (model.SplitOperation)
            {
                case "ExtractPage":
                    {
                        CheckPage(model.PageNumber, pageCount);
                        // One page of the loaded document, with its links, bookmarks and fields
                        byte[] pagePdf = pdfSplit.ExtractPage(model.PageNumber);
                        return PdfResult(pagePdf, "SplitPdfDocuments_Page_" + model.PageNumber + ".pdf");
                    }

                case "ExtractPages":
                    {
                        CheckPage(model.FirstPage, pageCount);
                        CheckPage(model.LastPage, pageCount);
                        if (model.FirstPage > model.LastPage)
                            throw new Exception("The first page must not be after the last page");
                        byte[] pagesPdf = pdfSplit.ExtractPages(model.FirstPage, model.LastPage);
                        return PdfResult(pagesPdf, "SplitPdfDocuments_Pages_" + model.FirstPage + "_" + model.LastPage + ".pdf");
                    }

                case "ExtractPageRanges":
                    {
                        // The pages of several ranges, for example "1,3-4,6-", are extracted in the order of the ranges
                        byte[] rangesPdf = pdfSplit.ExtractPages(model.PageRanges);
                        return PdfResult(rangesPdf, "SplitPdfDocuments_Ranges.pdf");
                    }

                case "RemovePages":
                    {
                        // The loaded document without the pages of the given ranges
                        byte[] remainingPdf = pdfSplit.RemovePages(model.RemovePageRanges);
                        return PdfResult(remainingPdf, "SplitPdfDocuments_Removed.pdf");
                    }

                case "SplitByPageCount":
                    {
                        if (model.PagesPerDocument < 1)
                            throw new Exception("The number of pages per document must be at least 1");
                        // Documents of the given number of pages; the last document may have fewer pages
                        List<byte[]> parts = pdfSplit.SplitByPageCount(model.PagesPerDocument);
                        return ZipResult(parts, "SplitPdfDocuments_by_Page_Count.zip");
                    }

                case "SplitByPageRanges":
                    {
                        // One document for each range, for example "1-2;3-5;6-"
                        string[] ranges = model.SplitPageRanges.Split(';', StringSplitOptions.RemoveEmptyEntries);
                        List<byte[]> parts = pdfSplit.SplitByPageRanges(ranges);
                        return ZipResult(parts, "SplitPdfDocuments_by_Page_Ranges.zip");
                    }

                default:
                    throw new Exception("Unknown split operation");
            }
        }

        private static void CheckPage(int pageNumber, int pageCount)
        {
            if (pageNumber < 1 || pageNumber > pageCount)
                throw new Exception("The page number must be between 1 and " + pageCount);
        }

        private static FileResult PdfResult(byte[] pdfBuffer, string fileName)
        {
            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = fileName;
            return fileResult;
        }

        // The documents of a split are downloaded together in a zip archive
        private static FileResult ZipResult(List<byte[]> documents, string fileName)
        {
            using MemoryStream zipStream = new MemoryStream();
            using (ZipArchive zipArchive = new ZipArchive(zipStream, ZipArchiveMode.Create, true))
            {
                for (int i = 0; i < documents.Count; i++)
                {
                    ZipArchiveEntry entry = zipArchive.CreateEntry("Document_" + (i + 1) + ".pdf", CompressionLevel.Optimal);
                    using Stream entryStream = entry.Open();
                    entryStream.Write(documents[i], 0, documents[i].Length);
                }
            }

            FileResult fileResult = new FileContentResult(zipStream.ToArray(), "application/zip");
            fileResult.FileDownloadName = fileName;
            return fileResult;
        }

        private async Task<byte[]> ReadInputPdf(SplitPdfDocumentsViewModel model)
        {
            // If an uploaded file exists, use it with priority
            if (model.PdfFile != null && model.PdfFile.Length > 0)
            {
                try
                {
                    using var ms = new MemoryStream();
                    await model.PdfFile.CopyToAsync(ms);
                    return ms.ToArray();
                }
                catch (Exception ex)
                {
                    throw new Exception("Failed to read the uploaded PDF file", ex);
                }
            }

            // Otherwise, fall back to the URL
            string pdfUrl = model.PdfFileUrl?.Trim();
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

        private SplitPdfDocumentsViewModel SetViewModel()
        {
            var model = new SplitPdfDocumentsViewModel();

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
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "SplitPdfDocuments".Length);

            model.PdfFileUrl = rootUrl + "/DemoFiles/Pdf/Multi_Page_Document.pdf";

            return model;
        }

        private string GetDemoFilesPath() => m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/";
    }
}
```
