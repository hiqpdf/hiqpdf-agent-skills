---
name: hiqpdf-next-aws
description: "Deploy HiQPdf Next to AWS: covers Elastic Beanstalk on Linux (Amazon Linux 2023, on x86_64 and on Graviton) and on Windows Server, AWS Lambda with a container image, Amazon ECS on Fargate and Amazon EKS, together with the configuration files, the Dockerfiles, the sizing and the limits that affect PDF conversion."
---

# HiQPdf Next on AWS

Applications that run in AWS Elastic Beanstalk, in AWS Lambda, in Amazon ECS on AWS Fargate or in Amazon EKS can integrate the HiQPdf Next for .NET library and create and process PDF documents with it.

The namespace is `HiQPdf.Next`. For the target platform, install one NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Linux on Elastic Beanstalk
Choose the .NET platform for Linux, built on Amazon Linux 2023, for x86_64 or arm64 (on Graviton reference `HiQPdf.Next.Linux.Arm64`).
Add two files to the project root and copy them to the publish folder:
- `.ebextensions/hiqpdf.config`: `packages: yum:` lists `nss`, `at-spi2-atk`, `cairo`, `pango` and the DejaVu font packages,
  a fontconfig file maps sans-serif to DejaVu Sans, and `container_commands` run `chmod +x` on the two runtimes
  in `hiqpdf_runtimes/linux-x64/native/` (`linux-arm64` for Graviton). Indentation must be spaces.
- `.platform/nginx/conf.d/hiqpdf.conf`: long conversions and uploads need `proxy_read_timeout 300;` and
  `client_max_body_size 50M;`, because nginx defaults to 60 seconds and 1 MB.
```xml
<ItemGroup>
  <None Include=".ebextensions\**" CopyToPublishDirectory="PreserveNewest" />
  <None Include=".platform\**" CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```
Run `dotnet publish -c Release -r linux-x64 --self-contained false -o publish`, then zip the publish folder content so that
it sits at the archive root; a Procfile is not required. An archive with backslashes in its paths is not extracted.

## Windows on Elastic Beanstalk
The platform ".NET on Windows Server" (IIS 10 with Windows Server 2022 or 2025) needs no installation. Publish for `win-x64`
and zip the publish folder content into `site.zip`. The application bundle is another zip: `site.zip` plus an
`aws-windows-deployment-manifest.json`, which declares the site under `aspNetCoreWeb` by `"appBundle": "site.zip"`.

## AWS Lambda
A zip deployment is limited to 250 MB and the HTML to PDF runtime exceeds that, so deploy the function as a **container image**.
Base it on `public.ecr.aws/lambda/dotnet:10` (or `:8`), run `dnf install -y nss at-spi2-atk cairo pango` and add fonts, copy the
publish folder to `${LAMBDA_TASK_ROOT}` and apply `chmod +x` to the runtime. Lambda can write to `/tmp` only, which
the documented Dockerfile takes care of.
- Because Lambda accepts single-manifest images, the build command is `docker build --platform linux/amd64 --provenance=false --sbom=false`.
  For an arm64 function, reference `HiQPdf.Next.HtmlToPdf.Linux.Arm64` and set `linux/arm64` as the build platform.
- Set the memory to **at least 2048 MB**, as CPU grows with memory, and the timeout to **at least 2 minutes**, as the first
  request to a new execution environment starts the converter too. A newly created function has 128 MB and 3 seconds.
- A response cannot exceed 6 MB, and a binary body is sent as base64. This leaves room for a PDF of about 4.5 MB at most.
  Use Amazon S3 to return a document that is larger.

## Amazon ECS Running on Fargate
Build a Linux image on `mcr.microsoft.com/dotnet/aspnet:10.0` with the four packages (`libnss3 libatk-bridge2.0-0 libcairo2
libpango-1.0-0`) and the `chmod +x` lines. The application in it listens on 8080, and the image is pushed to Amazon ECR.
In the task definition, ask for a minimum of **2 vCPUs ("cpu": "2048") and 4 GB ("memory": "4096")** and send the logs to CloudWatch.
In production, put the ECS service behind an Application Load Balancer. EKS uses the same image; the `hiqpdf-next-kubernetes` skill describes it.

## Rules to follow
- A zip archive is never the way to deploy the HTML to PDF Converter to Lambda.
- Keep the serial number out of the image and out of the bundle; supply it through an environment variable or a secret.
- A publish folder that was created on Windows has lost the execute permissions, so do not remove the `chmod +x` steps.

Page with the overview: https://www.hiqpdf.com/hiqpdf-next-aws

## AWS Elastic Beanstalk on Linux with HiQPdf Next for .NET

This topic has 4 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-aws-elastic-beanstalk-linux.htm

## AWS Elastic Beanstalk on Windows with HiQPdf Next for .NET

This topic has 2 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-aws-elastic-beanstalk-windows.htm

## AWS Lambda with HiQPdf Next for .NET

This topic has 7 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-aws-lambda.htm

## Amazon ECS on AWS Fargate with HiQPdf Next for .NET

This topic has 9 samples, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-amazon-ecs.htm

## What holds for all the samples of this skill

- A converter instance serves one conversion only: the second call on it throws,
  so create a new converter each time.
- The static field `Licensing.SerialNumber` gets its value one time per process, ahead of any conversion.
- For each conversion method there is an asynchronous variant; its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
