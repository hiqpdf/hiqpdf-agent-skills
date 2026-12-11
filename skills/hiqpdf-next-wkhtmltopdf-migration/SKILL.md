---
name: hiqpdf-next-wkhtmltopdf-migration
description: "Move a .NET application from wkhtmltopdf, DinkToPdf, Rotativa, TuesPechkin or Pechkin to HiQPdf Next: which HtmlToPdf setting matches each wkhtmltopdf option, how to get the same result as smart shrinking and zoom, margins, page numbers in headers and footers with no query string script, and what a current Chromium engine renders differently."
---

# Moving from wkhtmltopdf, DinkToPdf and Rotativa to HiQPdf Next

All types are in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package
to install: `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Where this skill fits

Use it when the application runs wkhtmltopdf as a process, or reaches it through a .NET wrapper
of its library: DinkToPdf, Rotativa, TuesPechkin or Pechkin. One WebKit engine renders for all of them,
which is why the option map given below covers each. In HiQPdf Next a current Chromium engine, shipped
inside the NuGet package, does the rendering, and the PDF is the byte array a method call returns.

## Swap the process for a method call

```csharp
using HiQPdf.Next;

// wkhtmltopdf --page-size A4 --margin-top 10mm --margin-bottom 10mm
//             --margin-left 10mm --margin-right 10mm https://www.example.com out.pdf
var converter = new HtmlToPdf();
converter.Document.Margins.Left = 28;    // 10 mm in points
converter.Document.Margins.Right = 28;
converter.Document.Margins.Top = 28;
converter.Document.Margins.Bottom = 28;

// A4 laid out 896 pixels wide and drawn at 80 percent, as wkhtmltopdf does with smart shrinking
converter.FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 896);

byte[] pdf = converter.ConvertUrlToMemory("https://www.example.com");
File.WriteAllBytes("out.pdf", pdf);
```

## DinkToPdf or Rotativa code

Page layout calls replace the global settings. Converter properties replace the object settings.
For the header settings, write an HTML template that holds page number variables.

```csharp
var converter = new HtmlToPdf();
converter.FitBrowserWindowToPage(PdfPageSize.A4);

var header = converter.Document.PdfHtmlHeader;
header.Html = "<div style=\"text-align:right\">Page {page_number} of {total_pages}</div>";

byte[] pdf = converter.ConvertHtmlToMemory(html, baseUrl);
```

When an ASP.NET Core action takes the place of a Rotativa `ViewAsPdf`, convert the URL of the view
in it and send the bytes back through `File(pdf, "application/pdf")`.

## Margins, page size, smart shrinking

Out of the box wkhtmltopdf makes A4 pages with 10 mm margins and has smart shrinking on, meaning a layout
896 pixels wide that is drawn at 80 percent. A new HiQPdf Next converter starts with A4, margins of 0 and
a 1024 pixel browser window for the layout, which is then scaled to the page width. For each conversion
coming from wkhtmltopdf, first set the margins. Next choose the layout whose text size is the one you want.

| wkhtmltopdf | HiQPdf Next | What A4 with 10 mm margins gives |
|---|---|---|
| smart shrinking enabled (the default) | `FitBrowserWindowToPage(PdfPageSize.A4, PdfPageOrientation.Portrait, 896)` | 896 pixels of layout width, drawn at 80 percent |
| `--disable-smart-shrinking` | `LayoutAtPageWidth(PdfPageSize.A4)` | a 718 pixel layout, equal to the width between the margins, drawn 1:1 |
| smart shrinking together with `--zoom 1.3` | `LayoutAtPageWidth(PdfPageSize.A4)` | the closest match, 689 pixels drawn at 104 percent |
| `--zoom 1.5 --disable-smart-shrinking` | `LayoutAtPageWidth(PdfPageSize.A4, PdfPageOrientation.Portrait, zoom: 150)` | a 479 pixel layout, drawn at 150 percent |
| `--page-width 200mm --page-height 300mm` | `PdfPageSize = new PdfPageSize(567, 850)` | your own page size, in points |
| `--orientation Landscape` | give the orientation to the layout method as an argument | |

Content that is wider than the page keeps its own width for the layout and is then scaled to fit; no part gets cut.

## Map of the options

| wkhtmltopdf | HiQPdf Next |
|---|---|
| `--print-media-type` | `MediaType = "print"`; both tools default to screen |
| `--no-background` | `Document.PrintBackgrounds = false` |
| `--javascript-delay 2000` | `WaitBeforeConvert = 2`, counted in seconds |
| `--window-status done` | `ConversionTriggerMode = ConversionTriggerMode.Manual` plus a page that calls `hiqPdfConverter_startConversion()`, or `WaitForSelector` holding the CSS selector of an element the page adds once ready |
| `--run-script` | `AfterLoadJavaScript` |
| `--disable-javascript` | `RunJavaScript = false` |
| `--no-stop-slow-scripts` | `HtmlLoadedTimeout`, 120 seconds unless changed |
| `--cookie name value` | `HttpCookies.Add(name, value)` |
| `--custom-header name value` | `HttpHeaders.Add(name, value)` |
| `--post name value` | `HttpPostFields.Add(name, value)` |
| `--username`, `--password` | `HttpAuthentication.Username`, `HttpAuthentication.Password` |
| `--enable-local-file-access` | `LocalFilesEnabled`, true by default; for HTML outside your control switch it to false |
| `--user-style-sheet file.css` | a style element appended to the end of the head by `AfterLoadJavaScript` |
| `--title` | `PdfProperties.Title` |
| `--outline` | `Document.GenerateDocumentOutline = true` |
| `toc` object | `Document.TableOfContents`, with CSS for the styling |
| `cover page.html` | a separate conversion of the cover, merged afterwards with `PdfMerge` |
| `--enable-forms` | `Document.GeneratePdfFormFields = true` |
| `--page-offset` | `PageNumberOffset` and `TotalPagesOffset` on the header or footer |
| `thead` shown again on each page | `Document.RepeatTableHeaderFooter = true` |
| `--dpi`, `--image-dpi`, `--image-quality` | no equivalent: vector graphics and text are exact, images keep their data |

## Footers and headers

wkhtmltopdf hands `[page]` and `[topage]` to an HTML header in the query string, and a script must
write these parameters into the page. HiQPdf Next needs no script: its header is an HTML template
where `{page_number}` and `{total_pages}` are typed directly.

```csharp
var converter = new HtmlToPdf();
var header = converter.Document.PdfHtmlHeader;
header.Html = "<table style=\"width:100%;font:10pt Arial;border-bottom:1px solid #999\"><tr>" +
              "<td>Quarterly report</td>" +
              "<td style=\"text-align:right\">Page {page_number} of {total_pages}</td></tr></table>";
header.HtmlBaseUrl = "https://www.example.com";
header.Margins.Bottom = 14;   // --header-spacing 5
```

## What renders differently

- Flexbox, grid, CSS variables, WOFF 2 fonts and ECMAScript 6 and later come out the way Chrome renders them.
  Workarounds written for wkhtmltopdf can be deleted.
- A page with media queries is given the browser window width, by default 1024 pixels.
- `LoadLazyImages` is true by default, so lazy images get loaded ahead of printing.

## Migration checklist

1. Put a converter with `ConvertUrlToMemory` or `ConvertHtmlToMemory` where the process was started.
2. Give the margins in points, then pass the page size to `FitBrowserWindowToPage` or `LayoutAtPageWidth`.
3. Translate every option into its property from the option map.
4. Use `{page_number}` and `{total_pages}` in the rewritten HTML of the header and footer.
5. Check a few documents by comparing them side by side.

For the complete guide, see https://www.hiqpdf.com/wkhtmltopdf-to-hiqpdf-next

## Rules for every sample

- One converter instance does one conversion. Make a new converter each time,
  because a second call on an instance already used throws.
- Assign the static field `Licensing.SerialNumber` one time in the process, ahead of any conversion.
- Each conversion method also comes in an asynchronous form, named with the ending `Async`, which accepts a `CancellationToken`.
