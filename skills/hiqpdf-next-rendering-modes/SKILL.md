---
name: hiqpdf-next-rendering-modes
description: "Manage how HiQPdf Next runs its Chromium rendering process: PersistentProcess, the default, or ProcessPerConversion, the GlobalSettings.PersistentRenderer settings, warm start, recycling on idle time and on lifetime, MaxParallelConversions, telemetry of restarts and health checks. Read it for questions about throughput, memory or long-running services."
---

# Rendering modes and the persistent engine of HiQPdf Next

For rendering, the HTML to PDF and HTML to Image converters send the HTML pages to a separate process, the HTML rendering engine, a headless Chromium browser that ships with the library. That process is managed by the library on behalf of the application, in one of two ways known as rendering modes. The mode is set globally for the library, so it holds for all HTML conversions that the application runs, those of the HTML templates used as headers and footers included.

Everything here is in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package to install;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are among the choices.

## The types involved

- **`GlobalSettings`**: Holds the global settings, which determine how the library behaves inside the application
- **`HtmlRendererMode`**: Selects the way in which the HTML renderer process is managed while the application runs HTML conversions.
- **`PersistentRendererSettings`**: Settings at process level for the persistent HTML renderer process, in use while GlobalSettings.HtmlRendererMode equals HtmlRendererMode.PersistentProcess. Every HTML conversion of the application is subject to them. A changed setting is seen by the next conversion: the running renderer process completes its conversions in progress, then a new process started with the current settings takes its place. Enabling a setting here enables it for all conversions. If a converter, a HTML template, a header or a footer enables a setting that is not enabled here, its conversion throws an exception.
- **`PersistentRendererStatus`**: Reports in which state the persistent HTML renderer process is; meant for diagnostics and health checks.
- **`PersistentRendererRestartReason`**: Tells why a persistent HTML renderer process was stopped or replaced.
- **`PersistentRendererRestartedEventArgs`**: Carries the data that the GlobalSettings.PersistentRendererRestarted event delivers.

The skill covers 6 types having 40 public members. `references/api.md` has the full member list and the shipped
summaries; if a name is missing from it, do not make one up.

## Rendering modes for HTML to PDF and the persistent rendering engine

### Two modes of rendering

```csharp
// The default: one rendering engine process for the application
GlobalSettings.HtmlRendererMode = HtmlRendererMode.PersistentProcess;

// A rendering engine process for each conversion
GlobalSettings.HtmlRendererMode = HtmlRendererMode.ProcessPerConversion;
```

### How to monitor the persistent process

```csharp
GlobalSettings.PersistentRendererRestarted += (sender, e) =>
    logger.LogWarning("HTML rendering engine replaced: {Reason}, new process {ProcessId}", e.Reason, e.ProcessId);

var status = GlobalSettings.PersistentRendererStatus;
if (status.IsRunning)
    logger.LogInformation("Engine process {ProcessId}: {Sent} conversions sent, {InFlight} in progress",
        status.ProcessId, status.ConversionsSent, status.ConversionsInFlight);
```

### The persistent process in an ASP.NET Core application

```csharp
var app = builder.Build();

app.Lifetime.ApplicationStarted.Register(() => GlobalSettings.StartPersistentRenderer());
app.Lifetime.ApplicationStopping.Register(() => GlobalSettings.StopPersistentRenderer());
```

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/html-to-pdf-rendering-modes.htm

## Parallel conversion of several HTML pages to PDF

To convert multiple HTML documents to PDF at once, run parallel tasks that call the asynchronous HTML to PDF methods of HiQPdf Next, `HtmlToPdf.ConvertUrlToMemoryAsync(String, CancellationToken)` for example. Then merge the PDFs obtained through `PdfMerge.AddPdf(Byte[], String)`, a method of the `PdfMerge` class. For the PDF it produces, the PdfMerge class lets you set security options, configure the PDF viewer preferences and apply a digital signature.

The 1 complete sample of this topic is in `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/convert-multiple-html-to-pdf-in-parallel.htm

## Rules that every sample here follows

- Do not reuse a converter instance: it is single use, a second call on it throws, so each conversion
  gets a newly created converter.
- Assign `Licensing.SerialNumber`, a static field, once per process and before any conversion takes place.
- Asynchronous variants exist for all conversion methods; their names end in `Async` and they take a `CancellationToken`.

## Code you can run

The samples above, ready to compile: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
