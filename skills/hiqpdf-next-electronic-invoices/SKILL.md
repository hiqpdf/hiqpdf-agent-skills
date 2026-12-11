---
name: hiqpdf-next-electronic-invoices
description: "Produce Factur-X, ZUGFeRD and XRechnung electronic invoices and Order-X electronic orders with HiQPdf Next: the result is a PDF/A-3 document whose visible invoice comes from HTML or from a Word document and which has the invoice XML embedded; every profile and document type is covered (credit notes, corrected and self-billed invoices), PDF/UA-1 makes it accessible, and the invoice is built from HTML, from Word or from code or is added to an existing PDF/A-3."
---

# HiQPdf Next: electronic invoices

With the HiQPdf HTML to PDF Converter you can produce electronic invoices in the Factur-X format and in the ZUGFeRD format, the XRechnung profile included, as well as electronic orders in the Order-X format. Such an invoice is a PDF/A-3 document. A person reads the invoice on its page, and accounting software automatically reads the same invoice from an XML file that the document carries.

The namespace is `HiQPdf.Next`. For the target platform, install one NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`.

## Types in this skill

- **`ElectronicInvoice`**: An electronic invoice in Factur-X / ZUGFeRD (a credit note, a corrected invoice or one of the other invoice types as well) or an electronic order in Order-X. It is the XML, written in the UN/CEFACT Cross Industry syntax, that goes into a PDF/A-3 document along with the identification metadata that the receiving software searches for. Get an instance from ElectronicInvoice.FromXml, ElectronicInvoice.FromXml or ElectronicInvoice.FromFile and hand it to AddElectronicInvoice, which exists on the document options of HTML to PDF, on the PDF document and on the PDF editor. The XML supplies the profile, the document number and the document type. When the invoice must be an accessible PDF/UA-1 document too, generate it with PdfStandard.PdfUa1PdfA3a
- **`ElectronicInvoiceProfile`**: The profile that an electronic invoice in Factur-X / ZUGFeRD or an electronic order in Order-X has. It comes from the guideline identifier in the XML, and it determines what share of the document is carried by the XML
- **`ElectronicDocumentType`**: The kind of electronic document. It is taken from the document type code (UNTDID 1001) found in the invoice XML of Factur-X / ZUGFeRD or in the order XML of Order-X

In all there are 3 types with 32 public members. `references/api.md` lists every member together with
the summary shipped for it; when a member name is missing from that list, do not guess it.

## An invoice built from HTML

```csharp
ElectronicInvoice invoice = ElectronicInvoice.FromFile("factur-x.xml");   // or FromXml(byte[]) / FromXml(string)

var converter = new HtmlToPdf();
converter.Document.PdfStandard = PdfStandard.PdfA3b;           // PdfA3b, PdfA3u, PdfA3a or PdfUa1PdfA3a
converter.Document.AddElectronicInvoice(invoice);
byte[] pdf = converter.ConvertHtmlToMemory(invoiceHtml, baseUrl);
```

- The XML is the source of the profile, the document type and the number, which you get through `invoice.Profile`,
  `invoice.DocumentType`, `invoice.InvoiceNumber` and `invoice.IsOrder`. No other setting is required, and the library embeds the XML without changing it.
- The invoice profiles are `Minimum`, `BasicWL`, `Basic`, `EN16931` (ZUGFeRD COMFORT), `Extended` and `XRechnung`; the order
  profiles are `OrderXBasic`, `OrderXComfort` and `OrderXExtended`. There is no support for UBL invoices or for ZUGFeRD 1.0.
- PDF/A-3 is mandatory for the document. For invoices that go to consumers, `PdfStandard.PdfUa1PdfA3a` also makes the
  invoice page accessible; in that case write the HTML with headings, with table header cells and with alternate text on the images.
- The default of `Relationship` is `PdfAttachmentRelationship.Alternative`. MINIMUM and BASIC WL get attached as `Data` in every case.
- A document takes one electronic invoice. To add other attachments, call `Document.AddFileAttachment`.
- To show the reader the XML, set `Viewer.PageMode = PdfPageMode.Attachments`, which opens the Attachments panel.
- `AddElectronicInvoice` is also a method of `PdfDocument`, for documents created from code, and of `PdfEditor`,
  for an existing document that already is PDF/A-3. The document options of the Word, Excel, RTF and Markdown
  converters have it as well: there the invoice page comes from a document, and `PdfStandard` on the same options is set to a PDF/A-3 level.
- The same converter can also add a digital signature, and the PDF/A-3 conformance of the document is kept.

## Creating Electronic Invoices in Factur-X, ZUGFeRD and XRechnung

This topic has 1 sample, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-electronic-invoice-pdf.htm

## Electronic Invoices from a Word Document

Starting from a Word document, the Word to PDF Converter produces electronic invoices in the Factur-X and the ZUGFeRD format, with the XRechnung profile among them, and electronic orders in the Order-X format. The PDF/A-3 document that makes up an electronic invoice has a page on which a person reads the invoice, and it holds an XML file from which accounting software reads the same invoice automatically. The visible page is taken from the Word document, and the invoice XML is embedded unchanged.

This topic has 1 sample, complete in `references/examples.md`.

Topic page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-electronic-invoices-from-word.htm

## What holds for all the samples of this skill

- A converter instance serves one conversion only: the second call on it throws,
  so create a new converter each time.
- The static field `Licensing.SerialNumber` gets its value one time per process, ahead of any conversion.
- For each conversion method there is an asynchronous variant; its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
