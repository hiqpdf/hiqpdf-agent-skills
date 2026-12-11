---
name: hiqpdf-next-google-cloud
description: "Host HiQPdf Next on Google Cloud: Google Kubernetes Engine and Cloud Run services built on a Linux container image kept in Artifact Registry, in the first or the second generation execution environment. Covers the Dockerfile, sizing, timeouts and the CPU allocated to PDF conversion."
---

# HiQPdf Next: running on Google Cloud

Applications hosted in Google Cloud Run and Google Kubernetes Engine can integrate the HiQPdf Next for .NET library to create PDF documents and process them.

Use the `HiQPdf.Next` namespace. Add the one NuGet package that matches your target platform, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Running in Cloud Run
- Base the image on `mcr.microsoft.com/dotnet/aspnet:10.0` (or `8.0`). Add the four packages of HTML to PDF (`libnss3
  libatk-bridge2.0-0 libcairo2 libpango-1.0-0`), the publish folder and `chmod +x` for the runtimes. Make it listen on 8080,
  since by default Cloud Run sends requests to that port. Cloud Run executes x86_64 images, so build with `docker build --platform linux/amd64`.
- Upload the image with a push to Artifact Registry, where a Docker repository holds it (`REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/IMAGE:TAG`).
- To deploy, run `gcloud run deploy ... --memory 2Gi --cpu 2 --timeout 300 --execution-environment gen2`.
  Allocate no less than the recommended 2 vCPUs and 2 GiB. Conversion is faster in the second generation environment.
- CPU is given only during request handling. A conversion that continues in a background task once the response is
  sent requires `--no-cpu-throttling`.
- A new instance answers its first request more slowly, since that request starts the converter too.

## Running in Google Kubernetes Engine
GKE takes this image unchanged when you apply the standard manifest from the `hiqpdf-next-kubernetes` skill. To pull the
image, the service account of the node pool must hold the Artifact Registry Reader role. If the pull events show
403 Forbidden, that role is missing.

## Rules to follow
- Keep the serial number out of the image. Supply it through a Secret Manager secret or an environment variable.
- When the deployment reports the container as not listening on the expected port, either pass `--port` or make
  `ASPNETCORE_URLS` in the Dockerfile agree with the service port.

For an overview, see https://www.hiqpdf.com/hiqpdf-next-google-cloud

## Google Cloud Run with HiQPdf Next for .NET

Full code of the 7 topic samples: `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-google-cloud-run.htm

## Rules for all the samples in this skill

- One converter instance serves one conversion. Build a new converter each time,
  since the same instance throws on its second call.
- The static field `Licensing.SerialNumber` gets its value a single time per process, ahead of every conversion.
- All conversion methods come with an asynchronous counterpart whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

The same samples, ready to compile: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
