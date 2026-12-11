# Headers, footers and stamps: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Add HTML in Header and Footer with Page Numbers

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-header-footer.htm

### Page Numbering Options

```csharp
PdfHtmlHeaderFooter footer = htmlToPdfConverter.Document.PdfHtmlFooter;
footer.PageNumberOffset = 10;
footer.TotalPagesOffset = 10;
footer.PageCounterFontScale = 1.2f;
footer.PageNumbersFont = PdfFontManager.CreateBaseFont(fontFilePath);
footer.ShowOnlyInHtmlToPdfPages = false;
```

### Rendering Callback

```csharp
// The footer is skipped in the third page
footer.OnPageRendering = placement => placement.DocumentPageNumber != 3;
```

### Code Sample - Add HTML with Page Numbers in Header and Footer

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfHeadersAndFootersController : Controller
    {
        IWebHostEnvironment m_hostingEnvironment;
        public PdfHeadersAndFootersController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public ActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(PdfHeadersAndFootersViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create an HTML to PDF converter object with default settings
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            bool headerEnabled = model.HeaderEnabled;
            if (headerEnabled)
            {
                // Set the header HTML from a URL or from an HTML string
                bool headerHtmlFromUrl = model.HeaderHtmlSource == "Url";
                if (headerHtmlFromUrl)
                {
                    string headerUrl = model.HeaderUrlTextBox;

                    htmlToPdfConverter.Document.PdfHtmlHeader.HtmlSourceUrl = headerUrl;
                }
                else
                {
                    string headerHtml = model.HeaderHtmlTextBox;
                    string headerHtmlBaseUrl = model.HeaderHtmlBaseUrlTextBox;

                    htmlToPdfConverter.Document.PdfHtmlHeader.Html = headerHtml;
                    htmlToPdfConverter.Document.PdfHtmlHeader.HtmlBaseUrl = headerHtmlBaseUrl;
                }

                // Enable automatic height adjustment based on header HTML content
                bool autoSizeHeaderContentHeight = model.AutoSizeHeaderContentHeight;
                htmlToPdfConverter.Document.PdfHtmlHeader.AutoSizeContentHeight = autoSizeHeaderContentHeight;

                // Set the minimum and maximum content height used when AutoSizeContentHeight is enabled
                htmlToPdfConverter.Document.PdfHtmlHeader.MinContentHeight = model.HeaderMinContentHeight;
                htmlToPdfConverter.Document.PdfHtmlHeader.MaxContentHeight = model.HeaderMaxContentHeight;

                // Set a fixed height for the header if AutoResizeHeight is disabled
                if (model.HeaderHeight.HasValue)
                {
                    int headerHeight = model.HeaderHeight.Value;
                    htmlToPdfConverter.Document.PdfHtmlHeader.Height = headerHeight;
                }

                // If AutoResizeHeight is enabled and both Height and FitHeight are set,
                // the content may be scaled down to fit the specified height
                bool fitHeaderHeight = model.FitHeaderHeight;
                htmlToPdfConverter.Document.PdfHtmlHeader.FitHeight = fitHeaderHeight;

                // Enable automatic top margin adjustment in the PDF based on the header
                bool autoResizeTopMargin = model.AutoResizeTopMargin;
                htmlToPdfConverter.Document.PdfHtmlHeader.AutoResizePdfMargins = autoResizeTopMargin;

                // Set header visibility on specific PDF pages: first page, odd-numbered pages and even-numbered pages
                htmlToPdfConverter.Document.PdfHtmlHeader.ShowInFirstPage = model.ShowHeaderInFirstPage;
                htmlToPdfConverter.Document.PdfHtmlHeader.ShowInOddPages = model.ShowHeaderInOddPages;
                htmlToPdfConverter.Document.PdfHtmlHeader.ShowInEvenPages = model.ShowHeaderInEvenPages;

                // Reserve space for the header on all pages, regardless of visibility
                // If false, the document will be rendered using print styles instead of screen styles
                htmlToPdfConverter.Document.PdfHtmlHeader.ReserveSpaceAlways = model.ReserveHeaderSpace;

                // Optimize the header rendering time by providing a hint if the HTML template contains variables such as { page_number} or { total_pages}
                htmlToPdfConverter.Document.PdfHtmlHeader.SkipVariablesParsing = model.SkipHeaderVariablesParsing;

                // Optionally set additional time to wait for the asynchronous header HTML content before rendering
                if (model.HeaderConversionDelay.HasValue)
                    htmlToPdfConverter.Document.PdfHtmlHeader.WaitBeforeConvert = model.HeaderConversionDelay.Value;
            }

            bool footerEnabled = model.FooterEnabled;
            if (footerEnabled)
            {
                // Set the footer HTML from a URL or from an HTML string
                bool footerHtmlFromUrl = model.FooterHtmlSource == "Url";
                if (footerHtmlFromUrl)
                {
                    string footerUrl = model.FooterUrlTextBox;

                    htmlToPdfConverter.Document.PdfHtmlFooter.HtmlSourceUrl = footerUrl;
                }
                else
                {
                    string footerHtml = model.FooterHtmlTextBox;
                    string footerHtmlBaseUrl = model.FooterHtmlBaseUrlTextBox;

                    htmlToPdfConverter.Document.PdfHtmlFooter.Html = footerHtml;
                    htmlToPdfConverter.Document.PdfHtmlFooter.HtmlBaseUrl = footerHtmlBaseUrl;
                }

                // Enable automatic height adjustment based on footer HTML content
                bool autoSizeFooterContentHeight = model.AutoSizeFooterContentHeight;
                htmlToPdfConverter.Document.PdfHtmlFooter.AutoSizeContentHeight = autoSizeFooterContentHeight;

                // Set the minimum and maximum content height used when AutoSizeContentHeight is enabled
                htmlToPdfConverter.Document.PdfHtmlFooter.MinContentHeight = model.FooterMinContentHeight;
                htmlToPdfConverter.Document.PdfHtmlFooter.MaxContentHeight = model.FooterMaxContentHeight;

                // Set a fixed height for the footer if AutoResizeHeight is disabled
                if (model.FooterHeight.HasValue)
                {
                    int footerHeight = model.FooterHeight.Value;
                    htmlToPdfConverter.Document.PdfHtmlFooter.Height = footerHeight;
                }

                // If AutoResizeHeight is enabled and both Height and FitHeight are set,
                // the content may be scaled down to fit the specified height
                bool fitFooterHeight = model.FitFooterHeight;
                htmlToPdfConverter.Document.PdfHtmlFooter.FitHeight = fitFooterHeight;

                // Enable automatic bottom margin adjustment in the PDF based on the footer
                bool autoResizeBottomMargin = model.AutoResizeBottomMargin;
                htmlToPdfConverter.Document.PdfHtmlFooter.AutoResizePdfMargins = autoResizeBottomMargin;

                // Set footer visibility on specific PDF pages: first page, odd-numbered pages and even-numbered pages
                htmlToPdfConverter.Document.PdfHtmlFooter.ShowInFirstPage = model.ShowFooterInFirstPage;
                htmlToPdfConverter.Document.PdfHtmlFooter.ShowInOddPages = model.ShowFooterInOddPages;
                htmlToPdfConverter.Document.PdfHtmlFooter.ShowInEvenPages = model.ShowFooterInEvenPages;

                // Reserve space for the footer on all pages, regardless of visibility
                // If false, the document will be rendered using print styles instead of screen styles
                htmlToPdfConverter.Document.PdfHtmlFooter.ReserveSpaceAlways = model.ReserveFooterSpace;

                // Optimize the footer rendering time by providing a hint if the HTML template contains variables such as { page_number} or { total_pages}
                htmlToPdfConverter.Document.PdfHtmlFooter.SkipVariablesParsing = model.SkipFooterVariablesParsing;

                // Optionally set additional time to wait for the asynchronous footer HTML content before rendering
                if (model.FooterConversionDelay.HasValue)
                    htmlToPdfConverter.Document.PdfHtmlFooter.WaitBeforeConvert = model.FooterConversionDelay.Value;
            }

            // The page numbering options apply to the header and to the footer
            PdfHtmlTemplate[] templates = { htmlToPdfConverter.Document.PdfHtmlHeader, htmlToPdfConverter.Document.PdfHtmlFooter };
            foreach (PdfHtmlTemplate template in templates)
            {
                // Offsets added to the page number and to the total number of pages written in place of the
                // {page_number} and {total_pages} placeholders
                template.PageNumberOffset = model.PageNumberOffset;
                template.TotalPagesOffset = model.TotalPagesOffset;

                // A zoom applied to the font of the page number placeholders, from 0.1 to 2
                template.PageCounterFontScale = model.PageCounterFontScale;

                if (model.UsePageNumbersFont)
                {
                    // The font of the text written in place of the placeholders; the bold, italic and bold italic
                    // variants can be given separately and default to this font
                    template.PageNumbersFont = PdfFontManager.CreateBaseFont(Path.Combine(m_hostingEnvironment.ContentRootPath,
                        "wwwroot", "DemoFiles", "Fonts", "DejaVuSerif.ttf"));
                }

                // The template is rendered only in the pages generated from HTML or in all the pages of the document,
                // including the table of contents and the PDF documents inserted before and after the HTML content
                template.ShowOnlyInHtmlToPdfPages = model.ShowOnlyInHtmlToPdfPages;

                // The pages inserted before and after the HTML content are counted in the page numbers
                template.CountStartPages = model.CountStartPages;
                template.CountEndPages = model.CountEndPages;
                template.CountTocPages = model.CountTocPages;

                if (model.SkipPagesWithCallback)
                {
                    // The callback decides for each page if the template is rendered; it receives the placement of the
                    // template in the page. The template is skipped in the third page here
                    template.OnPageRendering = placement => placement.DocumentPageNumber != 3;
                }
            }

            if (model.AddStartAndEndPdf)
            {
                // PDF documents inserted before and after the HTML content
                string pdfFilesPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot", "DemoFiles", "Pdf");
                htmlToPdfConverter.Document.AddStartPdf(Path.Combine(pdfFilesPath, "Letterhead.pdf"));
                htmlToPdfConverter.Document.AddEndPdf(Path.Combine(pdfFilesPath, "Letterhead.pdf"));
            }

            if (model.AddTableOfContents)
            {
                // A table of contents inserted before the HTML content
                htmlToPdfConverter.Document.GenerateTableOfContents = true;
            }

            // Convert the HTML page to a PDF document in a memory buffer
            byte[] outPdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(model.Url);

            // Send the PDF file to browser
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "HTML_in_Footer_Footer.pdf";

            return fileResult;
        }

        private PdfHeadersAndFootersViewModel SetViewModel()
        {
            var model = new PdfHeadersAndFootersViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "PdfHeadersAndFooters".Length);

            model.HeaderHtmlTextBox = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Header_HTML.html"));
            model.FooterHtmlTextBox = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Footer_HTML.html"));
            model.HeaderHtmlBaseUrlTextBox = rootUrl + "DemoFiles/Html/";
            model.HeaderUrlTextBox = rootUrl + "DemoFiles/Html/Header_HTML.html";
            model.FooterHtmlBaseUrlTextBox = rootUrl + "DemoFiles/Html/";
            model.FooterUrlTextBox = rootUrl + "DemoFiles/Html/Footer_HTML.html";

            return model;
        }
    }
}
```

### Header HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>Header HTML with Page Numbers</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<body style="font-family: Verdana, sans-serif; font-size: 16px">
    <table style="width: 100%">
        <tr>
            <td style=" font-size:18px; font-weight: bold; color: navy">Header HTML with Page Numbers</td>
            <td rowspan="2">
                <a href="http://www.hiqpdf.com">
                    <img style="float: right; height: 50px" src="Images/HiQPdfLogo.jpg" />
                </a>
            </td>
            <td rowspan="2" style="width: 5px"></td>
        </tr>
        <tr>
            <td>
                <span style="font-size: 16px">Page <span style="color:blue">{page_number}</span> of <span style="color:green">{total_pages}</span> pages</span>
            </td>
        </tr>
    </table>
</body>
</html>
```

### Footer HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>Footer HTML with Page Numbers</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<body style="font-family: Verdana, sans-serif; font-size: 16px">
    <table style="width: 100%">
        <tr>
            <td style=" font-size:18px; font-weight: bold; color: navy">Footer HTML with Page Numbers</td>
            <td rowspan="2">
                <a href="http://www.hiqpdf.com">
                    <img style="float: right; height: 50px" src="Images/HiQPdfLogo.jpg" />
                </a>
            </td>
            <td rowspan="2" style="width: 5px"></td>
        </tr>
        <tr>
            <td>
                <span style="font-size: 16px">Page <span style="color:blue">{page_number}</span> of <span style="color:green">{total_pages}</span> pages</span>
            </td>
        </tr>
    </table>
</body>
</html>
```

## Add HTML in Header and Footer Using Browser Mode

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-header-footer-browser-mode.htm

### Code Sample - Add HTML in Header and Footer Using Browser Mode

```csharp
using System.IO;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Hosting;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfHeadersAndFootersBrowserModeController : Controller
    {
        IWebHostEnvironment m_hostingEnvironment;
        public PdfHeadersAndFootersBrowserModeController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        // GET: PdfHeadersAndFooters
        public ActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(PdfHeadersAndFootersBrowserModeViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // create the HTML to PDF converter
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            // enable the header and footer display in the generated PDF document
            htmlToPdfConverter.Document.DisplayHeaderFooter = model.DisplayHeaderFooter;

            if (htmlToPdfConverter.Document.DisplayHeaderFooter)
            {
                if (model.HeaderEnabled)
                {
                    // create space for header content
                    if (model.HeaderHeight.HasValue)
                        htmlToPdfConverter.Document.Margins.Top = model.HeaderHeight.Value;

                    // set header template
                    string headerTemplateHtml = model.HeaderHtml;
                    htmlToPdfConverter.Document.HeaderTemplate = headerTemplateHtml;
                }

                if (model.FooterEnabled)
                {
                    // create space for the footer content
                    if (model.FooterHeight.HasValue)
                        htmlToPdfConverter.Document.Margins.Bottom = model.FooterHeight.Value;

                    string footerTemplateHtml = model.FooterHtml;
                    htmlToPdfConverter.Document.FooterTemplate = footerTemplateHtml;
                }
            }

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(model.Url);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "PdfHeadersAndFooters.pdf";

            return fileResult;
        }

        private PdfHeadersAndFootersBrowserModeViewModel SetViewModel()
        {
            var model = new PdfHeadersAndFootersBrowserModeViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");
            model.HeaderHtml = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/HeaderTemplate.html"));
            model.FooterHtml = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/FooterTemplate.html"));

            return model;
        }
    }
}
```

### Header HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>Header HTML Template</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<body style="font-family: Verdana, sans-serif; font-size: 14px">
    <table style="width: 100%">
        <tr>
            <td style=" font-size:16px; font-weight: bold; color: navy">Header HTML with Page Numbers</td>
            <td rowspan="2">
                <a href="http://www.hiqpdf.com">
                    <img style="float: right; height: 40px" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGQAAABkCAYAAABw4pVUAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAA9lpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuMC1jMDYxIDY0LjE0MDk0OSwgMjAxMC8xMi8wNy0xMDo1NzowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wUmlnaHRzPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvcmlnaHRzLyIgeG1sbnM6eG1wTU09Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9tbS8iIHhtbG5zOnN0UmVmPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvc1R5cGUvUmVzb3VyY2VSZWYjIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtcFJpZ2h0czpNYXJrZWQ9IkZhbHNlIiB4bXBNTTpPcmlnaW5hbERvY3VtZW50SUQ9ImFkb2JlOmRvY2lkOnBob3Rvc2hvcDo5ZDVmYWVjNy0yNzhlLTExZDgtODNjZS1kYTFkYzFmMGFlNTQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6NzBENzYwQjIxQ0E0MTFFMUI1MUJCQTc5RkJCM0VGNTYiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6NzBENzYwQjExQ0E0MTFFMUI1MUJCQTc5RkJCM0VGNTYiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENTNS4xIFdpbmRvd3MiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDpBOUU0QzY2NjJBMDNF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" />
                </a>
            </td>
            <td rowspan="2" style="width: 5px"></td>
        </tr>
        <tr>
            <td>
                <span style="font-size: 14px">Page <span style="color:blue" class="pageNumber"></span> of <span style="color:green" class="totalPages"></span> pages</span>
            </td>
        </tr>
    </table>
</body>
</html>
```

### Footer HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>Footer HTML Template</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<body style="font-family: Verdana, sans-serif; font-size: 14px">
    <table style="width: 100%">
        <tr>
            <td style=" font-size:16px; font-weight: bold; color: navy"><span class="url"></span></td>
            <td rowspan="2">
                <a href="http://www.hiqpdf.com">
                    <img style="float: right; height: 40px" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGQAAABkCAYAAABw4pVUAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAA9lpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuMC1jMDYxIDY0LjE0MDk0OSwgMjAxMC8xMi8wNy0xMDo1NzowMSAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wUmlnaHRzPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvcmlnaHRzLyIgeG1sbnM6eG1wTU09Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9tbS8iIHhtbG5zOnN0UmVmPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvc1R5cGUvUmVzb3VyY2VSZWYjIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtcFJpZ2h0czpNYXJrZWQ9IkZhbHNlIiB4bXBNTTpPcmlnaW5hbERvY3VtZW50SUQ9ImFkb2JlOmRvY2lkOnBob3Rvc2hvcDo5ZDVmYWVjNy0yNzhlLTExZDgtODNjZS1kYTFkYzFmMGFlNTQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6NzBENzYwQjIxQ0E0MTFFMUI1MUJCQTc5RkJCM0VGNTYiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6NzBENzYwQjExQ0E0MTFFMUI1MUJCQTc5RkJCM0VGNTYiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENTNS4xIFdpbmRvd3MiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDpBOUU0QzY2NjJBMDNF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" />
                </a>
            </td>
            <td rowspan="2" style="width: 5px"></td>
        </tr>
        <tr>
            <td>
                <span style="font-size: 14px">Page <span style="color:blue" class="pageNumber"></span> of <span style="color:green" class="totalPages"></span> pages</span>
            </td>
        </tr>
    </table>
</body>
</html>
```

## Add Header and Footer to PDF from Multiple HTML

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-header-footer-merge-pdf.htm

### Code Sample - Add Header and Footer to PDF from Multiple HTML

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;
using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfHeadersAndFootersMergeHtmlController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;

        public PdfHeadersAndFootersMergeHtmlController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult MergePdf(PdfHeadersAndFootersMergeViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // The PDF document that receives the HTML documents. The top and bottom margins reserve the space of the
            // header and of the footer on every page
            int topMargin = model.HeaderEnabled ? model.HeaderHeight : 0;
            int bottomMargin = model.FooterEnabled ? model.FooterHeight : 0;
            PdfDocumentCreateSettings pdfCreateSettings = new PdfDocumentCreateSettings()
            {
                PageSize = PdfPageSize.A4,
                PageOrientation = PdfPageOrientation.Portrait,
                Margins = new PdfMargins(0, 0, topMargin, bottomMargin)
            };

            using PdfDocument pdfDocument = new PdfDocument(pdfCreateSettings);

            // The header and the footer are HTML templates of the document, drawn on every page of it when it is saved,
            // with the page numbers of the whole document
            int pageWidth = pdfDocument.PageSize.Width;

            PdfHtmlTemplate headerTemplate = null;
            PdfHtmlTemplate footerTemplate = null;

            if (model.HeaderEnabled)
            {
                headerTemplate = model.HeaderHtmlSource == "Url"
                    ? pdfDocument.AddHtmlTemplate(0, 0, pageWidth, model.HeaderHeight, model.HeaderUrlTextBox)
                    : pdfDocument.AddHtmlTemplate(0, 0, pageWidth, model.HeaderHeight, model.HeaderHtmlTextBox, model.HeaderHtmlBaseUrlTextBox);
                headerTemplate.VerticalAlign = PdfTemplateVerticalAlign.Top;
                SetTemplateOptions(headerTemplate, model.FitHeaderHeight, model.HeaderZoom, model.SkipHeaderVariablesParsing, model.HeaderConversionDelay,
                    model.ShowHeaderInFirstPage, model.ShowHeaderInOddPages, model.ShowHeaderInEvenPages);
            }

            if (model.FooterEnabled)
            {
                footerTemplate = model.FooterHtmlSource == "Url"
                    ? pdfDocument.AddHtmlTemplate(0, 0, pageWidth, model.FooterHeight, model.FooterUrlTextBox)
                    : pdfDocument.AddHtmlTemplate(0, 0, pageWidth, model.FooterHeight, model.FooterHtmlTextBox, model.FooterHtmlBaseUrlTextBox);
                footerTemplate.VerticalAlign = PdfTemplateVerticalAlign.Bottom;
                SetTemplateOptions(footerTemplate, model.FitFooterHeight, model.FooterZoom, model.SkipFooterVariablesParsing, model.FooterConversionDelay,
                    model.ShowFooterInFirstPage, model.ShowFooterInOddPages, model.ShowFooterInEvenPages);
            }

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

                // The HTML document starts at the current position and continues on as many new pages as it needs,
                // inside the margins of the document, below the header and above the footer
                PdfHtmlElement htmlElement = new PdfHtmlElement(urlsToConvert[i]);
                htmlElement.Y = crtYPos;

                // Render the HTML document in the PDF document
                PdfHtmlRenderInfo renderInfo = pdfDocument.AddHtml(htmlElement);

                if (i == 0 && model.TemplateZoomFromDocuments)
                {
                    // The header and the footer are drawn at the zoom of the HTML documents, available after the first
                    // document was rendered, so the fonts have the same sizes in the templates and in the documents
                    double documentsZoom = Math.Max(10, Math.Min(200, htmlElement.Converter.ConversionInfo.PrintZoom));
                    if (headerTemplate != null)
                        headerTemplate.Zoom = documentsZoom;
                    if (footerTemplate != null)
                        footerTemplate.Zoom = documentsZoom;
                }

                // The next HTML document starts below the rendered content of the last page
                crtYPos = renderInfo.LastPageRectangle.Bounds.Bottom;
            }

            // Save the PDF document in a memory buffer. The header and the footer are rendered now, with the final page numbers
            byte[] outPdfBuffer = pdfDocument.Save();

            // Send the PDF file to browser
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "Header_Footer_on_PDF_from_Multiple_HTML.pdf";
            return fileResult;
        }

        private void SetTemplateOptions(PdfHtmlTemplate template, bool fitHeight, double zoom, bool skipVariablesParsing, int? conversionDelay,
            bool showInFirstPage, bool showInOddPages, bool showInEvenPages)
        {
            // The content keeps its own height up to the height of the template; when it is taller it is scaled down
            // to fit the template if FitHeight is true, or cut at the height of the template otherwise
            template.AutoSizeContentHeight = true;
            template.FitHeight = fitHeight;
            if (!fitHeight)
                template.MaxContentHeight = template.Height;

            // The zoom at which the template HTML is laid out and drawn, at the same template width; replaced by the zoom
            // of the HTML documents when TemplateZoomFromDocuments is set
            template.Zoom = zoom;

            // Set the template visibility on specific PDF pages: first page, odd-numbered pages and even-numbered pages
            template.ShowInFirstPage = showInFirstPage;
            template.ShowInOddPages = showInOddPages;
            template.ShowInEvenPages = showInEvenPages;

            // Optimize the template rendering time by providing a hint if the HTML template contains variables such as {page_number} or {total_pages}
            template.SkipVariablesParsing = skipVariablesParsing;

            // Optionally set additional time to wait for the asynchronous template HTML content before rendering
            if (conversionDelay.HasValue)
                template.WaitBeforeConvert = conversionDelay.Value;
        }

        private PdfHeadersAndFootersMergeViewModel SetViewModel()
        {
            var model = new PdfHeadersAndFootersMergeViewModel();

            var contentRootPath = System.IO.Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();
            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "PdfHeadersAndFootersMergeHtml".Length);

            model.HeaderHtmlTextBox = System.IO.File.ReadAllText(System.IO.Path.Combine(contentRootPath, "DemoFiles/Html/Header_HTML.html"));
            model.FooterHtmlTextBox = System.IO.File.ReadAllText(System.IO.Path.Combine(contentRootPath, "DemoFiles/Html/Footer_HTML.html"));
            model.HeaderHtmlBaseUrlTextBox = rootUrl + "DemoFiles/Html/";
            model.HeaderUrlTextBox = rootUrl + "DemoFiles/Html/Header_HTML.html";
            model.FooterHtmlBaseUrlTextBox = rootUrl + "DemoFiles/Html/";
            model.FooterUrlTextBox = rootUrl + "DemoFiles/Html/Footer_HTML.html";

            return model;
        }
    }
}
```

### Header HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>Header HTML with Page Numbers</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<body style="font-family: Verdana, sans-serif; font-size: 16px">
    <table style="width: 100%">
        <tr>
            <td style=" font-size:18px; font-weight: bold; color: navy">Header HTML with Page Numbers</td>
            <td rowspan="2">
                <a href="http://www.hiqpdf.com">
                    <img style="float: right; height: 50px" src="Images/HiQPdfLogo.jpg" />
                </a>
            </td>
            <td rowspan="2" style="width: 5px"></td>
        </tr>
        <tr>
            <td>
                <span style="font-size: 16px">Page <span style="color:blue">{page_number}</span> of <span style="color:green">{total_pages}</span> pages</span>
            </td>
        </tr>
    </table>
</body>
</html>
```

### Footer HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>Footer HTML with Page Numbers</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<body style="font-family: Verdana, sans-serif; font-size: 16px">
    <table style="width: 100%">
        <tr>
            <td style=" font-size:18px; font-weight: bold; color: navy">Footer HTML with Page Numbers</td>
            <td rowspan="2">
                <a href="http://www.hiqpdf.com">
                    <img style="float: right; height: 50px" src="Images/HiQPdfLogo.jpg" />
                </a>
            </td>
            <td rowspan="2" style="width: 5px"></td>
        </tr>
        <tr>
            <td>
                <span style="font-size: 16px">Page <span style="color:blue">{page_number}</span> of <span style="color:green">{total_pages}</span> pages</span>
            </td>
        </tr>
    </table>
</body>
</html>
```

## Add HTML Stamp with Page Numbering to Generated PDF

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/stamp-with-html-generated-pdf.htm

### Add HTML Stamp with Page Numbering to Generated PDF

```html
<!-- Use background-color: rgba(r, g, b, a) to apply background opacity (a = 0 transparent, 1 opaque) -->
<body style="background-color: rgba(255, 255, 255, 0.75)">
```

### Stamps under the Content and the Rendering Callback

```csharp
stamp.RenderUnderContent = true;

// The stamp is skipped in the second page
stamp.OnPageRendering = placement => placement.DocumentPageNumber != 2;
```

### Code Sample - Add HTML Stamp with Page Numbers to PDF Generated from HTML

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class StampWithHtmlGeneratedPdfController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public StampWithHtmlGeneratedPdfController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(StampWithHtmlGeneratedPdfViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create an HTML to PDF converter object with default settings
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            bool stampEnabled = model.StampEnabled;
            if (stampEnabled)
            {
                PdfHtmlTemplate stamp = null;

                // Get stamp width
                int stampWidth = model.StampWidth;

                // Get stamp height
                int stampHeight = model.StampHeight.HasValue ? model.StampHeight.Value : 0;

                // Get stamp top left corner X and Y position
                int x = model.StampXPosition;
                int y = model.StampYPosition;

                // Get horizontal alignment, which takes precedence over the X coordinate when specified
                PdfTemplateHorizontalAlign horizontalAlign = model.HorizontalAlign;

                // Get vertical alignment, which takes precedence over the Y coordinate when specified
                PdfTemplateVerticalAlign verticalAlign = model.VerticalAlign;

                // Set the stamp HTML from a URL or from an HTML string
                bool stampHtmlFromUrl = model.StampHtmlSource == "Url";
                if (stampHtmlFromUrl)
                {
                    string stampUrl = model.StampUrl;

                    if (stampHeight > 0)
                    {
                        // The stamp has a specified height
                        stamp = htmlToPdfConverter.Document.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                            horizontalAlign, verticalAlign, stampUrl);
                    }
                    else
                    {
                        // The stamp size is automatically determined from the HTML content when AutoSizeContentHeight is true
                        stamp = htmlToPdfConverter.Document.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                           horizontalAlign, verticalAlign, stampUrl);
                    }
                }
                else
                {
                    string stampHtml = model.StampHtml;
                    string stampHtmlBaseUrl = model.StampHtmlBaseUrl;

                    if (stampHeight > 0)
                    {
                        // The stamp has a specified height
                        stamp = htmlToPdfConverter.Document.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                            horizontalAlign, verticalAlign, stampHtml, stampHtmlBaseUrl);
                    }
                    else
                    {
                        // The stamp size is automatically determined from the HTML content when AutoSizeContentHeight is true
                        stamp = htmlToPdfConverter.Document.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                            horizontalAlign, verticalAlign, stampHtml, stampHtmlBaseUrl);
                    }
                }

                // Set stamp rotation degrees. Positive values rotate counter-clockwise
                stamp.RotationDegrees = model.RotationDirection == RotationDirection.CounterClockwise
                        ? model.RotationDegrees
                        : -model.RotationDegrees;

                // Set stamp rotation pivot
                stamp.RotationPivot = model.RotationPivot;

                // If AutoSizeContentHeight is true, the Height property is positive and FitHeight is true,
                // the content may be scaled down to fit the specified height
                bool fitStampHeight = model.FitStampHeight;
                stamp.FitHeight = fitStampHeight;

                // Set the auto resize stamp option to allow the stamp height adjust based on HTML content
                bool autoSizeStampContentHeight = model.AutoSizeStampContentHeight;
                stamp.AutoSizeContentHeight = autoSizeStampContentHeight;

                // Set Min and Max content height used when the AutoSizeContentHeight property is true
                stamp.MinContentHeight = model.StampMinContentHeight;
                stamp.MaxContentHeight = model.StampMaxContentHeight;

                // The zoom at which the stamp HTML is laid out and drawn, at the same stamp width
                stamp.Zoom = model.StampZoom;

                // Set stamp visibility in PDF for the first page, odd pages and even pages
                stamp.ShowInFirstPage = model.ShowStampInFirstPage;
                stamp.ShowInOddPages = model.ShowStampInOddPages;
                stamp.ShowInEvenPages = model.ShowStampInEvenPages;

                // The stamp is drawn under the existing content of the page, as a watermark, or over it
                stamp.RenderUnderContent = model.RenderUnderContent;

                if (model.SkipPagesWithCallback)
                {
                    // The callback decides for each page if the stamp is rendered, after the first, odd and even page
                    // conditions; it receives the placement of the stamp in the page. The second page is skipped here
                    stamp.OnPageRendering = placement => placement.DocumentPageNumber != 2;
                }

                // Sets the opacity for the entire stamp content, including text.
                // To apply opacity only to the background, use the alpha channel
                // in the CSS background-color property of the body element,
                // e.g., background-color: rgba(255, 255, 255, 0.75);
                int opacity = model.StampOpacity;
                stamp.Opacity = ((float)opacity) / 100;

                // Optimize the stamp rendering time by providing a hint if the HTML template contains variables such as { page_number} or { total_pages}
                stamp.SkipVariablesParsing = model.SkipVariablesParsing;

                // Optionally set additional time to wait for the asynchronous stamp HTML content before rendering
                if (model.WaitBeforeConvert > 0)
                    stamp.WaitBeforeConvert = model.WaitBeforeConvert;
            }

            // Convert the HTML page to a PDF document in a memory buffer
            byte[] outPdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(model.Url);

            // Send the PDF file to browser
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "StampWithHtmlGeneratedPdf.pdf";

            return fileResult;
        }

        private PdfTemplateHorizontalAlign SelectedHorizontalAlign(string selectedValue)
        {
            switch (selectedValue)
            {
                case "None":
                    return PdfTemplateHorizontalAlign.None;
                case "Left":
                    return PdfTemplateHorizontalAlign.Left;
                case "Center":
                    return PdfTemplateHorizontalAlign.Center;
                case "Right":
                    return PdfTemplateHorizontalAlign.Right;
                default:
                    return PdfTemplateHorizontalAlign.None;
            }
        }

        private PdfTemplateVerticalAlign SelectedVerticalAlign(string selectedValue)
        {
            switch (selectedValue)
            {
                case "None":
                    return PdfTemplateVerticalAlign.None;
                case "Top":
                    return PdfTemplateVerticalAlign.Top;
                case "Center":
                    return PdfTemplateVerticalAlign.Center;
                case "Bottom":
                    return PdfTemplateVerticalAlign.Bottom;
                default:
                    return PdfTemplateVerticalAlign.None;
            }
        }

        private StampWithHtmlGeneratedPdfViewModel SetViewModel()
        {
            var model = new StampWithHtmlGeneratedPdfViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "StampWithHtmlGeneratedPdf".Length);

            model.StampHtml = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Stamp_HTML.html"));
            model.StampHtmlBaseUrl = rootUrl + "DemoFiles/Html/";
            model.StampUrl = rootUrl + "DemoFiles/Html/Stamp_HTML.html";

            return model;
        }
    }
}
```

### Stamp HTML Template

```html
<!DOCTYPE html>
<html>
<head>
    <title>HTML Stamp with Page Numbers</title>
    <link href="styles/webfonts.css" type="text/css" rel="stylesheet">
</head>
<!-- Use background-color: rgba(r, g, b, a) to apply background opacity (a = 0 transparent, 1 opaque) -->
<body style="background-color: rgba(255, 255, 255, 0.9); font-family: Verdana, sans-serif; font-size: 16px; margin: 5px">
    <table style="width: 100%; border: 3px solid royalblue">
        <tr>
            <td>
                <a href="http://www.hiqpdf.com">
                    <img alt="Logo Image" src="Images/HiQPdfLogo.png" />
                </a>
            </td>
            <td>
                <table>
                    <tr>
                        <td style="font-size: 24px; font-weight: bold; color: #BE1200">
                            HTML Stamp with Page Numbers
                        </td>
                    </tr>
                    <tr>
                        <td>
                            <span style="font-size: 16px">Page <span style="color:blue">{page_number}</span> of <span style="color:green">{total_pages}</span> pages</span>
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
    </table>
</body>
</html>
```

## Add HTML Stamp with Page Numbering to Existing PDF

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/stamp-with-html-existing-pdf.htm

### Add HTML Stamp with Page Numbering to Existing PDF

```html
<!-- Use background-color: rgba(r, g, b, a) to apply background opacity (a = 0 transparent, 1 opaque) -->
<body style="background-color: rgba(255, 255, 255, 0.75)">
```

### Stamps under the Content and the Rendering Callback

```csharp
stamp.RenderUnderContent = true;

// The stamp is skipped in the second page
stamp.OnPageRendering = placement => placement.DocumentPageNumber != 2;
```

### Code Sample - Add HTML Stamp with Page Numbers to an Existing PDF

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class StampWithHtmlExistingPdfController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public StampWithHtmlExistingPdfController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> StampPdf(StampWithHtmlExistingPdfViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            byte[] inputPdfBytes = null;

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
            }

            // Open the PDF in editor
            string password = string.IsNullOrEmpty(model.OwnerPassword) ? model.UserPassword : model.OwnerPassword;
            using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, password);

            bool stampEnabled = model.StampEnabled;
            if (stampEnabled)
            {
                PdfHtmlTemplate stamp = null;

                // Get stamp width
                int stampWidth = model.StampWidth;

                // Get stamp height
                int stampHeight = model.StampHeight.HasValue ? model.StampHeight.Value : 0;

                // Get stamp top left corner X and Y position
                int x = model.StampXPosition;
                int y = model.StampYPosition;

                // Get horizontal alignment, which takes precedence over the X coordinate when specified
                PdfTemplateHorizontalAlign horizontalAlign = model.HorizontalAlign;

                // Get vertical alignment, which takes precedence over the Y coordinate when specified
                PdfTemplateVerticalAlign verticalAlign = model.VerticalAlign;

                // Set the stamp HTML from an URL or from a HTML string
                bool stampHtmlFromUrl = model.StampHtmlSource == "Url";
                if (stampHtmlFromUrl)
                {
                    string stampUrl = model.StampUrl;

                    if (stampHeight > 0)
                    {
                        // The stamp has a specified height
                        stamp = pdfEditor.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                            horizontalAlign, verticalAlign, stampUrl);
                    }
                    else
                    {
                        // The stamp size is automatically determined from the HTML content when AutoSizeContentHeight is true
                        stamp = pdfEditor.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                           horizontalAlign, verticalAlign, stampUrl);
                    }
                }
                else
                {
                    string stampHtml = model.StampHtml;
                    string stampHtmlBaseUrl = model.StampHtmlBaseUrl;

                    if (stampHeight > 0)
                    {
                        // The stamp has a specified height
                        stamp = pdfEditor.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                            horizontalAlign, verticalAlign, stampHtml, stampHtmlBaseUrl);
                    }
                    else
                    {
                        // The stamp size is automatically determined from the HTML content when AutoSizeContentHeight is true
                        stamp = pdfEditor.AddHtmlTemplate(x, y, stampWidth, stampHeight,
                            horizontalAlign, verticalAlign, stampHtml, stampHtmlBaseUrl);
                    }
                }

                // Set stamp rotation degrees. Positive values rotate counter-clockwise
                stamp.RotationDegrees = model.RotationDirection == RotationDirection.CounterClockwise
                        ? model.RotationDegrees
                        : -model.RotationDegrees;

                // Set stamp rotation pivot
                stamp.RotationPivot = model.RotationPivot;

                // If AutoSizeContentHeight is true, the Height property is positive and FitHeight is true,
                // the content may be scaled down to fit the specified height
                bool fitStampHeight = model.FitStampHeight;
                stamp.FitHeight = fitStampHeight;

                // Set the auto resize stamp option to allow the stamp height adjust based on HTML content
                bool autoSizeStampContentHeight = model.AutoSizeStampContentHeight;
                stamp.AutoSizeContentHeight = autoSizeStampContentHeight;

                // Set Min and Max content height used when the AutoSizeContentHeight property is true
                stamp.MinContentHeight = model.StampMinContentHeight;
                stamp.MaxContentHeight = model.StampMaxContentHeight;

                // The zoom at which the stamp HTML is laid out and drawn, at the same stamp width
                stamp.Zoom = model.StampZoom;

                // Set stamp visibility in PDF for the first page, odd pages and even pages
                stamp.ShowInFirstPage = model.ShowStampInFirstPage;
                stamp.ShowInOddPages = model.ShowStampInOddPages;
                stamp.ShowInEvenPages = model.ShowStampInEvenPages;

                // The stamp is drawn under the existing content of the page, as a watermark, or over it
                stamp.RenderUnderContent = model.RenderUnderContent;

                if (model.SkipPagesWithCallback)
                {
                    // The callback decides for each page if the stamp is rendered, after the first, odd and even page
                    // conditions; it receives the placement of the stamp in the page. The second page is skipped here
                    stamp.OnPageRendering = placement => placement.DocumentPageNumber != 2;
                }

                // Sets the opacity for the entire stamp content, including text.
                // To apply opacity only to the background, use the alpha channel
                // in the CSS background-color property of the body element,
                // e.g., background-color: rgba(255, 255, 255, 0.75);
                int opacity = model.StampOpacity;
                stamp.Opacity = ((float)opacity) / 100;

                // Optimize the stamp rendering time by providing a hint if the HTML template contains variables such as { page_number} or { total_pages}
                stamp.SkipVariablesParsing = model.SkipVariablesParsing;

                // Optionally set additional time to wait for the asynchronous stamp HTML content before rendering
                if (model.WaitBeforeConvert > 0)
                    stamp.WaitBeforeConvert = model.WaitBeforeConvert;
            }

            // Stamp the PDF and save the resulted PDF document in a memory buffer
            byte[] outPdfBuffer = pdfEditor.Save();

            // Send the PDF file to browser
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "StampWithHtmlExistingPdf.pdf";

            return fileResult;
        }

        private PdfTemplateHorizontalAlign SelectedHorizontalAlign(string selectedValue)
        {
            switch (selectedValue)
            {
                case "None":
                    return PdfTemplateHorizontalAlign.None;
                case "Left":
                    return PdfTemplateHorizontalAlign.Left;
                case "Center":
                    return PdfTemplateHorizontalAlign.Center;
                case "Right":
                    return PdfTemplateHorizontalAlign.Right;
                default:
                    return PdfTemplateHorizontalAlign.None;
            }
        }

        private PdfTemplateVerticalAlign SelectedVerticalAlign(string selectedValue)
        {
            switch (selectedValue)
            {
                case "None":
                    return PdfTemplateVerticalAlign.None;
                case "Top":
                    return PdfTemplateVerticalAlign.Top;
                case "Center":
                    return PdfTemplateVerticalAlign.Center;
                case "Bottom":
                    return PdfTemplateVerticalAlign.Bottom;
                default:
                    return PdfTemplateVerticalAlign.None;
            }
        }

        private StampWithHtmlExistingPdfViewModel SetViewModel()
        {
            var model = new StampWithHtmlExistingPdfViewModel();

            var contentRootPath = Path.Combine(m_hostingEnvironment.ContentRootPath, "wwwroot");

            HttpRequest request = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = request.Scheme;
            uriBuilder.Host = request.Host.Host;
            if (request.Host.Port != null)
                uriBuilder.Port = (int)request.Host.Port;
            uriBuilder.Path = request.PathBase.ToString() + request.Path.ToString();
            uriBuilder.Query = request.QueryString.ToString();

            string currentPageUrl = uriBuilder.Uri.AbsoluteUri;
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "StampWithHtmlExistingPdf".Length);

            model.StampHtml = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Stamp_HTML.html"));
            model.PdfFileUrl = rootUrl + "/DemoFiles/Pdf/PDF_Document.pdf";
            model.StampHtmlBaseUrl = rootUrl + "DemoFiles/Html/";
            model.StampUrl = rootUrl + "DemoFiles/Html/Stamp_HTML.html";

            return model;
        }
    }
}
```
