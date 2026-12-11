---
name: hiqpdf-next-docker
description: "Deploy HiQPdf Next inside Docker containers, Windows or Linux: which base images to take, the native dependencies that are required, how the Dockerfile is laid out, and how the ASP.NET demo is published."
---

# HiQPdf Next: running in Docker

This guide covers Docker on Linux: building a container for a published ASP.NET Core application that uses HiQPdf Next, and running it.

Types belong to the `HiQPdf.Next` namespace. Install the one NuGet package made for your target
platform, such as `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

`references/dockerfiles.md` has the documentation Dockerfiles, complete and ready to copy. Linux x64 and ARM64 files: Ubuntu 24.04 with ASP.NET Core 10, plus Debian 12 and Ubuntu 22.04 with ASP.NET Core 8. Windows files: Windows Server LTSC 2025 and 2022, plus Windows Server Core with the ASP.NET Core runtime.

## The pattern for a Linux container
1. Build the application for Linux with `dotnet publish -c Release -r linux-x64 -o publish` (alternatively `-r linux-arm64`). The app DLL and `hiqpdf_runtimes/` must sit in the root of the `publish` folder.
2. Start from any `mcr.microsoft.com/dotnet/aspnet:<version>` image; it is multi-arch and picks the host architecture by itself.
3. Add the four packages HTML to PDF depends on, copy `publish/`, apply `chmod +x` to the two native runtimes and expose the port.

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
RUN apt-get update && apt-get install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY publish/ .
RUN chmod +x /app/hiqpdf_runtimes/linux-x64/native/hiqpdf_loadhtml \
 && chmod +x /app/hiqpdf_runtimes/linux-x64/native/hiqpdf_pdfprocessor
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "MyApp.dll"]
```
```bash
docker build -t myapp .
docker run -d -p 8080:8080 --name myapp myapp
# ARM64 image built on an x64 host:
docker build --platform linux/arm64 -t myapp-arm64 .
docker run -d --platform linux/arm64 -p 8080:8080 myapp-arm64
```
On ARM64 the runtimes are in the `hiqpdf_runtimes/linux-arm64/native/` folder.

## The pattern for a Windows container
Start from `mcr.microsoft.com/dotnet/aspnet:10.0-windowsservercore-ltsc2025` (alternatively `8.0-windowsservercore-ltsc2022`), or from a Windows Server image whose Dockerfile installs the ASP.NET Core runtime. HiQPdf needs no dependencies installed. But **fonts are almost absent from Server Core images**: put the fonts of your documents into `C:\Windows\Fonts` and register them in the registry, as the reference Dockerfile shows.

## Rules when you generate a Dockerfile
- Keep the serial number out of the image and supply it through an environment variable (`Licensing.SerialNumber = Environment.GetEnvironmentVariable("HIQPDF_SERIAL_NUMBER")`).
- The two `chmod` lines and the four `apt` packages stay: the documented Dockerfiles need both.
- Install neither Chrome nor Chromium in the image, because the NuGet package contains the rendering engine of the application.

Documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-docker-on-linux.htm, https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-docker-on-windows.htm, https://www.hiqpdf.com/hiqpdf-next-docker

## Docker on Linux: publishing the HiQPdf Next ASP.NET Demo

Complete code of the 14 topic samples: `references/examples.md`.

Whole topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-docker-on-linux.htm

## Docker on Windows: publishing the HiQPdf Next ASP.NET Demo

This guide covers Docker on Windows: building a container for a published ASP.NET Core application that uses HiQPdf Next, and running it.

Complete code of the 9 topic samples: `references/examples.md`.

Whole topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-docker-on-windows.htm

## Rules common to the samples of this skill

- A converter works for a single conversion. Since a second call on an instance throws, create another
  converter each time you convert.
- The static field `Licensing.SerialNumber` receives its value a single time per process,
  before any conversion starts.
- Any conversion method also has an asynchronous form, whose name ends in `Async` and which
  takes a `CancellationToken`.

## Samples that run

Versions of the above samples that compile: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
