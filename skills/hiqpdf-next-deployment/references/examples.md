# Installation and deployment: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Getting Started with HiQPdf Next for .NET on Windows

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-windows.htm

### Include HiQPdf.Next Namespace

```csharp
// add this using statement at the top of your C# file
using HiQPdf.Next;
```

### Convert an HTML String to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("html_to_memory.pdf", htmlToPdfData);
```

### Convert a URL to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML page from URL to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("url_to_memory.pdf", urlToPdfData);
```

### Convert an HTML String to PDF in ASP.NET

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

FileResult fileResult = new FileContentResult(htmlToPdfData, "application/pdf");
fileResult.FileDownloadName = "html_to_pdf.pdf";
return fileResult;
```

### Convert a URL to PDF in ASP.NET

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

FileResult fileResult = new FileContentResult(urlToPdfData, "application/pdf");
fileResult.FileDownloadName = "url_to_pdf.pdf";
return fileResult;
```

## Build and Publish Demo Applications

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/build-and-publish-demo-applications.htm

### Windows x64

```bash
dotnet build -c Release -r win-x64 HiQPdf_Next_AspNetDemo_Windows_net10.0.csproj
```

```bash
dotnet publish -c Release -r win-x64 -o publish/windows-x64-net10.0 HiQPdf_Next_AspNetDemo_Windows_net10.0.csproj
```

```bash
cd publish/windows-x64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Windows_net10.0.dll
```

### Windows ARM64

```bash
dotnet build -c Release -r win-arm64 HiQPdf_Next_AspNetDemo_Windows.Arm64_net10.0.csproj
```

```bash
dotnet publish -c Release -r win-arm64 -o publish/windows-arm64-net10.0 HiQPdf_Next_AspNetDemo_Windows.Arm64_net10.0.csproj
```

```bash
cd publish/windows-arm64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Windows.Arm64_net10.0.dll
```

### Change Target Framework

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
```

### Linux x64

```bash
dotnet build -c Release -r linux-x64 HiQPdf_Next_AspNetDemo_Linux_net10.0.csproj
```

```bash
dotnet publish -c Release -r linux-x64 -o publish/linux-x64-net10.0 HiQPdf_Next_AspNetDemo_Linux_net10.0.csproj
```

```bash
cd publish/linux-x64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Linux_net10.0.dll
```

### Linux ARM64

```bash
dotnet build -c Release -r linux-arm64 HiQPdf_Next_AspNetDemo_Linux.Arm64_net10.0.csproj
```

```bash
dotnet publish -c Release -r linux-arm64 -o publish/linux-arm64-net10.0 HiQPdf_Next_AspNetDemo_Linux.Arm64_net10.0.csproj
```

```bash
cd publish/linux-arm64-net10.0
dotnet HiQPdf_Next_AspNetDemo_Linux.Arm64_net10.0.dll
```

### Change Target Framework

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
```

### Build and Publish

```bash
dotnet build -c Release -r osx-arm64 HiQPdf_Next_AspNetDemo_MacOS_net10.0.csproj
```

```bash
dotnet publish -c Release -r osx-arm64 -o publish/macos-net10.0 HiQPdf_Next_AspNetDemo_MacOS_net10.0.csproj
```

```bash
cd publish/macos-net10.0
dotnet HiQPdf_Next_AspNetDemo_MacOS_net10.0.dll
```

### Change Target Framework

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
```

### Cross-Platform x64

```bash
dotnet build -c Release HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.csproj
```

```bash
dotnet publish -c Release -o publish/portable-net10.0 HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.csproj
```

```bash
cd publish/portable-net10.0
dotnet HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.dll
```

```bash
dotnet publish -c Release -r win-x64 -o publish/multiplatform-windows-x64-net10.0 HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.csproj
```

```bash
cd publish/multiplatform-windows-x64-net10.0
dotnet HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.dll
```

```bash
dotnet publish -c Release -r linux-x64 -o publish/multiplatform-linux-x64-net10.0 HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.csproj
```

```bash
cd publish/multiplatform-linux-x64-net10.0
dotnet HiQPdf_Next_AspNetDemo_MultiPlatform_net10.0.dll
```

### Cross-Platform ARM64

```bash
dotnet build -c Release HiQPdf_Next_AspNetDemo_MultiPlatform.Arm64_net10.0.csproj
```

```bash
dotnet publish -c Release -r win-arm64 -o publish/multiplatform-windows-arm64-net10.0 HiQPdf_Next_AspNetDemo_MultiPlatform.Arm64_net10.0.csproj
```

```bash
cd publish/multiplatform-windows-arm64-net10.0
dotnet HiQPdf_Next_AspNetDemo_MultiPlatform.Arm64_net10.0.dll
```

```bash
dotnet publish -c Release -r linux-arm64 -o publish/multiplatform-linux-arm64-net10.0 HiQPdf_Next_AspNetDemo_MultiPlatform.Arm64_net10.0.csproj
```

```bash
cd publish/multiplatform-linux-arm64-net10.0
dotnet HiQPdf_Next_AspNetDemo_MultiPlatform.Arm64_net10.0.dll
```

### Change Target Framework

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
</PropertyGroup>
```

### Limit to a Specific Platform

```xml
<PropertyGroup>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
</PropertyGroup>
```

```xml
<PropertyGroup>
  <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
</PropertyGroup>
```

## Overview of HiQPdf Next for .NET

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/hiqpdf-next-overview.htm

### HiQPdf.Next Namespace

```csharp
// Include the HiQPdf namespace at the top of your C# file
using HiQPdf.Next;
```

### Sample C# Code to Convert an HTML String to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("html_to_memory.pdf", htmlToPdfData);
```

### Sample C# Code to Convert a URL to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML page from URL to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("url_to_memory.pdf", urlToPdfData);
```

## Getting Started with HiQPdf Next for .NET on Linux

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-linux.htm

### Include HiQPdf.Next Namespace

```csharp
// add this using statement at the top of your C# file
using HiQPdf.Next;
```

### Install Dependency Packages

```bash
sudo apt update && sudo apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0
```

```bash
sudo dnf install -y nss at-spi2-atk cairo pango
```

### Set Execution Permissions for HTML to PDF Converter

```bash
chmod +x hiqpdf_runtimes/linux-x64/native/hiqpdf_loadhtml
```

### Set Execution Permissions for PDF Processor

```bash
chmod +x hiqpdf_runtimes/linux-x64/native/hiqpdf_pdfprocessor
```

### Convert an HTML String to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("html_to_memory.pdf", htmlToPdfData);
```

### Convert a URL to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML page from URL to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("url_to_memory.pdf", urlToPdfData);
```

### Convert an HTML String to PDF in ASP.NET

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

FileResult fileResult = new FileContentResult(htmlToPdfData, "application/pdf");
fileResult.FileDownloadName = "html_to_pdf.pdf";
return fileResult;
```

### Convert a URL to PDF in ASP.NET

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

FileResult fileResult = new FileContentResult(urlToPdfData, "application/pdf");
fileResult.FileDownloadName = "url_to_pdf.pdf";
return fileResult;
```

## Getting Started with HiQPdf Next for .NET on macOS

Topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/getting-started-on-macos.htm

### Include HiQPdf.Next Namespace

```csharp
// add this using statement at the top of your C# file
using HiQPdf.Next;
```

### Convert an HTML String to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("html_to_memory.pdf", htmlToPdfData);
```

### Convert a URL to PDF

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML page from URL to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

// Save the PDF data to a file
System.IO.File.WriteAllBytes("url_to_memory.pdf", urlToPdfData);
```

### Convert an HTML String to PDF in ASP.NET

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
byte[] htmlToPdfData = converter.ConvertHtmlToMemory("<b>Hello World</b> from HiQPdf!", null);

FileResult fileResult = new FileContentResult(htmlToPdfData, "application/pdf");
fileResult.FileDownloadName = "html_to_pdf.pdf";
return fileResult;
```

### Convert a URL to PDF in ASP.NET

```csharp
// Create the HTML to PDF converter object
HtmlToPdf converter = new HtmlToPdf();

// Convert the HTML code to memory
string urlToConvert = "http://www.hiqpdf.com";
byte[] urlToPdfData = converter.ConvertUrlToMemory(urlToConvert);

FileResult fileResult = new FileContentResult(urlToPdfData, "application/pdf");
fileResult.FileDownloadName = "url_to_pdf.pdf";
return fileResult;
```
