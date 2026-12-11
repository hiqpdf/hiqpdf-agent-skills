---
name: hiqpdf-next-troubleshooting
description: "Find the cause of a failing HiQPdf Next conversion: what the PdfException messages say, errors at startup and in the native runtime, permission problems, output that is blank or incomplete, timeouts, proxies, fonts and images that are missing, and the reusable-instance exception."
---

# Troubleshooting HiQPdf Next

In this troubleshooting guide for HiQPdf Next for .NET you find the information needed to identify the issues that may come up when our software is used, and to solve them. If your issue is not covered, our support can be contacted at any time and helps you to solve the problem.

Everything here is in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package to install;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are among the choices.

Library errors surface as `PdfException` objects. Read the message first, since it tells what failed and, for causes that lie in the input or in the environment, what was wrong.

Ask for these facts: the call in use (`ConvertUrlToMemory` / `ConvertHtmlToMemory`), the platform, the exception text, and whether Chrome shows the page correctly. With them, find the matching symptom in the table. Members without another class named are members of `HtmlToPdf`; `o` is short for `converter.Document`.

| Symptom seen | Reason | Remedy |
|---|---|---|
| A purchased license does not remove the demo watermark | the converting process has no serial number set, or the code keeps the evaluation serial number that the samples use | set `Licensing.SerialNumber = "..."` a single time during startup, earlier than any conversion; check the code for further assignments |
| "Navigation timeout" / the page load does not complete | the page is slow, a resource is blocked or a script loops forever | set a higher `HtmlLoadedTimeout` (seconds); verify on the server that a browser can load the URL; list third-party hosts in `BlockedHosts` to block them |
| HTML **string** converted with CSS and images absent | relative URLs cannot be resolved without a base | add the base URL argument: `ConvertHtmlToMemory(html, "https://www.example.com/")`; by default local files do load (`LocalFilesEnabled`); take the folder as base, or `file:///` URLs |
| AJAX data, charts or lazy content absent | scripts had not finished at the start of the conversion | `WaitBeforeConvert = 2` (seconds); or `WaitForSelector = "#ready"`, so the start waits until the page has an element for the CSS selector; or `ConversionTriggerMode = ConversionTriggerMode.Manual`, where the page calls `hiqPdfConverter_startConversion()` once ready; do not turn off `RunJavaScript = true`; `LoadLazyImages` already defaults to `true` |
| Content is smaller than what the browser displays | a new converter uses a browser window of 1024 pixel for the layout and draws the result on A4 at 77.47 percent (`FitBrowserWindowToPage`) | `converter.LayoutAtPageWidth(PdfPageSize.A4)` prints unscaled at the page width; `converter.PageWidthFromBrowserWindow()` keeps the window size for the page |
| All content shrinks if the page has a wide table or image | the browser window is enlarged to the content width and the complete layout is then scaled to the page (`AutoResizeBrowserWidth`, true unless changed); `ConversionInfo.PrintZoom` reports the zoom that was drawn | move the wide content to a wider page, `converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape)`, or to a page as wide as the content, `converter.PageWidthFromBrowserWindow(1400)` |
| Unwanted margin at the top or at the left | the page margins and the margin of the HTML body add up | give `o.Margins.Top`/`o.Margins.Left` a value (points) and write `body { margin: 0 }` in the HTML |
| Page breaks fall badly; images are cut where a page ends | break rules are absent in the HTML | keep elements together through CSS: `break-before/after: page`, `break-inside: avoid` (or `page-break-*`); with `o.RepeatTableHeaderFooter = true`, `<thead>`/`<tfoot>` are repeated |
| `@media print` has no effect, just the screen styles show | the media type is screen unless changed | `MediaType = "print"` |
| Replacement fonts, or boxes in place of Unicode characters | the server lacks the font | have the fonts installed on the server, or place web fonts (`@font-face`, WOFF2) inside the HTML; the converter automatically embeds subsets of the fonts that are used |
| Arabic, Indic, Thai, right-to-left writing | - | handled by the Chromium engine; `dir="rtl"` / a correct `lang` are needed, with fonts that include the glyphs |
| A certificate error makes an HTTPS page fail | internal CA, or a self-signed certificate | while developing, `IgnoreCertificateErrors = true`; or have the CA installed on the server |
| Without a proxy the page does not load | the converter has no proxy set | `converter.Proxy.Protocol = ProxyProtocol.Http`, `Host`, `Port`; add `Username`/`Password` for a proxy with authentication |
| The page is protected by a login | the request carries no credentials | user name and password go in `HttpAuthentication`; or forward the session using `HttpCookies.Add(...)`, `HttpHeaders.Add("Authorization", ...)`, the converter does **not** get the browser session automatically |
| Blocked mixed content | an HTTPS page loads resources over HTTP | `AllowInsecureContent = true` |
| Links are not wanted in the PDF | - | the HTML is the source of the links, so remove its anchors, or neutralise them in CSS/HTML, prior to the conversion |
| Custom page size / landscape | - | `converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Landscape)`; a custom size is a `new PdfPageSize(width, height)` in points handed to the layout method |
| Result needs other PDFs appended | - | prior to the conversion `o.AddStartPdf(pdfBytes)` / `o.AddEndPdf(pdfBytes)`, or after it `PdfMerge` (covered by the `hiqpdf-next-pdf-merge` skill) |
| "converter instances are not reusable" is thrown | the converter object was already used for a conversion | every conversion gets its own new converter, cached services and loops included |
| Linux: fails there, works on Windows | execute permissions or system packages are missing | apply, in the given order, the Linux section of the `hiqpdf-next-deployment` skill |

Test in Chrome first, always: what Chrome renders is what HiQPdf Next renders. When the problem is visible in Chrome as well, the HTML/CSS needs the fix.

Documentation is found at https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/ and support Q&A at https://www.hiqpdf.com/support

- Troubleshooting topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/troubleshooting.htm

## Rules for all samples of this skill

- A converter instance is single use: calling it for a second conversion throws. Make a new converter
  per conversion.
- The static field `Licensing.SerialNumber` is assigned one time in a process, and no conversion may run before that.
- Any conversion method can be called asynchronously through its variant ending in `Async`, which takes a `CancellationToken`.

## Samples that run

These samples in compilable form: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
