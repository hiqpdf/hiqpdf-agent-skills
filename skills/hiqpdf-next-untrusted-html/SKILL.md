---
name: hiqpdf-next-untrusted-html
description: "Restrict what HiQPdf Next may do while converting HTML received from users: BlockedHosts, LocalFilesEnabled, LocalhostEnabled, UncPathEnabled, MaxJsRedirects, HtmlLoadedTimeout, MaxPageCount, RunJavaScript, EnableSiteIsolation, and why EnableElevatedRendering, AllowInsecureContent, IgnoreCertificateErrors and DisableWebSecurity have to remain disabled. Consult it for SSRF topics and for resource limits."
---

# HiQPdf Next: untrusted HTML and how to convert it safely

Types belong to the `HiQPdf.Next` namespace. Install the one NuGet package made for your target
platform, such as `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Threats to expect

Pages are rendered by an actual Chromium engine. If the HTML string or the URL comes from a user, expect
the engine to run JavaScript, to reach internal hosts, to resolve `file://` references and to follow
links. The settings shown next are properties of `HtmlToPdf` and `HtmlToImage`; `PdfHtmlTemplate`
has them too, for headers, footers and stamps. Five of them, the browser security settings of
the second table, are also in `GlobalSettings.PersistentRenderer`, where they apply to the
shared engine process.

## Settings for a smaller attack surface

```csharp
var converter = new HtmlToPdf();

// Refuse requests to hosts the document must never reach, each written as it appears in the URLs
converter.BlockedHosts.Add("169.254.169.254");
converter.BlockedHosts.Add("metadata.google.internal");

// Keep the renderer away from the file system and from the machine itself
converter.LocalFilesEnabled = false;
converter.LocalhostEnabled = false;
converter.UncPathEnabled = false;
converter.EnableElevatedRendering = false;

// Bound the work a single document can cause
converter.HtmlLoadedTimeout = 20;
converter.WaitBeforeConvert = 0;
converter.MaxJsRedirects = 2;
converter.Document.MaxPageCount = 200;

byte[] pdf = converter.ConvertHtmlToMemory(untrustedHtml, null);
```

A `null` base URL prevents relative references from being resolved against a host of the caller's
choice. Blocking a host through `BlockedHosts` blocks its subdomains as well. Because hosts are matched
by name, the host names that resolve to an IP address remain reachable when only that IP address
is blocked.

## What to leave disabled for untrusted content

Controlled first-party pages are the intended use of these settings. Enabling any of them either switches
off a browser protection or hands the document access it has no use for.

| Setting | By default | Given up when it is on |
| --- | --- | --- |
| `DisableWebSecurity` | false | both CORS and the same-origin policy |
| `IgnoreCertificateErrors` | false | the TLS validation |
| `AllowInsecureContent` | false | blocking of mixed content |
| `EnableElevatedRendering` | true | when the application runs elevated on Windows, its elevated privileges |
| `LocalFilesEnabled` | true | the local files become accessible |
| `LocalhostEnabled` | true | the machine itself becomes accessible |
| `UncPathEnabled` | true | the network shares become accessible |

`EnableSiteIsolation` starts as false. When you set it to true, a page whose frames come from different sites
has those frames rendered in separate processes; this is how a browser isolates sites.

## Isolating conversions in processes

Assigning `GlobalSettings.HtmlRendererMode = HtmlRendererMode.ProcessPerConversion` puts each conversion
in a separate operating system process. If one document causes a crash or a hang, no other document
is affected. Every conversion then pays for an engine startup. That cost is usually justified when
the input is untrusted. For the difference in performance, read the skill on rendering modes.

`PersistentProcess` does not mix conversions either: each one has its own browser, its own private
context and, in it, its own cookies, cache and storage. Only the process is common to the conversions,
never the state.

## Rules common to the samples of this skill

- A converter works for a single conversion. Since a second call on an instance throws, create another
  converter each time you convert.
- The static field `Licensing.SerialNumber` receives its value a single time per process,
  before any conversion starts.
- Any conversion method also has an asynchronous form, whose name ends in `Async` and which
  takes a `CancellationToken`.
