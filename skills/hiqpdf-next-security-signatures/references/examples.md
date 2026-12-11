# Encryption, permissions and digital signatures: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## PDF Security Settings

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-security-settings.htm

### High Resolution Printing and Document Assembly

```csharp
htmlToPdfConverter.Document.Security.AllowHighResolutionPrinting = false;
htmlToPdfConverter.Document.Security.AllowAssembling = false;
```

### Demo Source Code

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class PdfSecuritySettingsController : Controller
    {
        // GET: PdfSecuritySettings
        public ActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(PdfSecuritySettingsViewModel model)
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

            // set encryption mode
            htmlToPdfConverter.Document.Security.EncryptionMode = GetSelectedEncryptionMode(model.EncryptionMode);
            // set encryption level
            htmlToPdfConverter.Document.Security.EncryptionLevel = GetSelectedEncryptionLevel(model.EncryptionLevel);

            // set open password
            htmlToPdfConverter.Document.Security.OpenPassword = model.OpenPassword;
            // set permissions password
            htmlToPdfConverter.Document.Security.PermissionsPassword = model.PermissionsPassword;

            // set PDF document permissions
            htmlToPdfConverter.Document.Security.AllowPrinting = model.AllowPrint;
            htmlToPdfConverter.Document.Security.AllowCopyContent = model.AllowCopy;
            htmlToPdfConverter.Document.Security.AllowEditContent = model.AllowEdit;
            htmlToPdfConverter.Document.Security.AllowEditAnnotations = model.AllowEditAnnotations;
            htmlToPdfConverter.Document.Security.AllowFormFilling = model.AllowFillForms;
            // Printing at high resolution can be denied while printing at low resolution stays allowed
            htmlToPdfConverter.Document.Security.AllowHighResolutionPrinting = model.AllowHighResolutionPrinting;
            // Inserting, rotating and deleting pages and creating bookmarks
            htmlToPdfConverter.Document.Security.AllowAssembling = model.AllowAssembling;

            // convert URL to a PDF memory buffer
            string url = model.Url;

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(url);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "PdfSecuritySettings.pdf";

            return fileResult;
        }

        private PdfEncryptionMode GetSelectedEncryptionMode(string encryptionMode)
        {
            switch (encryptionMode)
            {
                case "RC4":
                    return PdfEncryptionMode.RC4;
                case "AES":
                    return PdfEncryptionMode.AES;
                default:
                    return PdfEncryptionMode.RC4;
            }
        }

        private PdfEncryptionLevel GetSelectedEncryptionLevel(string encryptionLevel)
        {
            switch (encryptionLevel)
            {
                case "Low":
                    return PdfEncryptionLevel.Low;
                case "High":
                    return PdfEncryptionLevel.High;
                case "Very High":
                    return PdfEncryptionLevel.VeryHigh;
                default:
                    return PdfEncryptionLevel.High;
            }
        }

        private PdfSecuritySettingsViewModel SetViewModel()
        {
            var model = new PdfSecuritySettingsViewModel();
            return model;
        }
    }
}
```

## PDF Digital Signatures

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-digital-signatures.htm

### Digest Algorithm, Timestamp Credentials and Trusted Certificates

```csharp
digitalSignature.DigestAlgorithm = PdfSignatureDigestAlgorithm.Sha384;
digitalSignature.TimestampServerUrl = "http://timestamp.example.com";
digitalSignature.TimestampServerUsername = "user";
digitalSignature.TimestampServerPassword = "password";
digitalSignature.TrustedCaCertificates = new[] { caCertificate.RawData };
```

### PDF Digital Signature Demo Source Code

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Security.Cryptography;
using System.Security.Cryptography.X509Certificates;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Hosting;
using HiQPdf_Next_AspNetDemo.Models;

using HiQPdf.Next;

namespace HiQPdf_Next_AspNetDemo.Controllers
{
    public class DigitalSignaturesController : Controller
    {
        IWebHostEnvironment m_hostingEnvironment;
        public DigitalSignaturesController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        // GET: DigitalSignatures
        public ActionResult Index()
        {
            var model = new DigitalSignaturesViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult CreatePdf(DigitalSignaturesViewModel model)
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

            string certificateFilePath = m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/Pfx/hiqpdf.pfx";

            if (model.KeySource == "Certificate")
            {
                // An X509Certificate2 with access to its private key: a certificate from the Windows certificate
                // store, a smartcard or a USB token. The private key stays in its store and the certificate
                // chain is built from the system stores. The sample loads the PFX as a certificate object
                X509Certificate2 certificate = LoadCertificate(certificateFilePath, "hiqpdf");
                htmlToPdfConverter.Document.DigitalSignature = new PdfDigitalSignature(certificate);
            }
            else if (model.KeySource == "External")
            {
                // External signing: the library prepares the signature and asks an IExternalDigitalSignature
                // implementation for the signature value, so the private key can stay in a hardware security
                // module or a cloud key service. The signer certificate chain is given separately.
                // This sample implementation signs with the key of the PFX certificate to show the interface
                X509Certificate2 certificate = LoadCertificate(certificateFilePath, "hiqpdf");
                htmlToPdfConverter.Document.DigitalSignature = new PdfDigitalSignature(new CertificateKeySignature(certificate), new[] { certificate.RawData });
            }
            else
            {
                htmlToPdfConverter.Document.DigitalSignature = new PdfDigitalSignature(certificateFilePath, "hiqpdf");
            }

            // optionally set digital signature field name
            htmlToPdfConverter.Document.DigitalSignature.FieldName = "HiQPdf Signature Field";

            // set digital signature information
            htmlToPdfConverter.Document.DigitalSignature.Reason = model.SignatureReason;
            htmlToPdfConverter.Document.DigitalSignature.Location = model.SignatureLocation;
            htmlToPdfConverter.Document.DigitalSignature.ContactInfo = model.SignatureContact;

            // The PAdES signature level. Auto produces PAdES B-T when a timestamp server is set and
            // PAdES B-B otherwise
            htmlToPdfConverter.Document.DigitalSignature.Profile = model.Profile;

            // An approval signature by default; a certification signature declares the
            // changes the document accepts after signing: none, form filling and signing, or also annotations
            htmlToPdfConverter.Document.DigitalSignature.CertificationLevel = model.CertificationLevel;

            // The digest algorithm of the signature
            htmlToPdfConverter.Document.DigitalSignature.DigestAlgorithm = model.DigestAlgorithm;

            // The timestamp server, for example http://timestamp.digicert.com, with the credentials of a server
            // that requires basic authentication
            if (!string.IsNullOrWhiteSpace(model.TimestampServerUrl))
            {
                htmlToPdfConverter.Document.DigitalSignature.TimestampServerUrl = model.TimestampServerUrl.Trim();
                if (!string.IsNullOrEmpty(model.TimestampServerUsername))
                {
                    htmlToPdfConverter.Document.DigitalSignature.TimestampServerUsername = model.TimestampServerUsername;
                    htmlToPdfConverter.Document.DigitalSignature.TimestampServerPassword = model.TimestampServerPassword;
                }
            }

            if (model.TrustPfxCertificate)
            {
                // Additional trusted certificate authority certificates complete the chain of a certificate whose
                // issuers are not in the certificate stores and the chains embedded by the long term profiles.
                // The self-signed sample certificate is given here as its own authority
                X509Certificate2 trustedCertificate = LoadCertificate(certificateFilePath, "hiqpdf");
                htmlToPdfConverter.Document.DigitalSignature.TrustedCaCertificates = new[] { trustedCertificate.RawData };
            }

            // enable or disable digital signature appearance in PDF page
            htmlToPdfConverter.Document.DigitalSignature.AppearanceEnabled = model.EnableAppearance;

            if (htmlToPdfConverter.Document.DigitalSignature.AppearanceEnabled)
            {
                // set digital signature appearance position in PDF document
                if (model.DisplayOnLastPage)
                {
                    // display the appearance at the bottom of the last page
                    htmlToPdfConverter.Document.DigitalSignature.Appearance.DisplayOnLastPage = true;
                    htmlToPdfConverter.Document.DigitalSignature.Appearance.BoundingRectangle =
                            new PdfRectangleF(0, htmlToPdfConverter.Document.PageSize.Height - 50, 200, 50);

                    // optionally set PDF document top margin to make the appearance more visible
                    htmlToPdfConverter.Document.Margins.Bottom = 50;
                }
                else
                {
                    // display the appearance on first page
                    htmlToPdfConverter.Document.DigitalSignature.Appearance.PageNumber = 1;
                    htmlToPdfConverter.Document.DigitalSignature.Appearance.BoundingRectangle = new PdfRectangleF(0, 0, 200, 50);

                    // optionally set PDF document top margin to make the appearance more visible
                    htmlToPdfConverter.Document.Margins.Top = 50;
                }

                // set a custom text for signature appearance
                // set the appearance text to null or empty string to display the signature information
                if (model.DisplayText)
                    htmlToPdfConverter.Document.DigitalSignature.Appearance.Text = model.SignatureText;

                // set an image for signature appearance
                if (model.DisplayImage)
                {
                    string imageFilePath = m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/Images/HiQPdfBanner.png";
                    // The image fills the appearance rectangle or keeps its aspect ratio inside it
                    htmlToPdfConverter.Document.DigitalSignature.Appearance.SetImage(imageFilePath, model.KeepImageAspect);
                }
            }

            // convert URL to a PDF memory buffer
            string url = model.Url;

            byte[] pdfBuffer = htmlToPdfConverter.ConvertUrlToMemory(url);

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "PdfDigitalSignature.pdf";

            return fileResult;
        }

        // Loads the sample PFX as a certificate object. On Windows the private key goes to the machine key
        // store, which needs no user profile, so the code runs in IIS application pools and in Azure App Service;
        // macOS does not support in-memory keys and uses its default key storage
        private static X509Certificate2 LoadCertificate(string certificateFilePath, string password)
        {
            X509KeyStorageFlags keyStorageFlags = OperatingSystem.IsWindows() ? X509KeyStorageFlags.MachineKeySet :
                OperatingSystem.IsMacOS() ? X509KeyStorageFlags.DefaultKeySet : X509KeyStorageFlags.EphemeralKeySet;
#if NET9_0_OR_GREATER
            return X509CertificateLoader.LoadPkcs12FromFile(certificateFilePath, password, keyStorageFlags);
#else
            return new X509Certificate2(certificateFilePath, password, keyStorageFlags);
#endif
        }
    }

    // Sample IExternalDigitalSignature implementation: produces the RSA signature value with the
    // private key of an X509Certificate2. A production implementation forwards the message to the device or
    // service that holds the key and returns the signature value it produces
    public class CertificateKeySignature : IExternalDigitalSignature
    {
        private readonly X509Certificate2 m_certificate;

        public CertificateKeySignature(X509Certificate2 certificate)
        {
            m_certificate = certificate;
        }

        public string GetSignatureAlgorithmName()
        {
            return "RSA";
        }

        public byte[] Sign(byte[] message)
        {
            using (RSA rsa = m_certificate.GetRSAPrivateKey())
            {
                return rsa.SignData(message, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
            }
        }
    }
}
```

## Digitally Sign Existing PDF

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/sign-existing-pdf.htm

### Digest Algorithm, Timestamp Credentials and Trusted Certificates

```csharp
digitalSignature.DigestAlgorithm = PdfSignatureDigestAlgorithm.Sha384;
digitalSignature.TimestampServerUrl = "http://timestamp.example.com";
digitalSignature.TimestampServerUsername = "user";
digitalSignature.TimestampServerPassword = "password";
digitalSignature.TrustedCaCertificates = new[] { caCertificate.RawData };
```

### Long Term Validation

```csharp
PdfLongTermValidationOptions ltvOptions = new PdfLongTermValidationOptions();
ltvOptions.TimestampServerUrl = "http://timestamp.example.com";
pdfEditor.AddLongTermValidation(ltvOptions);
byte[] outPdfBuffer = pdfEditor.Save();
```

### Code Sample - Digitally Sign Existing PDF

```csharp
using System.Security.Cryptography.X509Certificates;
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
    public class SignExistingPdfController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;

        public SignExistingPdfController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public async Task<IActionResult> EditPdf(SignExistingPdfViewModel model)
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

            string certificateFilePath = m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/Pfx/hiqpdf.pfx";

            // The digital signature added to the loaded document when it is saved
            PdfDigitalSignature digitalSignature = new PdfDigitalSignature(certificateFilePath, "hiqpdf");
            digitalSignature.Reason = model.SignatureReason;
            digitalSignature.Location = model.SignatureLocation;
            digitalSignature.ContactInfo = model.SignatureContact;

            // The PAdES signature level. Auto produces PAdES B-T when a timestamp server is set and
            // PAdES B-B otherwise
            digitalSignature.Profile = model.Profile;

            // A certification signature must be the first signature of the document, so it
            // applies to documents that are not signed yet
            digitalSignature.CertificationLevel = model.CertificationLevel;

            // The digest algorithm of the signature
            digitalSignature.DigestAlgorithm = model.DigestAlgorithm;

            // The timestamp server, for example http://timestamp.digicert.com, with the credentials of a server
            // that requires basic authentication
            if (!string.IsNullOrWhiteSpace(model.TimestampServerUrl))
            {
                digitalSignature.TimestampServerUrl = model.TimestampServerUrl.Trim();
                if (!string.IsNullOrEmpty(model.TimestampServerUsername))
                {
                    digitalSignature.TimestampServerUsername = model.TimestampServerUsername;
                    digitalSignature.TimestampServerPassword = model.TimestampServerPassword;
                }
            }

            if (model.TrustPfxCertificate)
            {
                // Additional trusted certificate authority certificates complete the chains embedded by the long term
                // profiles. The self-signed sample certificate is given here as its own authority
                digitalSignature.TrustedCaCertificates = new[] { LoadCertificate(certificateFilePath, "hiqpdf").RawData };
            }

            // When the document already has an empty signature field with this name, for example a form
            // prepared with a field for each signer, the signature is placed in that field, on its page and
            // in its rectangle; otherwise a new field with this name is created
            if (!string.IsNullOrWhiteSpace(model.SignatureFieldName))
                digitalSignature.FieldName = model.SignatureFieldName.Trim();

            // Open the loaded PDF for editing with the digital signature. A document that already
            // carries signatures is saved as an incremental update, so the existing signatures stay valid
            string password = string.IsNullOrEmpty(model.OwnerPassword) ? model.UserPassword : model.OwnerPassword;
            using PdfEditor pdfEditor = new PdfEditor(inputPdfBytes, password, digitalSignature);

            digitalSignature.AppearanceEnabled = model.EnableAppearance;
            if (digitalSignature.AppearanceEnabled)
            {
                // set the signature text in appearance or leave it null or empty to display the default signature information
                if (!string.IsNullOrEmpty(model.SignatureText))
                    digitalSignature.Appearance.Text = model.SignatureText;

                if (model.AddSignatureImage)
                {
                    // The image drawn in the appearance, filling its rectangle or keeping its aspect ratio inside it
                    string imageFilePath = m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/Images/HiQPdfBanner.png";
                    digitalSignature.Appearance.SetImage(imageFilePath, model.KeepImageAspect);
                }

                // Position of a new signature field: the bottom of the first page, to the right of the
                // signatures already there. An existing signature field keeps its own position
                PdfPageInfo pageInfo = pdfEditor.GetPdfPageInfo(1);
                int signatureCount = pdfEditor.SignatureInfo.SignatureCount;
                int x = 20 + 210 * (signatureCount % 2);
                digitalSignature.Appearance.PageNumber = 1;
                digitalSignature.Appearance.BoundingRectangle = new PdfRectangleF(x, pageInfo.MediaBox.Height - 70, 200, 50);
            }

            byte[] outPdfBuffer = pdfEditor.Save();
            FileResult fileResult = new FileContentResult(outPdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "SignExistingPdf.pdf";
            return fileResult;
        }

        private SignExistingPdfViewModel SetViewModel()
        {
            var model = new SignExistingPdfViewModel();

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
            string rootUrl = currentPageUrl.Substring(
                0, currentPageUrl.Length - "SignExistingPdf".Length);

            // The default input is a document that already carries a digital signature
            model.PdfFileUrl = rootUrl + "/DemoFiles/Pdf/Signed_Document.pdf";

            return model;
        }

        // Loads the sample PFX as a certificate object. On Windows the private key goes to the machine key
        // store, which needs no user profile, so the code runs in IIS application pools and in Azure App Service;
        // macOS does not support in-memory keys and uses its default key storage
        private static X509Certificate2 LoadCertificate(string certificateFilePath, string password)
        {
            X509KeyStorageFlags keyStorageFlags = OperatingSystem.IsWindows() ? X509KeyStorageFlags.MachineKeySet :
                OperatingSystem.IsMacOS() ? X509KeyStorageFlags.DefaultKeySet : X509KeyStorageFlags.EphemeralKeySet;
#if NET9_0_OR_GREATER
            return X509CertificateLoader.LoadPkcs12FromFile(certificateFilePath, password, keyStorageFlags);
#else
            return new X509Certificate2(certificateFilePath, password, keyStorageFlags);
#endif
        }
    }
}
```

## Add Signature Fields from HTML Elements

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-signature-fields-from-html-elements.htm

### Code Sample - Add Signature Fields from HTML Elements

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
    public class SignatureFieldsFromHtmlController : Controller
    {
        private readonly IWebHostEnvironment m_hostingEnvironment;
        public SignatureFieldsFromHtmlController(IWebHostEnvironment hostingEnvironment)
        {
            m_hostingEnvironment = hostingEnvironment;
        }

        public IActionResult Index()
        {
            var model = SetViewModel();
            return View(model);
        }

        [HttpPost]
        public ActionResult ConvertToPdf(SignatureFieldsFromHtmlViewModel model)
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

            // The HTML elements that mark the place of the signature fields. Their position in the
            // PDF pages is available in HtmlElementsInfo after the conversion
            htmlToPdfConverter.HtmlElementsInfoSelector = model.SignatureFieldsSelector;

            // convert HTML code to a PDF memory buffer
            byte[] pdfBuffer = htmlToPdfConverter.ConvertHtmlToMemory(model.HtmlCode, model.BaseUrl);

            if (htmlToPdfConverter.HtmlElementsInfo == null || htmlToPdfConverter.HtmlElementsInfo.Elements.Count == 0)
                throw new Exception("No HTML element matches the selector " + model.SignatureFieldsSelector);

            // Add an empty signature field where each placeholder was rendered
            string firstFieldName = null;
            using (PdfEditor pdfEditor = new PdfEditor(pdfBuffer))
            {
                int fieldIndex = 1;
                foreach (HtmlElementInfo element in htmlToPdfConverter.HtmlElementsInfo.Elements)
                {
                    // The id of the placeholder is the name of the field. A digital signature with this
                    // field name is placed in the field
                    string fieldName = !string.IsNullOrEmpty(element.Id) ? element.Id : "Signature" + fieldIndex;
                    fieldIndex++;
                    if (firstFieldName == null)
                        firstFieldName = fieldName;

                    // The page and the rectangle where the placeholder was rendered
                    PdfRenderedRectangle renderedRectangle = element.RenderedRectangles[0];

                    pdfEditor.AddSignatureField(new PdfSignatureField(fieldName, renderedRectangle.PageNumber, renderedRectangle.Bounds));
                }

                pdfBuffer = pdfEditor.Save();
            }

            // Sign the first field. The other fields stay empty, each waiting for its signer; the
            // Digitally Sign Existing PDF demo signs them by field name
            if (model.SignFirstField)
            {
                string certificateFilePath = m_hostingEnvironment.ContentRootPath + "/wwwroot" + "/DemoFiles/Pfx/hiqpdf.pfx";

                PdfDigitalSignature digitalSignature = new PdfDigitalSignature(certificateFilePath, "hiqpdf");
                digitalSignature.FieldName = firstFieldName;
                digitalSignature.Reason = "Approved";
                digitalSignature.Location = "HiQPdf Office Computer";
                digitalSignature.ContactInfo = "Contact HiQPdf Software";

                using PdfEditor signingEditor = new PdfEditor(pdfBuffer, null, digitalSignature);

                // The appearance fills the rectangle of the field
                digitalSignature.AppearanceEnabled = true;
                digitalSignature.Appearance.Text = "Approved by HiQPdf Software";

                pdfBuffer = signingEditor.Save();
            }

            FileResult fileResult = new FileContentResult(pdfBuffer, "application/pdf");
            fileResult.FileDownloadName = "SignatureFieldsFromHtml.pdf";

            return fileResult;
        }

        private SignatureFieldsFromHtmlViewModel SetViewModel()
        {
            var model = new SignatureFieldsFromHtmlViewModel();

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
            string rootUrl = currentPageUrl.Substring(
                0, currentPageUrl.Length - "SignatureFieldsFromHtml".Length);

            model.HtmlCode = System.IO.File.ReadAllText(Path.Combine(contentRootPath, "DemoFiles/Html/Signature_Fields.html"));
            model.BaseUrl = rootUrl + "DemoFiles/Html/";

            return model;
        }
    }
}
```
