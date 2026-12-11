# HTML to image: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## HTML to Image Converter Overview

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-image-converter-overview.htm

### HTML to Image Demo Source Code

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class ConvertHtmlToImageController : Controller
    {
        // GET: ConvertHtmlToImage
        public ActionResult Index()
        {
            var model = new ConvertHtmlToImageViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToImage(ConvertHtmlToImageViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // create the HTML to Image converter
            HtmlToImage htmlToImageConverter = new HtmlToImage();

            // set browser width
            htmlToImageConverter.BrowserWidth = model.BrowserWidth;

            // set browser height if specified, otherwise use the default
            if (model.BrowserHeight.HasValue)
                htmlToImageConverter.BrowserHeight = model.BrowserHeight.Value;

            // enable the conversion of the entire page, not only the viewport defined by BrowserWidth and BrowserHeight
            htmlToImageConverter.ConvertEntirePage = model.ConvertEntirePage;

            // set the loading mode used to convert the entire page content
            htmlToImageConverter.ConvertEntirePageMode = model.ConvertEntirePageMode == "Browser" ?
                ConvertEntirePageMode.Browser : ConvertEntirePageMode.Custom;

            // optionally auto resize HTML viewer height at the HTML content size determined after the initial loading
            htmlToImageConverter.AutoResizeBrowserHeight = model.AutoResizeViewerHeight;

            // set wait time before starting conversion
            htmlToImageConverter.WaitBeforeConvert = model.WaitTime;

            // set HTML Load timeout
            htmlToImageConverter.HtmlLoadedTimeout = model.LoadHtmlTimeout;

            // set the resolution of the image in dots per inch; 96 gives one pixel per CSS pixel
            // and a larger value gives a sharper image of the same layout
            htmlToImageConverter.Resolution = model.Resolution;

            // the image buffer in the selected image format
            byte[] imageBuffer = null;
            ImageType imageType = GetSelectedImageFormat(model.ImageFormat);

            if (model.UrlOrHtmlCode == "ConvertUrl")
            {
                // convert URL
                string url = model.Url;

                imageBuffer = htmlToImageConverter.ConvertUrlToMemory(url, imageType);
            }
            else
            {
                // convert HTML code
                string htmlCode = model.HtmlCode;
                string baseUrl = model.BaseUrl;

                imageBuffer = htmlToImageConverter.ConvertHtmlToMemory(htmlCode, baseUrl, imageType);
            }

            // inform the browser about the binary data format
            string imageFileExtension = GetImageFileExtension(imageType);
            string imageFileName = string.Format("HtmlToImage.{0}", imageFileExtension);

            string mimeType = GetImageMimeType(imageType);
            FileResult fileResult = new FileContentResult(imageBuffer, "image/" + mimeType);
            fileResult.FileDownloadName = imageFileName;

            return fileResult;
        }

        private string GetImageMimeType(ImageType imageType)
        {
            switch (imageType)
            {
                case ImageType.Png:
                    return "png";
                case ImageType.Jpeg:
                    return "jpeg";
                case ImageType.Webp:
                    return "webp";
                default:
                    return "png";
            }
        }

        private string GetImageFileExtension(ImageType imageType)
        {
            switch (imageType)
            {
                case ImageType.Png:
                    return "png";
                case ImageType.Jpeg:
                    return "jpg";
                case ImageType.Webp:
                    return "webp";
                default:
                    return "png";
            }
        }

        private ImageType GetSelectedImageFormat(string imageFormat)
        {
            switch (imageFormat)
            {
                case "PNG":
                    return ImageType.Png;
                case "JPG":
                    return ImageType.Jpeg;
                case "WEBP":
                    return ImageType.Webp;
                default:
                    return ImageType.Png;
            }
        }
    }
}
```

## Select HTML Elements to Convert to Image

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-convert-to-image.htm

### Code Sample - Select HTML Elements to Convert to Image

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
    public class SelectHtmlElementsToConvertToImageController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public SelectHtmlElementsToConvertToImageController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public ActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertHtmlToImage(SelectHtmlElementsToConvertToImageViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create a HTML to Image converter object with default settings
            HtmlToImage htmlToImageConverter = new HtmlToImage();

            bool enableElementsSelector = model.EnableElementsSelector;
            if (enableElementsSelector)
            {
                // The CSS selector used to identify the elements to include in the image
                htmlToImageConverter.ConvertedElementsSelector = model.ConvertedElementsSelector;

                // Specify whether elements that are not matched by ConvertedElementsSelector
                // should be completely removed from the layout rather than just hidden
                htmlToImageConverter.RemoveUnselectedElements = model.RemoveUnselectedElements;

                // Allow image to auto-resize at minimum height
                htmlToImageConverter.BrowserHeight = 1;
            }

            byte[] outImageBuffer = null;

            if (model.HtmlPageSource == "Html")
            {
                string htmlWithForm = model.HtmlString;
                string baseUrl = model.BaseUrl;

                // Convert a HTML string to a PNG image
                outImageBuffer = htmlToImageConverter.ConvertHtmlToMemory(htmlWithForm, baseUrl, ImageType.Png);
            }
            else
            {
                string url = model.Url;

                // Convert the HTML page to a PNG image
                outImageBuffer = htmlToImageConverter.ConvertUrlToMemory(url, ImageType.Png);
            }

            // Send the image file to browser
            FileResult fileResult = new FileContentResult(outImageBuffer, "image/png");
            fileResult.FileDownloadName = "SelectHtmlElementsToConvertToImage.png";

            return fileResult;
        }

        private SelectHtmlElementsToConvertToImageViewModel SetViewModel()
        {
            var model = new SelectHtmlElementsToConvertToImageViewModel();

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
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "SelectHtmlElementsToConvertToImage".Length);

            model.HtmlString = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Partially_Converted.html"));
            model.BaseUrl = rootUrl + "DemoFiles/Html/";
            model.Url = rootUrl + "DemoFiles/Html/Partially_Converted.html";

            return model;
        }
    }
}
```

## Select HTML Elements to Exclude from Image

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/select-html-elements-to-exclude-from-image.htm

### Code Sample - Select HTML Elements to Exclude from Image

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
    public class SelectHtmlElementsToExcludeFromImageController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public SelectHtmlElementsToExcludeFromImageController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public ActionResult Index()
        {
            var model = SetViewModel();

            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertHtmlToImage(SelectHtmlElementsToExcludeFromImageViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // Create a HTML to Image converter object with default settings
            HtmlToImage htmlToImageConverter = new HtmlToImage();

            bool enableExcludedElementsSelector = model.EnableExcludedElementsSelector;
            if (enableExcludedElementsSelector)
            {
                // The CSS selector used to identify the elements to exclude from conversion to image
                htmlToImageConverter.ExcludedElementsSelector = model.ExcludedElementsSelector;

                // Specify whether elements that are not matched by ExcludedElementsSelector
                // should be completely removed from the layout rather than just hidden
                htmlToImageConverter.RemoveExcludedElements = model.RemoveExcludedElements;
            }

            byte[] outImageBuffer = null;

            if (model.HtmlPageSource == "Html")
            {
                string htmlWithForm = model.HtmlString;
                string baseUrl = model.BaseUrl;

                // Convert a HTML string to a PNG image
                outImageBuffer = htmlToImageConverter.ConvertHtmlToMemory(htmlWithForm, baseUrl, ImageType.Png);
            }
            else
            {
                string url = model.Url;

                // Convert the HTML page to a PNG image
                outImageBuffer = htmlToImageConverter.ConvertUrlToMemory(url, ImageType.Png);
            }

            // Send the image file to browser
            FileResult fileResult = new FileContentResult(outImageBuffer, "image/png");
            fileResult.FileDownloadName = "SelectHtmlElementsToExcludeFromImage.png";

            return fileResult;
        }

        private SelectHtmlElementsToExcludeFromImageViewModel SetViewModel()
        {
            var model = new SelectHtmlElementsToExcludeFromImageViewModel();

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
            string rootUrl = currentPageUrl.Substring(0, currentPageUrl.Length - "SelectHtmlElementsToExcludeFromImage".Length);

            model.HtmlString = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Excluded_Elements.html"));
            model.BaseUrl = rootUrl + "DemoFiles/Html/";
            model.Url = rootUrl + "DemoFiles/Html/Excluded_Elements.html";

            return model;
        }
    }
}
```
