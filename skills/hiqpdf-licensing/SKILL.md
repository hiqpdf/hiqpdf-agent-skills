---
name: hiqpdf-licensing
description: "Set the HiQPdf Next serial number in a .NET application and choose a HiQPdf license: the static Licensing.SerialNumber field, demo mode and its evaluation message, the Startup, Developer, Team and Enterprise licenses counted by developer seats, what the first year includes and how a license is renewed."
---

# HiQPdf Next: serial number and license types

A HiQPdf Next library without a serial number works in demo mode: every document and image it creates carries an evaluation message. The library leaves demo mode when the application sets the serial number received after the purchase.

Namespace `HiQPdf.Next`. Install one NuGet package for the target platform, for example
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types covered here

- **`Licensing`**: Manages the license settings for the library tools

1 types, 1 public members. The complete member list with the shipped
summaries is in `references/api.md`; do not guess member names that are not there.

## Setting the serial number

```csharp
using HiQPdf.Next;

// Once, when the application starts, before the first conversion.
// Without this line the library runs in demo mode.
Licensing.SerialNumber = "your-serial-number";
```

- `Licensing.SerialNumber` is a static field. One assignment covers every converter and every PDF tool of the process.
- Assign it at startup: in `Program.cs` of an ASP.NET Core application, in the static constructor of a service class, or at the top of `Main`.
- Read the value from configuration, an environment variable or a secret store. Do not write a real serial number in source code that is committed, and never invent one.
- The converters have no serial number property of their own. Code that sets a serial number on a converter object is written for another product or for the Classic library.

## License types

The software is licensed per developer seat. A developer seat gives one programmer the right to work with the component. The types differ by the number of seats and, for the Startup License, by the number of applications.

| License | Developer seats | Applications | Technical support in the first year |
|---|---|---|---|
| Startup License | 1 | a single application owned by your company | Developer Technical Support, 48-hour response time |
| Developer License | 1 | unlimited, owned by your company | Developer Technical Support, 48-hour response time |
| Team License | up to 5 | unlimited, owned by your company | Developer Technical Support, 48-hour response time |
| Enterprise License | unlimited | unlimited, owned by your company | Enterprise Technical Support, 24-hour response time, access to development builds and hotfixes between public releases |

What all four have in common:

- The license is perpetual. A purchased license never expires.
- No runtime or deployment royalties are charged for the applications that use the component.
- Software upgrades and technical support are included for the first year.

An Evaluation License is what you have before the purchase. It serves only to evaluate the software, and the PDF documents it produces contain a stamp that makes them unsuitable for production. To evaluate in a real production environment, ask the sales department for a Developer License valid for 30 days.

## Renewal

After the first year a license can be renewed for one more year at a discounted price. The renewal gives the right to use the latest versions of the software and to receive support.

## Purchase

The purchase links are on https://www.hiqpdf.com/purchase. After the purchase you receive the serial number to set in `Licensing.SerialNumber`. For prices, quotes and the 30-day license, send the reader to that page; do not quote prices from memory.

## Which license for which case

- One programmer, one application: Startup License.
- One programmer, several applications: Developer License.
- A team of two to five programmers: Team License.
- More than five programmers, or the need for the 24-hour response time and for hotfixes: Enterprise License.
- An application deployed on several servers, in containers or behind a load balancer: the licenses count developer seats, and no runtime or deployment royalties are charged.

## Licensing topics of the documentation

- Overview: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/licensing-overview.htm
- License types: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/license-types.htm
- Purchasing: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/license-purchase.htm
- Installation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/install-license.htm
- Renewal: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/license-renewal.htm

All the samples of the installation topic: `references/examples.md`.

## Runnable code

Projects that build and run, with the serial number read from the `HIQPDF_SERIAL_NUMBER` environment variable: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/quickstarts
