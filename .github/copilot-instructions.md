# GitHub Copilot instructions: HiQPdf Next

Instructions for AI coding agents (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI, Windsurf and others) that write or review code for **HiQPdf Next**, the PDF library for .NET from HiQPdf Software. HiQPdf Next is a .NET library: an application references a NuGet package and calls the classes of the `HiQPdf.Next` namespace.

## When this file applies
Use it for any of these tasks in a .NET project:

- HTML, Word, Excel, RTF or Markdown converted to PDF, and HTML converted to an image;
- HTML, Word, Excel, RTF or PDF converted to Markdown;
- PDF documents created from code, edited, merged, split, redacted, tagged, protected or signed;
- PDF forms, PDF/UA and PDF/A documents, electronic invoices;
- text and images read from PDF documents, PDF pages rendered as images;
- the deployment of such code on Windows, Linux, macOS, in containers and in cloud services;
- an application moved from **HiQPdf Classic** (the `HiQPdf` namespace) or from wkhtmltopdf to **HiQPdf Next**.

## Rules
1. Use only API members that this file or a `skills/*/SKILL.md` file names. Do not guess a member from its likely name. If the task needs a member that is not listed, say so and give the link of the documentation.
2. Never invent a serial number, a package version or a supported platform. Write package references without a version unless the user gives one.
3. The class names of HiQPdf Next are not those of similar libraries. The HTML to PDF converter is `HtmlToPdf`, its PDF options are in `Document`, and the conversion methods are `ConvertUrlToMemory`, `ConvertHtmlToMemory`, `ConvertUrlToFile` and `ConvertHtmlToFile`. Check a name in the skill before you write it.
4. Begin with the shortest correct program: `using HiQPdf.Next;`, one converter, one call, `File.WriteAllBytes`. Add an option only when the task asks for it.
5. The library runs on Windows, Linux and macOS. Do not write code or setup steps that work only on Windows, and reference the NuGet package of the platform where the application runs.
6. For a move from HiQPdf Classic read `skills/hiqpdf-classic-to-next-migration/SKILL.md` first. There are two paths. On the first the Classic code is kept and only the package changes, to `HiQPdf.Windows`, `HiQPdf.Linux` or `HiQPdf.MacOS`. On the second the code is ported to `HiQPdf.Next`: the serial number moves to the `Licensing` class, the page is sized with a layout method, and headers and footers become HTML.
7. When the user needs a complete program, point to https://github.com/hiqpdf/hiqpdf-next-samples. Do not write a long program from memory.


## Facts about HiQPdf Next

- **Library and platforms.** The namespace is `HiQPdf.Next`. The assemblies target .NET Standard 2.0 and are used from .NET 6 to .NET 11 and from .NET Framework 4.6.2 to 4.8.1. The platforms are Windows x64 and ARM64, Linux x64 and ARM64, and macOS on Apple Silicon. The HTML is rendered by a Chromium-based engine that is inside the NuGet package; no browser is installed separately.
- **Packages.** `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` contain all the components for one platform; `HiQPdf.Next.Windows.Arm64` and `HiQPdf.Next.Linux.Arm64` are the ARM64 variants. `HiQPdf.Next` references Windows x64 and Linux x64 together. A single component has its own packages with the same platform suffixes, for example `HiQPdf.Next.HtmlToPdf.Windows`, `HiQPdf.Next.WordToPdf.Linux`, `HiQPdf.Next.PdfProcessor.MacOS`, `HiQPdf.Next.Core.Windows`.
- **Serial number.** `Licensing.SerialNumber = "...";` is assigned once per process, before the first conversion. `Licensing` is a static class of `HiQPdf.Next`. Without a serial number the library runs in demo mode and adds an evaluation message to its output. The converters have no serial number property.
- **One converter, one conversion.** Create a `new HtmlToPdf()` for every conversion; the same rule holds for the Word, Excel, RTF, Markdown and image converters. Do not cache or share a converter. Every conversion method has an `...Async` variant. Errors are thrown as `PdfException` with a message that says what failed.
- **HTML to PDF calls.** `ConvertUrlToMemory(url)` and `ConvertHtmlToMemory(html, baseUrl)` return a byte array. `ConvertUrlToFile` and `ConvertHtmlToFile` write a file. The base URL resolves the relative addresses of images, styles and scripts in an HTML string.
- **Page layout.** By default the HTML is laid out in a browser window 1024 px wide and scaled to an A4 page. One layout method changes that: `FitBrowserWindowToPage(pageSize, orientation, windowWidth)` scales a web page to a standard page, `LayoutAtPageWidth(pageSize)` draws at 1:1 a document designed for the paper size, `PrintLikeChrome(pageSize)` reproduces Save as PDF of Chrome, `SinglePageOfWidth(widthPt, marginPt)` makes one page of a given width, for receipts, and `PageWidthFromBrowserWindow(windowWidth)` makes the page as wide as the window. `Document.PageSize`, `Document.PageOrientation` and `Document.Margins` (a `PdfMargins` object, values in points) hold the page settings. Details: `skills/hiqpdf-next-page-setup`.
- **Headers and footers.** `Document.PdfHtmlHeader` and `Document.PdfHtmlFooter` are `PdfHtmlHeaderFooter` objects: `Html` with `HtmlBaseUrl`, or `HtmlSourceUrl`; `Height` or `AutoSizeContentHeight`; `FitHeight`; `ShowInFirstPage`, `ShowInOddPages`, `ShowInEvenPages`; `ReserveSpaceAlways`; `AutoResizePdfMargins`; `PageNumberOffset`, `TotalPagesOffset`. The text `{page_number}` and `{total_pages}` in the HTML is replaced with the numbers.
- **Pages that load content with JavaScript.** `WaitBeforeConvert` is a wait in seconds after the page loads. `WaitForSelector` waits until an element matching a CSS selector exists. With `TriggerMode = ConversionTriggerMode.Manual` the conversion starts when the page calls `hiqPdfConverter_startConversion()`. Related options: `HtmlLoadedTimeout`, `RunJavaScript`, `LoadLazyImages`, `MediaType`, `LocalFilesEnabled`, `AllowInsecureContent`, `BlockedHosts`, `HttpHeaders`, `HttpCookies`, `Authentication`.
- **Security and document properties.** `Document.Security` (`OpenPassword`, `PermissionsPassword`, the `Allow...` permissions), `Document.Properties` (title, author, subject, keywords) and `Document.Viewer` (how a viewer opens the document).
- **PDF/UA and PDF/A.** `Document.PdfStandard` takes a `PdfStandard` value: `None`, `PdfUa1`, `PdfUa2`, `PdfA2b`, `PdfA4`, `PdfUa1PdfA2b`, `PdfUa2PdfA4`, `Wtpdf1` and the other levels. The tags of a PDF/UA document come from the HTML: headings, lists, table header cells, the alternate text of images.
- **Electronic invoices.** `ElectronicInvoice.FromXml(...)` or `ElectronicInvoice.FromFile(path)` loads the invoice XML, `Document.AddElectronicInvoice(invoice)` embeds it, and `Document.PdfStandard` is set to a PDF/A-3 level such as `PdfA3b`. Factur-X and ZUGFeRD are covered in `skills/hiqpdf-next-electronic-invoices`.
- **Digital signatures.** A `PdfDigitalSignature` is built from a PFX file, an `X509Certificate2` or an `IExternalDigitalSignature`. Set it on `Document.DigitalSignature` of an `HtmlToPdf` converter or on `PdfDocument.DigitalSignature`, or pass it to the `PdfEditor` constructor to sign an existing PDF. `Profile` selects the PAdES level and `TimestampServerUrl` is needed from B-T up. `PdfEditor.AddSignatureField` creates fields for several signers.
- **Existing PDF documents.** `PdfEditor` adds text, images, shapes and HTML, inserts, rotates and removes pages, fills forms through `Form` and reports `PageCount`, `PropertiesInfo`, `SecurityInfo` and `SignatureInfo`. `PdfMerge` joins documents and page ranges, `PdfSplit` extracts pages, `PdfRedactor` removes content permanently, `PdfTagger.AutoTag` adds accessibility tags to a PDF without tags.
- **Reading PDF documents.** `PdfToTextConverter`, `PdfToImageConverter` and `PdfImagesExtractor` return the text, the page images and the embedded images.
- **Markdown.** `HtmlToMarkdown` (`ConvertUrlToMarkdown`, `ConvertHtmlToMarkdown`), `WordToMarkdownConverter`, `ExcelToMarkdownConverter`, `RtfToMarkdownConverter`, `PdfToMarkdownConverter` and `TaggedPdfToMarkdownConverter` produce Markdown text. `ImageMode` says what happens to the images.
- **Linux and containers.** Windows and macOS need only the package. On Debian and Ubuntu install `libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0`, and give execute permission to the files in `hiqpdf_runtimes/<rid>/native/`. The docker, azure, aws, google-cloud and kubernetes skills have the complete steps.
- **Documentation.** https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/ and https://www.hiqpdf.com/hiqpdf-next-dotnet


## Minimal program

```csharp
using HiQPdf.Next;

Licensing.SerialNumber = "..."; // once per process; leave it out while evaluating

// a web page by its URL
var converter = new HtmlToPdf();
byte[] pdf = converter.ConvertUrlToMemory("https://www.hiqpdf.com");
File.WriteAllBytes("page.pdf", pdf);

// an HTML string; the second argument resolves relative addresses
converter = new HtmlToPdf(); // a new object for the second conversion
pdf = converter.ConvertHtmlToMemory("<b>Hello World</b>", "https://www.hiqpdf.com");
```


## Runnable samples
The repository https://github.com/hiqpdf/hiqpdf-next-samples has console quickstarts for every component, the code samples of the documentation as files, the ASP.NET Core demo application with the code of each of its pages, and the HiQPdf Classic demo running on the Next engine. They build and run on Windows, Linux and macOS.

## Skills in this repository
| Skill | Use it for |
|---|---|
| `skills/hiqpdf-next-html-to-pdf` | Turn URLs and HTML strings into PDF from .NET code with the HiQPdf Next HtmlToPdf class |
| `skills/hiqpdf-next-page-setup` | Set up the PDF page and the scale of the HTML drawn on it |
| `skills/hiqpdf-next-rendering-modes` | Manage how HiQPdf Next runs its Chromium rendering process |
| `skills/hiqpdf-next-html-loading` | Configure the way HiQPdf Next retrieves the HTML |
| `skills/hiqpdf-next-untrusted-html` | Restrict what HiQPdf Next may do while converting HTML received from users |
| `skills/hiqpdf-next-headers-footers` | Put HTML headers, footers and stamps on PDF pages with HiQPdf Next |
| `skills/hiqpdf-next-bookmarks-and-toc` | Build a PDF document outline and an automatic table of contents using HiQPdf Next |
| `skills/hiqpdf-next-html-element-mapping` | Pick with CSS selectors which parts of an HTML page HiQPdf Next converts or leaves out, and find the place of each element in the PDF afterwards |
| `skills/hiqpdf-next-html-to-image` | Capture a URL or an HTML string as a PNG, JPEG or WebP image from .NET with the HiQPdf Next HtmlToImage class |
| `skills/hiqpdf-next-document-converters` | Convert Word DOCX, Excel XLSX, RTF and Markdown files into PDF from .NET code using HiQPdf Next |
| `skills/hiqpdf-next-to-markdown` | Turn HTML, Word, Excel, RTF and PDF sources into Markdown text from .NET code using HiQPdf Next |
| `skills/hiqpdf-next-pdf-create` | Create new PDF documents in .NET code with the Core PDF API of HiQPdf Next |
| `skills/hiqpdf-next-pdf-edit` | Edit a PDF that already exists with the HiQPdf Next PdfEditor class in .NET |
| `skills/hiqpdf-next-pdf-inspect` | Examine a PDF that already exists before HiQPdf Next processes it |
| `skills/hiqpdf-next-pdf-merge` | Merge PDF documents in .NET using PdfMerge from HiQPdf Next |
| `skills/hiqpdf-next-pdf-split` | Split PDF documents that already exist and extract their pages from .NET code through HiQPdf Next PdfSplit |
| `skills/hiqpdf-next-pdf-annotations` | Put clickable link annotations and sticky-note text annotations on generated or existing PDFs |
| `skills/hiqpdf-next-pdf-attachments` | Embed files in a PDF using HiQPdf Next |
| `skills/hiqpdf-next-pdf-forms` | Handle interactive PDF forms with HiQPdf Next |
| `skills/hiqpdf-next-pdf-redaction` | Redact PDF documents that already exist, permanently, from .NET code through HiQPdf Next PdfRedactor |
| `skills/hiqpdf-next-fonts` | Set up the fonts of PDF documents created by HiQPdf Next |
| `skills/hiqpdf-next-pdf-standards` | Generate PDF that complies with a standard using HiQPdf Next |
| `skills/hiqpdf-next-pdf-tagging` | Make existing PDF documents accessible by tagging them in .NET with the HiQPdf Next PdfTagger |
| `skills/hiqpdf-next-electronic-invoices` | Produce Factur-X, ZUGFeRD and XRechnung electronic invoices and Order-X electronic orders with HiQPdf Next |
| `skills/hiqpdf-next-security-signatures` | Secure and digitally sign PDF documents using HiQPdf Next |
| `skills/hiqpdf-next-pdf-metadata` | Define the description of a PDF document and the way viewers open it with HiQPdf Next |
| `skills/hiqpdf-next-pdf-processor` | Read content out of existing PDF documents using the PDF Processor of HiQPdf Next |
| `skills/hiqpdf-licensing` | Set the HiQPdf Next serial number in a .NET application and choose a HiQPdf license |
| `skills/hiqpdf-next-deployment` | Deploy and install HiQPdf Next |
| `skills/hiqpdf-next-docker` | Deploy HiQPdf Next inside Docker containers, Windows or Linux |
| `skills/hiqpdf-next-azure` | Host HiQPdf Next on Azure |
| `skills/hiqpdf-next-aws` | Deploy HiQPdf Next to AWS |
| `skills/hiqpdf-next-google-cloud` | Host HiQPdf Next on Google Cloud |
| `skills/hiqpdf-next-kubernetes` | Deploy HiQPdf Next to Kubernetes |
| `skills/hiqpdf-next-troubleshooting` | Find the cause of a failing HiQPdf Next conversion |
| `skills/hiqpdf-classic-to-next-migration` | Move a .NET application from HiQPdf Classic to HiQPdf Next |
| `skills/hiqpdf-next-wkhtmltopdf-migration` | Move a .NET application from wkhtmltopdf, DinkToPdf, Rotativa, TuesPechkin or Pechkin to HiQPdf Next |
