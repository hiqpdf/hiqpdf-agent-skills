---
name: hiqpdf-classic-to-next-migration
description: "Move a .NET application from HiQPdf Classic to HiQPdf Next: keep the Classic code on the HiQPdf.Windows, HiQPdf.Linux and HiQPdf.MacOS platform packages, or port it to the HiQPdf.Next API with the serial number on the Licensing class, the page sized by FitBrowserWindowToPage or PageWidthFromBrowserWindow and the headers and footers written in HTML; includes the option map and the changes of the rendering engine."
---

# HiQPdf Classic to HiQPdf Next: the two migration paths

HiQPdf Classic is a Windows library. HiQPdf Next renders with a Chromium-based engine and runs on Windows, Linux (x64 and ARM64) and macOS (Apple Silicon). An application moves to the Next engine in one of two ways, and the two can be mixed in the same application. The same license and the same serial number work with both editions.

| | Path 1: keep the Classic code | Path 2: port to the Next API |
|---|---|---|
| Package | `HiQPdf.Windows`, `HiQPdf.Linux`, `HiQPdf.MacOS`, `HiQPdf.Windows.Arm64`, `HiQPdf.Linux.Arm64` | `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux`, `HiQPdf.Next.MacOS` and the `.Arm64` variants |
| Namespace | `HiQPdf`, unchanged | `HiQPdf.Next` |
| Code changes | none | serial number, page sizing, headers and footers |
| Page layout | the Classic one | chosen with a layout method |
| Good for | PDF code spread over many projects, a fast switch | new code, applications under active development |

Ask which path the user wants before changing code. When they do not know, propose path 1 first and the port file by file afterwards.

## Path 1: the Classic code on the platform packages

```
dotnet remove package HiQPdf
dotnet add package HiQPdf.Windows
```

- The package to remove is `HiQPdf` or `HiQPdf.NG`. Each platform package contains the engine of one platform, so an application deployed on Windows and Linux references both `HiQPdf.Windows` and `HiQPdf.Linux`.
- The `HiQPdf` namespace, the `HtmlToPdf` class and the other classes and members stay as they are. The serial number is still set on the converter.
- The pages render as in Chromium. The options that were specific to the Classic rendering engine are accepted and have no effect.
- An option that exists only in Next is set on the Next converter that the Classic converter creates:

```csharp
using HiQPdf;

HtmlToPdf converter = new HtmlToPdf();
converter.SerialNumber = "your-serial-number";
converter.WaitBeforeConvert = 2;

// optional: an option the Classic API has no setting for
converter.NextConverterCreated += next =>
    next.Document.PdfStandard = HiQPdf.Next.PdfStandard.PdfUa1;

byte[] pdf = converter.ConvertUrlToMemory(url);
```

`NextConverterCreated` is raised before each conversion with the HiQPdf Next converter. The `Next` property holds the converter of the last conversion. Both editions return ordinary PDF bytes, so a document produced by the Classic code can be passed to the Next API, for example to `PdfEditor`.

## Path 2: port the code to the Next API

What stays the same: the `HtmlToPdf` class; `ConvertUrlToMemory`, `ConvertHtmlToMemory`, `ConvertUrlToFile` and `ConvertHtmlToFile`; `WaitBeforeConvert`, `TriggerMode`, `HtmlLoadedTimeout`, `RunJavaScript` and `MediaType`; `BrowserWidth`; `Document` with `PageSize`, `PageOrientation` and `Margins` in points; `Document.Security`, `Document.Viewer` and `Document.Properties`; `Authentication`, `HttpCookies`, `HttpHeaders` and `HttpPostFields`.

### Step 1: package, namespace, serial number

```csharp
using HiQPdf.Next;

Licensing.SerialNumber = "your-serial-number";   // once per process

HtmlToPdf converter = new HtmlToPdf();
converter.WaitBeforeConvert = 2;
byte[] pdf = converter.ConvertUrlToMemory(url);
```

- The serial number moves from the converter object to the static `Licensing` class.
- A Next converter serves a single conversion. Create a new `HtmlToPdf` for every call.
- Linux needs a few system packages; see the `hiqpdf-next-deployment` skill.

### Step 2: page sizing

This step is the one most likely to change how the documents look.

- Classic lays the HTML out in a window of 1200 pixels (`BrowserWidth`) and, with `Document.FitPageWidth` true by default, scales it to the page: 66.11 percent on A4.
- Next uses a window of 1024 pixels by default and scales it to a fixed A4 page at 77.47 percent. A new converter therefore draws the same page a little larger than Classic did: a 16 px font becomes 9.3 points instead of 7.9 points.

```csharp
// the Next default: the 1024 px window scaled to A4 at 77.47 percent
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 1024);

// the Classic output: the 1200 px window scaled to A4 at 66.11 percent
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 1200);

// the page follows the window, content drawn 1:1 (900 pt for 1200 px)
converter.PageWidthFromBrowserWindow(1200);
```

Decide one thing first: the content adapts to the page (`FitBrowserWindowToPage` with a standard page size) or the page adapts to the content (`PageWidthFromBrowserWindow`). To keep what the users see today, call `FitBrowserWindowToPage` with a window of 1200 pixels. For HTML templates built to A4 or Letter dimensions use `LayoutAtPageWidth`, which lays them out at a 1:1 scale. `PageWidthFromBrowserWindow(1200, singlePage: true)` replaces `PostCardMode`. The `hiqpdf-next-page-setup` skill has the zoom values for the other page sizes.

### Step 3: headers and footers

A Classic header is a canvas on which objects are laid out (`PdfHtml`, `PdfText`, `PdfLine`), with page numbers in a `PdfHtmlWithPlaceHolders` object and the visibility per page decided in a `PageCreatingEvent` handler. A Next header is an HTML document with its own options object.

```csharp
var header = converter.Document.PdfHtmlHeader;
header.HtmlSourceUrl = headerUrl;        // or header.Html with header.HtmlBaseUrl
header.Height = 60;                      // or header.AutoSizeContentHeight = true
header.FitHeight = true;
header.AutoResizePdfMargins = true;      // make room in the top margin, the default

var footer = converter.Document.PdfHtmlFooter;
footer.Html = "<div style=\"text-align:center\">Page {page_number} of {total_pages}</div>";

header.ShowInFirstPage = false;          // no event handler
header.ShowInOddPages = true;
header.ShowInEvenPages = true;
header.ReserveSpaceAlways = true;        // keep the space on the pages without header
```

Whatever was drawn with `PdfText`, `PdfImage` or `PdfLine` becomes markup in the HTML of the header or footer. A line under the header is CSS. Page numbers are the `{page_number}` and `{total_pages}` variables. The `hiqpdf-next-headers-footers` skill covers the options.

## Option map

| Classic | Next | Note |
|---|---|---|
| `using HiQPdf;` | `using HiQPdf.Next;` | namespace |
| `converter.SerialNumber` | `Licensing.SerialNumber` | static, set once |
| `BrowserWidth`, 1200 by default | `BrowserWidth`, 1024 by default | pass 1200 to `FitBrowserWindowToPage` to keep the Classic scale |
| `BrowserHeight` (whole document) | `BrowserHeight`, 2048 by default | Next always renders the whole content; the height matters for content loaded on scroll and for single page layouts |
| `BrowserZoom`, 100 by default | `BrowserZoom` | computed by the layout methods, from 10 to 200; set it only to override them |
| `Document.FitPageWidth = true` (default) | `FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 1200)` | zoom 66.11 on A4 and 68.00 on Letter |
| `Document.ForceFitPageWidth` | `FitBrowserWindowToPage(...)` | a window narrower than the page is enlarged without another setting |
| `FitPageWidth = false` with `ResizePageWidth` | `PageWidthFromBrowserWindow(1200)` | the page takes the width of the window, content drawn 1:1 |
| `Document.PostCardMode` | `PageWidthFromBrowserWindow(1200, singlePage: true)` | all the content on a single page |
| `Document.FitPageHeight` | `Document.AutoResizePdfPageHeight` | the page grows to the content height; the content is not scaled down |
| `Document.Header.Enabled` + `Header.Layout(...)` | `Document.PdfHtmlHeader.Html` or `HtmlSourceUrl` | the header exists when it has HTML; the same for the footer |
| `Header.Height` | `PdfHtmlHeader.Height` / `AutoSizeContentHeight` | `MinContentHeight` and `MaxContentHeight` limit the automatic height |
| `PdfHtmlWithPlaceHolders` with `{CrtPage}` / `{PageCount}` | `{page_number}` / `{total_pages}` in the HTML | `SkipVariablesParsing` when not used |
| `Header.FirstPageNumber` / `AdjustPageCount` | `PdfHtmlHeader.PageNumberOffset` / `TotalPagesOffset` | `FirstPageNumber = 3` becomes `PageNumberOffset = 2` |
| `PageCreatingEvent` with `PdfPage.DisplayHeader` | `ShowInFirstPage` / `ShowInOddPages` / `ShowInEvenPages` | `OnPageRendering` for other rules |
| `Document.InsertPdfFileBefore` / `AppendPdfFile` | `Document.AddStartPdf` / `AddEndPdf` | a file path or a byte array |
| `BreakBeforeHtmlElements`, `BreakAfterHtmlElements`, `BreakInsideAvoidHtmlElements` | CSS `break-before`, `break-after`, `break-inside` | page breaks are set in the stylesheet |
| `ConvertedHtmlElementSelector` | `ConvertedElementsSelector` | same CSS selector |
| `HiddenHtmlElements` | `ExcludedElementsSelector` | the array of selectors becomes one comma separated selector |
| `TrimToBrowserWidth = true` | `AutoResizeBrowserWidth = false` | the window keeps its width and wider content is cut |
| `MinBrowserHeight`, `StartBrowserHeight` | none | Next always renders the whole content |
| `ConvertUrlToStream`, `ConvertUrlToPdfDocument` | none | work with the returned bytes |

## What changes with the engine, on both paths

- Layout follows current web standards: flexbox, CSS grid, custom properties and ES2015+ JavaScript render as in Chrome. A page that looked right only because the old engine ignored a rule may look different.
- Print CSS is applied (`@page`, `break-before`, `break-after`, `break-inside`, `page-break-*`).
- Fonts use the Chrome fallback, hinting and metrics. A line break may move and take a page break with it. Web fonts, WOFF2 included, are downloaded and embedded as subsets.
- Scripts run in a real browser engine. Pages that finish loading late still need `WaitBeforeConvert` or `TriggerMode`.
- Lazy-loaded images are loaded by default (`LoadLazyImages`).
- Local files, insecure content and blocked hosts have explicit options: `LocalFilesEnabled`, `AllowInsecureContent`, `BlockedHosts`. Review them when the HTML points to file paths or mixes secure and insecure content.
- Sites served only over HTTP/2 or TLS 1.3 load directly. Code that downloaded the HTML itself to work around that is no longer needed.
- The conversion methods have asynchronous variants, such as `ConvertUrlToMemoryAsync`.

## Order of work

1. Path 1: change the package, convert several real documents and compare them with the Classic output.
2. Path 2: fix the page sizing on two or three typical documents, then port the headers and footers. In most integrations these are the only two places that need work.
3. Test without a serial number first: the output is stamped, and the comparison can be done before the production code changes.

## References

- Migration guide: https://www.hiqpdf.com/hiqpdf-classic-to-next-migration
- Page setup and headers, Classic to Next: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/migrate-html-to-pdf-from-classic.htm
- Page setup and scaling in Next: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-page-setup-and-scaling.htm
- Headers and footers in Next: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-header-footer.htm
- Downloads, with the Classic demo application on the Next engine: https://www.hiqpdf.com/downloads
- Source code of that demo, with a project file for each platform: the `classic-demo` folder of https://github.com/hiqpdf/hiqpdf-next-samples
