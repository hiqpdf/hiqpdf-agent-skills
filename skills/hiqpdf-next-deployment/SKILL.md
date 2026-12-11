---
name: hiqpdf-next-deployment
description: "Deploy and install HiQPdf Next: which NuGet package fits each platform and architecture, where the native runtime folder goes, how the runtime is configured and gets execute permissions, and how the demo applications are built and published."
---

# HiQPdf Next: install it and deploy it

Any type of .NET application can integrate the HiQPdf Next for .NET library and use it to create and process PDF documents.

The namespace is `HiQPdf.Next`. For the target platform, install one NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types in this skill

- **`Installation`**: Holds the global installation instructions, which configure how the library behaves inside the application

The count is 1 type with 9 public members. `references/api.md` lists every member together with
the summary shipped for it; when a member name is missing from that list, do not guess it.

## Pick a package
| Platform | Every component | Only HTML to PDF |
|---|---|---|
| Windows x64 | `HiQPdf.Next.Windows` | `HiQPdf.Next.HtmlToPdf.Windows` |
| Windows ARM64 | `HiQPdf.Next.Windows.Arm64` | `HiQPdf.Next.HtmlToPdf.Windows.Arm64` |
| Linux x64 | `HiQPdf.Next.Linux` | `HiQPdf.Next.HtmlToPdf.Linux` |
| Linux ARM64 | `HiQPdf.Next.Linux.Arm64` | `HiQPdf.Next.HtmlToPdf.Linux.Arm64` |
| macOS (Apple Silicon) | `HiQPdf.Next.MacOS` | `HiQPdf.Next.HtmlToPdf.MacOS` |
| Windows x64 + Linux x64 | `HiQPdf.Next` | `HiQPdf.Next.HtmlToPdf` |
The packages of the remaining components are named by the same pattern (`WordToPdf`, `ExcelToPdf`, `RtfToPdf`, `MarkdownToPdf`, `Core`, `PdfProcessor`). One project may reference more than one platform package.
Code written for HiQPdf Classic stays unchanged with the `HiQPdf.Windows`, `HiQPdf.Linux` and `HiQPdf.MacOS` packages
or their `.Arm64` variants: they run the Classic API on the Next engine (see `hiqpdf-classic-to-next-migration`).

```
dotnet add package HiQPdf.Next.Windows
```
## Notes on the runtime
- Windows and macOS need nothing more. On Linux the HTML to PDF Converter requires four system packages, and the native runtimes need execute permissions; details are in the Linux section of this skill. For containers use the `hiqpdf-next-docker` skill, which has complete Dockerfiles.
- For the cloud, each provider has a skill: `hiqpdf-next-azure` for Azure App Service, Azure Functions and Azure Container Apps, `hiqpdf-next-aws` for
  AWS Elastic Beanstalk, Lambda and Amazon ECS, `hiqpdf-next-google-cloud` for Google Cloud Run, and `hiqpdf-next-kubernetes` for AKS, EKS and GKE.
- The package contains the rendering engine. The server needs no installation, so a deployment by xcopy is enough.

## The serial number
```csharp
Licensing.SerialNumber = Environment.GetEnvironmentVariable("HIQPDF_SERIAL_NUMBER");
```
The field is static: assign it one time at startup. With no serial number set, the output carries a watermark (demo mode). A serial number never expires and works offline; no activation call is made.

## Finding the cause of a problem
- Watermark on the output: either the converting process never sets the serial number,
  or the code still holds the evaluation serial number from the samples.

Documentation pages: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-windows.htm, https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-linux.htm, https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-macos.htm, https://www.hiqpdf.com/hiqpdf-next-docker

## HiQPdf Next for .NET on Windows: Getting Started

### Import the HiQPdf.Next Namespace

```csharp
// add this using statement at the top of your C# file
using HiQPdf.Next;
```

### HTML String to PDF

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdf converter = new HtmlToPdf();

// convert an HTML string to a memory buffer
byte[] htmlToPdfBuffer = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf !", null);

// write the memory buffer to a PDF file
System.IO.File.WriteAllBytes("HtmlToMemory.pdf", htmlToPdfBuffer);
```

### URL to PDF

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdf converter = new HtmlToPdf();

// convert a URL to a memory buffer
string htmlPageURL = "http://www.hiqpdf.com";
byte[] urlToPdfBuffer = converter.ConvertUrlToMemory(htmlPageURL);

// write the memory buffer to a PDF file
System.IO.File.WriteAllBytes("UrlToMemory.pdf", urlToPdfBuffer);
```

### HTML String to PDF Inside ASP.NET

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdf converter = new HtmlToPdf();

// convert an HTML string to a memory buffer
byte[] htmlToPdfBuffer = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf !", null);

FileResult fileResult = new FileContentResult(htmlToPdfBuffer, "application/pdf");
fileResult.FileDownloadName = "HtmlToPdf.pdf";
return fileResult;
```

This topic has 5 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-windows.htm

## Building and Publishing the Demo Applications

The HiQPdf website offers the HiQPdf Next ASP.NET demo applications as a ZIP file for download, and this topic shows the steps to build and publish them. Go through the Getting Started guide for Windows and the matching Getting Started guide for Linux first, then turn to this topic. Its instructions are for the Windows, the Linux, the macOS and the Cross-Platform demos, on the x64 as well as the ARM64 architecture.

### Windows x64

```bash
cd publish/windows-x64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Windows_net10.0.dll
```

### Windows ARM64

```bash
cd publish/windows-arm64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Windows.Arm64_net10.0.dll
```

### Switch the Target Framework

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
```

### Linux x64

```bash
cd publish/linux-x64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Linux_net10.0.dll
```

This topic has 33 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/build-and-publish-demo-applications.htm

## Overview of HiQPdf Next for .NET

### The HiQPdf.Next Namespace

```csharp
// add this using statement at the top of your C# file
using HiQPdf.Next;
```

### C# Sample: an HTML String Converted to PDF

```csharp
// create the converter object in your code where you want to run conversion
HtmlToPdf converter = new HtmlToPdf();

// convert an HTML string to a memory buffer
byte[] htmlToPdfBuffer = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf !", null);

// write the data from the memory buffer to a PDF file
System.IO.File.WriteAllBytes("HtmlToMemory.pdf", htmlToPdfBuffer);
```

### URL to PDF

```csharp
// create the converter object where you want to perform the conversion
HtmlToPdf converter = new HtmlToPdf();

// convert a URL to a memory buffer
string htmlPageURL = "http://www.hiqpdf.com";
byte[] urlToPdfBuffer = converter.ConvertUrlToMemory(htmlPageURL);

// write the data from the memory buffer to a PDF file
System.IO.File.WriteAllBytes("UrlToMemory.pdf", urlToPdfBuffer);
```

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/hiqpdf-next-overview.htm

## HiQPdf Next for .NET on Linux: Getting Started

This topic has 9 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-linux.htm

## HiQPdf Next for .NET on macOS: Getting Started

To create and process PDF documents, integrate the HiQPdf Next for .NET library into a .NET application of any type.

This topic has 5 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-macos.htm

## What holds for all the samples of this skill

- A converter instance serves one conversion only: the second call on it throws,
  so create a new converter each time.
- The static field `Licensing.SerialNumber` gets its value one time per process, ahead of any conversion.
- For each conversion method there is an asynchronous variant; its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
