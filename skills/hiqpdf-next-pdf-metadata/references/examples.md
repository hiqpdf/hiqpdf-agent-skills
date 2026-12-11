# Document info and viewer preferences: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## PDF Viewer Settings

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-viewer-settings.htm

### Window and Reading Options

```csharp
htmlToPdfConverter.Document.Viewer.CenterWindow = true;
htmlToPdfConverter.Document.Viewer.FitWindow = true;
htmlToPdfConverter.Document.Viewer.PageMode = PdfPageMode.FullScreen;
htmlToPdfConverter.Document.Viewer.ExitFullScreenPageMode = PdfFullScreenExitMode.Outlines;
htmlToPdfConverter.Document.Viewer.Direction = PdfReadingOrder.RightToLeft;
```

### Print Scaling

```csharp
htmlToPdfConverter.Document.Viewer.PrintScaling = PdfPrintScaling.None;
```

### PDF Viewer Settings Demo Source Code

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfViewerSettingsController : Controller
    {
        public IActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(PdfViewerSettingsViewModel model)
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

            // Set the PDF Viewer Preferences

            // Set page layout to continuous one column, single page, two column left, two column right
            htmlToPdfConverter.Document.Viewer.PageLayout = GetSelectedPageLayout(model.PageLayout);
            // Set page mode to default, display bookmarks, display thumbnails, display attachments
            htmlToPdfConverter.Document.Viewer.PageMode = GetSelectedPageMode(model.PageMode);

            // Hide the viewer menu
            htmlToPdfConverter.Document.Viewer.HideMenuBar = model.HideMenuBar;
            // Hide the viewer toolbar
            htmlToPdfConverter.Document.Viewer.HideToolbar = model.HideToolbar;
            // Hide scroll bars and navigation controls
            htmlToPdfConverter.Document.Viewer.HideWindowUI = model.HideWindowUI;

            // Display the document title in viewer title bar
            htmlToPdfConverter.Document.Viewer.DisplayDocTitle = model.DisplayDocTitle;

            // Center the viewer window on the screen and resize it to fit the first page
            htmlToPdfConverter.Document.Viewer.CenterWindow = model.CenterWindow;
            htmlToPdfConverter.Document.Viewer.FitWindow = model.FitWindow;

            // The panels displayed when the viewer leaves the full screen mode
            htmlToPdfConverter.Document.Viewer.ExitFullScreenPageMode = (PdfFullScreenExitMode)Enum.Parse(typeof(PdfFullScreenExitMode), model.ExitFullScreenPageMode);

            // The reading order of the pages, left to right or right to left
            htmlToPdfConverter.Document.Viewer.Direction = model.Direction == "RightToLeft" ? PdfReadingOrder.RightToLeft : PdfReadingOrder.LeftToRight;

            // The page scaling selected by default in the print dialog of the viewer. With None the pages are
            // printed at their actual size, as labels and forms printed on preprinted paper need
            htmlToPdfConverter.Document.Viewer.PrintScaling = model.PrintScaling == "None" ? PdfPrintScaling.None : PdfPrintScaling.AppDefault;

            // convert URL to a PDF memory buffer
            string url = model.Url;

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(url);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "PdfViewerSettings.pdf";

            return fileResult;
        }

        private PdfPageLayout GetSelectedPageLayout(string pageLayout)
        {
            switch (pageLayout)
            {
                case "Single Page":
                    return PdfPageLayout.SinglePage;
                case "One Column":
                    return PdfPageLayout.OneColumn;
                case "Two Column Left":
                    return PdfPageLayout.TwoColumnLeft;
                case "Two Column Right":
                    return PdfPageLayout.TwoColumnRight;
                default:
                    return PdfPageLayout.OneColumn;
            }
        }

        private PdfPageMode GetSelectedPageMode(string pageMode)
        {
            switch (pageMode)
            {
                case "Default":
                    return PdfPageMode.None;
                case "Outlines":
                    return PdfPageMode.Outlines;
                case "Thumbnails":
                    return PdfPageMode.Thumbnails;
                case "Full Screen":
                    return PdfPageMode.FullScreen;
                case "Optional Content":
                    return PdfPageMode.OptionalContent;
                case "Attachments":
                    return PdfPageMode.Attachments;
                default:
                    return PdfPageMode.None;
            }
        }

        private PdfViewerSettingsViewModel SetViewModel()
        {
            var model = new PdfViewerSettingsViewModel();
            return model;
        }
    }
}
```
