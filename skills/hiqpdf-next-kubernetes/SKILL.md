---
name: hiqpdf-next-kubernetes
description: "Deploy HiQPdf Next to Kubernetes: a single Linux container image plus a single standard manifest with a Deployment and a Service that works on Azure Kubernetes Service (AKS), Amazon EKS and Google Kubernetes Engine (GKE), including resource requests and limits, access to the registry and troubleshooting."
---

# HiQPdf Next in Kubernetes

Kubernetes clusters can host applications that integrate HiQPdf Next for .NET, a library for creating and processing PDF documents.

All types are in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package
to install: `HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Image and manifest
Reuse the Linux ASP.NET Core image from the `hiqpdf-next-docker` and `hiqpdf-next-azure` skills: it holds the four HTML
to PDF packages, applies `chmod +x` to the runtimes and uses port 8080. The first request to a new pod is already
converted. Because the manifest has standard resources only, AKS, EKS and GKE share it, apart from the image address:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pdf-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pdf-app
  template:
    metadata:
      labels:
        app: pdf-app
    spec:
      containers:
      - name: pdf-app
        image: myregistry.azurecr.io/pdf-app:1
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            memory: 4Gi
```
A `Service` of the `LoadBalancer` type, going from port 80 to `targetPort: 8080`, completes it (full file: `references/examples.md`).

- For complex documents, 4 GiB as memory limit is enough. Request CPU moderately: system pods take part of
  a 2 vCPU node, and asking for a full vCPU may leave no node for the pod.
- Node size: tests run on 2 vCPUs, production wants 4 vCPUs or more (`Standard_D4s_v3`, `m5.xlarge`, `n2-standard-4`).
- Pulling from the registry: AKS takes `--attach-acr`; on EKS, managed node groups read the ECR repositories of
  the account; on GKE, the node pool service account must hold the Artifact Registry Reader role.

## Troubleshooting the deployment
- `Pending` together with `Insufficient cpu`: request less CPU, or bring in larger nodes.
- `ImagePullBackOff`: the image address is wrong, or registry access is missing.
- Connections refused although the pod runs: set the Service `targetPort` to the port from `ASPNETCORE_URLS`.

## Deployment rules
- Put the serial number in a Kubernetes Secret and feed it in as an environment variable.
- Scaling: `kubectl scale deployment/pdf-app --replicas=N`. A converter of its own runs in each pod.

## Kubernetes with HiQPdf Next for .NET

The 7 samples of this topic are printed in full in `references/examples.md`.

Documentation page of this topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/publish-to-kubernetes.htm

## Rules for every sample

- One converter instance does one conversion. Make a new converter each time,
  because a second call on a used instance throws.
- Set the static field `Licensing.SerialNumber` a single time per process, ahead of any conversion.
- Each conversion method also exists in an asynchronous form whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
