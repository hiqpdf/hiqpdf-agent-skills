---
name: hiqpdf-next-azure
description: "Host HiQPdf Next on Azure: Azure Functions and App Service, on Windows as well as Linux, plus AKS and Azure Container Apps. Explains how to size the plan, which system packages and runtime configuration Linux requires, and how deploying a container image removes every setup step at startup."
---

# HiQPdf Next: running on Azure

Applications hosted on Azure App Service, Azure Functions, Azure Container Apps and Azure Kubernetes Service can integrate the HiQPdf Next for .NET library to create PDF documents and process them.

Use the `HiQPdf.Next` namespace. Add a single NuGet package, the one built for your target platform, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

Supported hosts are 64-bit Azure App Service and Azure Functions, on Windows or Linux, and Linux containers. Windows
requires no additional setup. On Linux, four system packages are required by the HTML to PDF Converter. Install them when
the application starts, or deploy a container image that contains them; for production the documentation recommends the image.

## Choosing the plan size (per the documentation)
- Converting HTML to PDF takes much CPU and memory. On App Service Windows use at least **B1** when volume is low,
  **B2** to develop and **P1v3** or above in production; Free and Shared are unsuitable. On App Service Linux use F1 to
  test, B2 to develop and P1v3 or above in production.
- On Azure Functions use an **App Service plan or Premium**. **Neither the Consumption plan nor the Flex Consumption
  plan is suitable**. Linux requires B2 or more, with *Portable* as target runtime in the Visual Studio publish profile;
  Windows requires B1 or more.
- On Azure Container Apps give each replica **2 vCPUs and 4 GiB** or more. `--min-replicas 1` holds one replica ready.

## Windows: App Service and Functions
Add a reference to `HiQPdf.Next.Windows` (or to individual components), write `using HiQPdf.Next;` and publish. Nothing else needs configuring.

## Linux: App Service
Add a reference to `HiQPdf.Next.Linux`. Installed packages are lost when App Service restarts, so the **Startup Command**
(Portal > Configuration > Stack settings) must install them on each start, ahead of the dotnet command:
```
apt update && apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0 && dotnet MyApp.dll
```
The same can be done from code ahead of the first conversion:
```csharp
Installation.ConfigureRuntime(false, null, "apt update && apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0");
```
In production, prefer the recommended alternative: a container image built like the one for Container Apps
(`az webapp create ... --container-image-name myregistry.azurecr.io/pdf-app:1`, followed by `WEBSITES_PORT=8080`). It needs
neither a Startup Command nor runtime configuration in code.

## Linux: Azure Functions
When Visual Studio publishes a function app, the app runs from its package (`WEBSITE_RUN_FROM_PACKAGE=1`). Its application
folder is then read-only and its runtime files lack execute permission. Ahead of the first conversion, copy the runtime
somewhere writable. A call made later than that conversion has no effect until a restart:
```csharp
// HTML to PDF: installs the packages and copies the runtime to a writable location
Installation.ConfigureRuntime(true, null, "apt update && apt install -y libnss3 libatk-bridge2.0-0 libcairo2 libpango-1.0-0");
// PDF Processor (text, search, images)
PdfProcessorInstallation.ConfigureRuntime(true, null);
```
- For a function app that the Azure CLI created and `az functionapp deployment source config-zip` deployed, the
  extracted folder is where it runs. Call `Installation.ConfigureRuntime(false, null, "apt update && ...")` in that case.
  The PDF Processor works without configuration.
- For a function app deployed as a container image that starts from `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated10.0`
  and has the packages installed, the code requires no configuration. Production should use this setup, as recommended.

## AKS and Azure Container Apps
Start from `mcr.microsoft.com/dotnet/aspnet:10.0` and build a Linux image that contains the four packages, applies
`chmod +x` to the runtimes and listens on port 8080 (`ENV ASPNETCORE_URLS=http://+:8080`). Push the image to Azure
Container Registry, then create the application: `az containerapp create ... --ingress external --target-port 8080 --cpu 2 --memory 4Gi`.
The `ASPNETCORE_URLS` port and the `--target-port` value have to be equal. AKS takes this image too; read the
`hiqpdf-next-kubernetes` skill. `references/examples.md` contains the Dockerfile.

## Rules to follow
- Do not count on conversions working on the Free tier or on the Consumption or Flex Consumption plan.
- Take `Licensing.SerialNumber` from an App Setting (environment variable) and keep it out of the source.
- Give `HtmlLoadedTimeout` a realistic value. Outbound calls made by Azure to the converted site have to be permitted.

For an overview, see https://www.hiqpdf.com/hiqpdf-next-azure

- Azure App Service for Windows with HiQPdf Next for .NET: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-azure-app-service-windows.htm
- Azure Functions on Windows with HiQPdf Next for .NET: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-azure-function-windows.htm

## Azure App Service for Linux with HiQPdf Next for .NET

`references/examples.md` has the full code for the 5 samples of this topic.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-azure-app-service-linux.htm

## Azure Functions on Linux with HiQPdf Next for .NET

`references/examples.md` has the full code for the 14 samples of this topic.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-azure-function-linux.htm

## Azure Container Apps with HiQPdf Next for .NET

`references/examples.md` has the full code for the 7 samples of this topic.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-azure-container-apps.htm

## Rules for all the samples in this skill

- One converter instance serves one conversion. Build a new converter each time,
  since the same instance throws on its second call.
- The field `Licensing.SerialNumber` is static: the process sets it a single time, and no conversion may run before that.
- All conversion methods come with an asynchronous counterpart whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles at https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
