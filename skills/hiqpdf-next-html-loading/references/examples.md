# Loading the HTML page: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Authentication Handling

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/authentication-handling.htm

### Code Sample - Explicitly Set the Authentication Options

```csharp
// Create the HTML to PDF converter
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();
// Set authentication options
htmlToPdfConverter.Authentication.Username = username;
htmlToPdfConverter.Authentication.Password = password;

// Create the HTML to Image converter
HtmlToImage htmlToImageConverter = new HtmlToImage();
// Set authentication options
htmlToImageConverter.Authentication.Username = username;
htmlToImageConverter.Authentication.Password = password;
```

### Code Sample - Explicitly Set the Forms Authentication Cookie

```csharp
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

// Add the authentication cookie to the request
htmlToPdfConverter.HttpCookies.Add(AuthCookieName, AuthCookieValue);

htmlToPdfConverter.ConvertUrlToMemory(urlToConvert);
```

## Set HTTP Request Cookies

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/custom-http-cookies.htm

### Set HTTP Request Cookies

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class CookiesController : Controller
    {
        public IActionResult Index()
        {
            var model = new CookiesViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(CookiesViewModel model)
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

            // Set HTTP request cookies
            // The caller must provide a valid cookie name and RFC 6265-encoded value

            if (!string.IsNullOrEmpty(model.Cookie1Name) && !string.IsNullOrEmpty(model.Cookie1Value))
                htmlToPdfConverter.HttpCookies.Add(model.Cookie1Name, model.Cookie1Value);

            if (!string.IsNullOrEmpty(model.Cookie2Name) && !string.IsNullOrEmpty(model.Cookie2Value))
                htmlToPdfConverter.HttpCookies.Add(model.Cookie2Name, model.Cookie2Value);

            if (!string.IsNullOrEmpty(model.Cookie3Name) && !string.IsNullOrEmpty(model.Cookie3Value))
                htmlToPdfConverter.HttpCookies.Add(model.Cookie3Name, model.Cookie3Value);

            if (!string.IsNullOrEmpty(model.Cookie4Name) && !string.IsNullOrEmpty(model.Cookie4Value))
                htmlToPdfConverter.HttpCookies.Add(model.Cookie4Name, model.Cookie4Value);

            if (!string.IsNullOrEmpty(model.Cookie5Name) && !string.IsNullOrEmpty(model.Cookie5Value))
                htmlToPdfConverter.HttpCookies.Add(model.Cookie5Name, model.Cookie5Value);

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(model.Url);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "HTTP_Request_Cookies.pdf";

            return fileResult;
        }
    }
}
```

## Set HTTP Request Headers

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/custom-http-headers.htm

### Set HTTP Request Headers

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class HttpHeadersController : Controller
    {
        public IActionResult Index()
        {
            var model = new HttpHeadersViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(HttpHeadersViewModel model)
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

            // Set the repeat HTTP headers option to control the inclusion of headers
            // for each requested resource in the HTML document
            htmlToPdfConverter.RepeatHttpHeaders = model.RepeatHttpHeaders;

            // Set HTTP request headers
            // The caller must provide a valid HTTP header name and printable ASCII value

            if (!string.IsNullOrEmpty(model.Header1Name) && !string.IsNullOrEmpty(model.Header1Value))
                htmlToPdfConverter.HttpHeaders.Add(model.Header1Name, model.Header1Value);

            if (!string.IsNullOrEmpty(model.Header2Name) && !string.IsNullOrEmpty(model.Header2Value))
                htmlToPdfConverter.HttpHeaders.Add(model.Header2Name, model.Header2Value);

            if (!string.IsNullOrEmpty(model.Header3Name) && !string.IsNullOrEmpty(model.Header3Value))
                htmlToPdfConverter.HttpHeaders.Add(model.Header3Name, model.Header3Value);

            if (!string.IsNullOrEmpty(model.Header4Name) && !string.IsNullOrEmpty(model.Header4Value))
                htmlToPdfConverter.HttpHeaders.Add(model.Header4Name, model.Header4Value);

            if (!string.IsNullOrEmpty(model.Header5Name) && !string.IsNullOrEmpty(model.Header5Value))
                htmlToPdfConverter.HttpHeaders.Add(model.Header5Name, model.Header5Value);

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(model.Url);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "HTTP_Request_Headers.pdf";

            return fileResult;
        }
    }
}
```

## HTTP GET and POST Requests

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/http-get-and-post.htm

### HTTP GET and POST Requests

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class GetAndPostController : Controller
    {
        public IActionResult Index()
        {
            var model = new GetAndPostViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(GetAndPostViewModel model)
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

            // Set HTTP GET and POST parameters
            // The POST field names and values are automatically form-urlencoded by the converter
            // Set the EncodeHttpPostFields property to false if they are already encoded by the caller
            // The parameters transmitted in query string when using the GET method must be URL-encoded by the caller

            string param1Name = !string.IsNullOrEmpty(model.Param1Name) ? model.Param1Name : "param1";
            string param1Value = !string.IsNullOrEmpty(model.Param1Value) ? model.Param1Value : "Value1";

            string param2Name = !string.IsNullOrEmpty(model.Param2Name) ? model.Param2Name : "param2";
            string param2Value = !string.IsNullOrEmpty(model.Param2Value) ? model.Param2Value : "Value2";

            string param3Name = !string.IsNullOrEmpty(model.Param3Name) ? model.Param3Name : "param3";
            string param3Value = !string.IsNullOrEmpty(model.Param3Value) ? model.Param3Value : "Value3";

            string param4Name = !string.IsNullOrEmpty(model.Param4Name) ? model.Param4Name : "param4";
            string param4Value = !string.IsNullOrEmpty(model.Param4Value) ? model.Param4Value : "Value4";

            string param5Name = !string.IsNullOrEmpty(model.Param5Name) ? model.Param5Name : "param5";
            string param5Value = !string.IsNullOrEmpty(model.Param5Value) ? model.Param5Value : "Value5";

            string urlToConvert = model.Url;

            if (model.HttpMethod == "Post")
            {
                htmlToPdfConverter.HttpPostFields.Add(param1Name, param1Value);
                htmlToPdfConverter.HttpPostFields.Add(param2Name, param2Value);
                htmlToPdfConverter.HttpPostFields.Add(param3Name, param3Value);
                htmlToPdfConverter.HttpPostFields.Add(param4Name, param4Value);
                htmlToPdfConverter.HttpPostFields.Add(param5Name, param5Value);
            }
            else
            {
                Uri getMethodUri = new Uri(model.Url);

                string query = (getMethodUri.Query.Length > 0 ? "&" : "?") + String.Format("{0}={1}", param1Name, param1Value);
                query += String.Format("&{0}={1}", param2Name, param2Value);
                query += String.Format("&{0}={1}", param3Name, param3Value);
                query += String.Format("&{0}={1}", param4Name, param4Value);
                query += String.Format("&{0}={1}", param5Name, param5Value);

                urlToConvert = model.Url + query;
            }

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(urlToConvert);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "GET_And_POST_Request.pdf";

            return fileResult;
        }
    }
}
```

## Transfer HTML Form Values to Another Page

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/transfer-html-form-values.htm

### Convert Another HTML Page to PDF

```csharp
using System;
using System.IO;
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Mvc.ViewEngines;
using Microsoft.AspNetCore.Mvc.Rendering;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class ConvertAnotherViewController : Controller
    {
        private readonly ICompositeViewEngine m_viewEngine;

        public ConvertAnotherViewController(ICompositeViewEngine viewEngine)
        {
            m_viewEngine = viewEngine;
        }

        // GET: ConvertAnotherView
        public IActionResult Index()
        {
            var model = new ConvertAnotherViewViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(ConvertAnotherViewViewModel model)
        {
            if (!ModelState.IsValid)
            {
                var errorMessage = ModelStateHelper.GetModelErrors(ModelState);
                throw new ValidationException(errorMessage);
            }

            // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
            // Licensing.SerialNumber = "your-serial-number";

            // create a clean ViewDataDictionary containing only the model
            ViewDataDictionary viewData = new ViewDataDictionary(ViewData);
            viewData.Clear();
            viewData.Model = model;

            // render the AnotherView view into an HTML string
            StringWriter stringWriter = new StringWriter();
            ViewEngineResult viewResult = m_viewEngine.FindView(ControllerContext, "AnotherView", true);
            ViewContext viewContext = new ViewContext(
                    ControllerContext,
                    viewResult.View,
                    viewData,
                    TempData,
                    stringWriter,
                    new HtmlHelperOptions()
                    );

            Task renderTask = viewResult.View.RenderAsync(viewContext);
            renderTask.Wait();

            string htmlToConvert = stringWriter.ToString();

            // build base URL to resolve relative content
            HttpRequest httpRequest = ControllerContext.HttpContext.Request;
            UriBuilder uriBuilder = new UriBuilder();
            uriBuilder.Scheme = httpRequest.Scheme;
            uriBuilder.Host = httpRequest.Host.Host;
            if (httpRequest.Host.Port != null)
                uriBuilder.Port = (int)httpRequest.Host.Port;
            uriBuilder.Path = httpRequest.PathBase.ToString() + httpRequest.Path.ToString();
            uriBuilder.Query = httpRequest.QueryString.ToString();

            string thisViewUrl = uriBuilder.Uri.AbsoluteUri;
            string baseUrl = thisViewUrl.Substring(0, thisViewUrl.Length - "ConvertAnotherView/ConvertToPdf".Length);

            // instantiate the HiQPdf HTML to PDF converter
            HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

            // render the HTML code as PDF in memory
            byte[] pdfBuffer = htmlToPdfConverter.ConvertHtmlToMemory(htmlToConvert, baseUrl);

            // send the PDF document to browser
            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "ConvertAnotherViewToPdf.pdf";

            return fileResult;
        }
    }
}
```

## Convert HTML Documents with Web Fonts

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/web-fonts.htm

### HTML Document with Web Fonts

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>Web Fonts </title>
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="description" content="A web page built using CSS3 Fonts and WOFF for typography" />
    <link href="styles/style.css" rel="Stylesheet" type="text/css" />
    <style type="text/css">
        @font-face
        {
            font-family: FelbridgeOTSCondensed;
            src: url('fonts/FelbridgeOTS-Condensed.woff');
        }
        @font-face
        {
            font-family: ITCGrimshawHand;
            src: url('fonts/GrimshawHand.woff');
        }
        @font-face
        {
            font-family: FrutigerOTSRegular;
            src: url('fonts/FrutigerOTS.woff');
        }
        @font-face
        {
            font-family: FrutigerOTSBold;
            src: url('fonts/FrutigerOTS-Bold.woff');
        }
        @font-face
        {
            font-family: SyndorOTSCondensed;
            src: url('fonts/SyndorOTS-Condensed.woff');
        }
        @font-face
        {
            font-family: Whimsy;
            src: url('fonts/Whimsy.woff');
        }
        @font-face
        {
            font-family: Zoinks;
            src: url('fonts/Zoinks.woff');
        }
        @font-face
        {
            font-family: HandelGothicOTS;
            src: url('fonts/HandelGothicOTS.woff');
        }
        @font-face
        {
            font-family: AyitaPro;
            src: url('fonts/AyitaPro.woff');
        }
        @font-face
        {
            font-family: CelesteSmallSCRegular;
            src: url('fonts/CelesteSmallTextScWeb.woff');
        }
        p
        {
            margin: 0 0 1em 0;
        }
        #title
        {
            width: 700px;
            height: 1.2em;
            padding-top: 0.2em;
            margin: auto;
            margin-bottom: 0.1em;
            font: 30pt FelbridgeOTSCondensed, sans-serif;
            letter-spacing: 0.01em;
            text-align: center;
            color: white;
            background-color: rgb(152,155,177);
        }
        #title #and
        {
            font: 30pt ITCGrimshawHand;
            color: rgb(205,254,255);
        }
        #title-underline
        {
            width: 700px;
            margin: auto;
            height: 7px;
            background-color: rgb(101,1,101);
            margin-bottom: 24px;
        }
        .section
        {
            margin: auto;
            width: 700px;
            clear: both;
        }
        .section .section-margin
        {
            width: 185px;
            text-align: right;
        }
        .section .section-text
        {
            float: right;
            width: 500px;
            font: 11pt FrutigerOTSRegular, sans-serif;
            line-height: 14pt;
        }
        .section-text .pull-quote
        {
            font: bold 18pt AyitaPro, sans-serif;
            line-height: 21pt;
            color: rgb(51,1,101);
        }
        .section-text .leader
        {
            font: bold 11pt FrutigerOTSBold, sans-serif;
            line-height: 14pt;
        }
        #s-1 .section-margin
        {
            font: 29pt SyndorOTSCondensed, serif;
            line-height: 28pt;
            letter-spacing: 0.02em;
            color: rgb(101,1,101);
        }
        #s-2 .section-margin
        {
            font: 29pt Whimsy, serif;
            line-height: 28pt;
            letter-spacing: 0.04em;
            color: rgb(100,0,1);
        }
        #s-3 .section-margin
        {
            font: 29pt Zoinks, sans-serif;
            line-height: 28pt;
            letter-spacing: 0.07em;
            color: rgb(115,160,161);
        }
        #s-4 .section-margin
        {
            width: 175px;
            margin-left: 10px;
            font: bold 27pt HandelGothicOTS, sans-serif;
            line-height: 28pt;
            letter-spacing: 0.05em;
            color: rgb(255,153,100);
        }
        #fonts-used .section-text
        {
            margin-top: 1em;
            margin-bottom: 1em;
            font: 12pt CelesteSmallSCRegular, serif;
            line-height: 14pt;
        }
    </style>
</head>
<body id="demobody">
    <div id="fullbodywrap">
        <div id="ReturnAndShareControls">
        </div>
        <table width="100%" id="headertable" border="0" cellspacing="0" cellpadding="0">
            <tbody>
                <tr>
                    <td class="heading">
                        <h1 id="demobodyh1">
                            Web Fonts</h1>
                    </td>
                </tr>
            </tbody>
        </table>
        <div id="demointro">
            <p>
                The typography of this Web page is enabled by <a href="http://www.w3.org/TR/css3-fonts/"
                    target="_blank">CSS3 Fonts</a>’ <span class="code">@font-face</span> rule and
                a collection of WOFF fonts. The web fonts technology enables a web page to use true
                type fonts which are not installed on the local computer but served by the web server.
                The fonts and layout of this page will not look correct in browsers that do not
                support Web Open Font Format (WOFF) fonts.</p>
        </div>
        <div id="demoactions">
        </div>
        <div id="demoContentCenterer">
            <div id="demoContentWrapper">
                <div id="title">
                    Design Times <span id="and">&amp;</span> Archaeological Intelligencer</div>
                <div id="title-underline">
                </div>
                <div class="section" id="s-1">
                    <div class="section-text">
                        <p>
                            <span class="leader">(Lyons, France; 1 April 2010)</span> – Researchers from the
                            Institut internationale de l’identité romaine reported on Thursday that they had
                            discovered fragments of what might be the first graphic-design manual in history.<br />
                            <br />
                            According to Jean-Claude Garamond-Jannon, head of the research team that excavated
                            the find, it appears to be part of a manual for the presentation of the visual identity
                            of the Roman Empire, dating from the early 2nd century A.D., during the reign of
                            the emperor Trajan.</p>
                        <p class="pull-quote">
                            It appears to be part of a manual for the presentation of the visual identity of
                            the Roman Empire</p>
                        <p>
                            Although the unit system used is unclear, it appears that the Roman design administration
                            had a thoroughly worked-out system for the measurement of inscriptional letters,
                            which allowed them to cut inscriptions in matching lettering styles and in consistent
                            sizes throughout the extremely widespread area under Roman rule.</p>
                    </div>
                    <div class="section-margin">
                        IMPERIAL IDENTITY SYSTEM UNEARTHED</div>
                </div>
                <div class="section" id="s-2">
                    <div class="section-text">
                        <p>
                            “It was part of a visual identity that shouted ‘Rome!’,” said the Institut’s vice-director,
                            Robespierre Danton, waving his arms enthusiastically at the partially excavated
                            site. “They projected their power and their brand through a coordinated system of
                            graphics that was instantly recognizable anywhere in the Mediterranean world.” The
                            manual’s threadbare pages, according to Danton, specify exactly how the visual system
                            should be implemented, with hints (barely legible) of extreme penalties for misuse
                            of the empire’s intellectual property.</p>
                        <p class="pull-quote">
                            The manual’s threadbare pages…<br>
                            specify exactly how the visual system should be implemented</p>
                    </div>
                    <div class="section-margin">
                        ARMA VIRUMQUE CANO</div>
                </div>
                <div class="section" id="s-3">
                    <div class="section-text">
                        <p>
                            Although the fragments are in a poor state of preservation, one intriguing supplementary
                            find has excited the interest of Dr. Giambattista Farben, a color researcher with
                            the Institut. “This broken tablet, made of baked and polished tufa,” he says, “was
                            found in close proximity to the manual itself. The tablet shows traces of a pattern
                            of varying colors in lead-based paint and scratches that may be notations to identify
                            the different colors.” Dr. Farben was cautious, but he said that one theory of the
                            colored tablet was that it constituted a color chart for painters who would turn
                            the Romans’ marble walls into a panoply of colors. “It could be the earliest Pantone
                            matching system,” admitted Dr. Farben.</p>
                        <p class="pull-quote">
                            It could be the earliest Pantone matching system</p>
                    </div>
                    <div class="section-margin">
                        TANTAE MOLIS ERAT ROMANAM CONDERE GENTEM</div>
                </div>
                <div class="section" id="s-4">
                    <div class="section-text">
                        <p>
                            Scholars from the University of Northern California dispute the primacy of the Roman
                            identity system. Professor Chien Su-ma of UNC says that he has spent more than twenty
                            years cataloging a collection of inscribed tortoise shells found under a pile of
                            Han-dynasty tax receipts at Dunhuang, on the edge of the Taklamakan Desert, in China’s
                            Gansu province. “The Han Dynasty had a clearly defined visual identity,” claims
                            Prof. Chien, “and I believe these fragments, which were preserved at a major entrepot
                            and outpost of empire, are a key to the system in its earliest form. They certainly
                            predate this Western find by at least a century.”</p>
                    </div>
                    <div class="section-margin">
                        DCCLIII AB URBIS CONDITA</div>
                </div>
            </div>
        </div>
        <div id="demodetails">
            <p>
                <b>NOTE</b>: The fonts and layout of this page will not look correct in browsers
                that do not support Web Open Font Format (WOFF) fonts.</p>
        </div>
    </div>
</body>
</html>
```

## Convert HTML through a Proxy Server

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-html-through-proxy.htm

### Code Sample - Convert HTML through a Proxy Server

```csharp
using HiQPdf.Next;

public byte[] ConvertHtmlThroughProxy(string url, string proxyHostName, int proxyPortNumber,
    string proxyUsername, string proxyPassword, string[] excludedHosts)
{
    // Set the serial number received after purchase to use the library in licensed mode; leave it commented for demo mode
    // Licensing.SerialNumber = "your-serial-number";

    // Create an HTML to PDF converter object with default settings
    HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

    // The protocol of the proxy used to load the HTML page and its resources. With the None protocol
    // the network settings of the system are used, as when no proxy is configured
    htmlToPdfConverter.Proxy.Protocol = ProxyProtocol.Http;

    // The address of the proxy server
    htmlToPdfConverter.Proxy.Host = proxyHostName;
    htmlToPdfConverter.Proxy.Port = proxyPortNumber;

    // The credentials for a proxy which requires authentication
    if (!string.IsNullOrEmpty(proxyUsername))
    {
        htmlToPdfConverter.Proxy.Username = proxyUsername;
        htmlToPdfConverter.Proxy.Password = proxyPassword;
    }

    // The hosts accessed directly, without the proxy: host names, IP addresses, domains with
    // their subdomains (*.example.com) or CIDR ranges (10.0.0.0/8). The local machine is
    // always accessed directly
    if (excludedHosts != null)
        htmlToPdfConverter.Proxy.ExcludedHosts = excludedHosts;

    // The same proxy options are available in the HTML to image converter

    // Convert the HTML page to a PDF document in a memory buffer
    byte[] outPdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(url);

    return outPdfBuffer;
}
```
