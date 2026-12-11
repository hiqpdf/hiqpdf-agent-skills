---
name: hiqpdf-next-pdf-attachments
description: "Embed files in a PDF using HiQPdf Next: attachments at document level, attachment annotations that can be clicked, MIME types, icons for attachments, plus the relationship values of PDF/A-3 and PDF/A-4f (Data, Source, Alternative, Supplement) that hybrid documents like electronic invoices need."
---

# HiQPdf Next: attached and embedded files

Any file can be embedded by HiQPdf HTML to PDF Converter directly in the PDF it generates, as an attachment at document level. The viewer lists such files in its Attachments panel, and they are carried inside the document. Access to the original source files is therefore not needed by the person who receives the PDF.

The namespace is `HiQPdf.Next`. One NuGet package has to be installed, chosen by target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types in this skill

- **`PdfFileAttachment`**: A file that is attached to a PDF document. PDF viewers show the attachment in the Attachments panel of the document. When a clickable icon on a given page is wanted too, choose PdfFileAttachmentAnnotation in its place. To get an instance, call one of the static factory methods (PdfFileAttachment.FromBytes, PdfFileAttachment.FromFile, PdfFileAttachment.FromExternalPath, PdfFileAttachment.FromUrl); the instance is then given to AddFileAttachment of the document, the editor, the merger or the HTML to PDF document options
- **`PdfFileAttachmentAnnotation`**: A file attachment shown on a given page of the PDF as an icon that can be clicked. A click on the icon opens the attached file or extracts it. With PdfFileAttachmentAnnotation.AddToAttachmentsPanel set to true, the Attachments panel lists the file as well. To get an instance, call one of the static factory methods (PdfFileAttachmentAnnotation.FromBytes, PdfFileAttachmentAnnotation.FromFile, PdfFileAttachmentAnnotation.FromExternalPath, PdfFileAttachmentAnnotation.FromUrl); the instance is then given to AddFileAttachmentAnnotation of the document, the editor or the merger
- **`PdfAttachmentIcon`**: The icon that a PDF page shows for an attachment annotation
- **`PdfAttachmentRelationship`**: How an attached file relates to the PDF document that hosts it, as the PDF/A-3 and PDF/A-4 specifications define it

Types: 4. Public members: 35. For each member and its shipped summary, read
`references/api.md`. A member name that is missing from that file must not be guessed.

## Adding attachments to a generated PDF

### Embedding data held in memory with FromBytes

```csharp
byte[] xmlBytes = Encoding.UTF8.GetBytes(BuildSampleXml());
var xmlAttachment = PdfFileAttachment.FromBytes(xmlBytes, "data.xml");
xmlAttachment.MimeType = "application/xml";
xmlAttachment.Description = "Source XML data";
xmlAttachment.Relationship = PdfAttachmentRelationship.Source;

htmlToPdfConverter.Document.AddFileAttachment(xmlAttachment);
```

### Embedding a file stored on disk with FromFile

```csharp
string alphabetFilePath = Path.Combine(GetDemoTextsPath(), "Alphabet.txt");
var textAttachment = PdfFileAttachment.FromFile(alphabetFilePath);
textAttachment.MimeType = "text/plain";
textAttachment.Description = "Sample alphabet text";

htmlToPdfConverter.Document.AddFileAttachment(textAttachment);
```

`references/examples.md` has the full code for this topic (samples: 3).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-attachments-to-generated-pdf.htm

## Adding file attachments to a loaded PDF

With the `PdfEditor` class, new content goes into an existing PDF and the remainder of the document is not rewritten. To create the editor, pass the bytes or the file path of the source PDF, plus a password when one is needed. The editor takes over the standard that the source document claims and the geometry its pages already have. Use the dedicated Add methods to put content at absolute coordinates in a page. For the methods that draw page content, AddText, AddImage or AddHtml for example, the first argument is the number of the target page. When content is too large for the page, it goes on in the following pages of the document if the element is set to continue, or in pages inserted after the current one if InsertContinuationPages is true. Call `PdfEditor.Save` to get the modified PDF.

### Attachments at document level

```csharp
byte[] xmlBytes = Encoding.UTF8.GetBytes(BuildSampleXml());
var xmlAttachment = PdfFileAttachment.FromBytes(xmlBytes, "data.xml");
xmlAttachment.MimeType = "application/xml";
xmlAttachment.Description = "Source XML data";
xmlAttachment.Relationship = PdfAttachmentRelationship.Source;
pdfEditor.AddFileAttachment(xmlAttachment);
```

### Annotations at page level

```csharp
byte[] csvBytes = Encoding.UTF8.GetBytes(BuildSampleCsv());
var ann = PdfFileAttachmentAnnotation.FromBytes(
    csvBytes, "inventory.csv", pageNumber: 1, x: 30, y: 200);
ann.MimeType = "text/csv";
ann.Description = "Inline CSV inventory data";
ann.TooltipText = "Click to open inventory.csv";
ann.Icon = PdfAttachmentIcon.Paperclip;
// AddToAttachmentsPanel stays at the default false. Adobe Reader picks
// up the annotation and lists the file in the panel anyway. Setting true
// would produce a duplicate entry.
pdfEditor.AddFileAttachmentAnnotation(ann);
```

`references/examples.md` has the full code for this topic (samples: 3).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-file-attachments-to-existing-pdf.htm

## Creating PDF documents that have file attachments

When a PDF is built from scratch with `PdfDocument`, any files can be embedded in it next to the rendered content. Two mechanisms that complement each other are offered by the library for this.

### Attachments at document level

```csharp
byte[] xmlBytes = Encoding.UTF8.GetBytes(BuildSampleXml());
var xmlAttachment = PdfFileAttachment.FromBytes(xmlBytes, "data.xml");
xmlAttachment.MimeType = "application/xml";
xmlAttachment.Description = "Source XML data";
xmlAttachment.Relationship = PdfAttachmentRelationship.Source;
pdfDocument.AddFileAttachment(xmlAttachment);
```

```csharp
string alphabetFilePath = Path.Combine(GetDemoTextsPath(), "Alphabet.txt");
var textAttachment = PdfFileAttachment.FromFile(alphabetFilePath);
textAttachment.MimeType = "text/plain";
textAttachment.Description = "Sample alphabet text";
pdfDocument.AddFileAttachment(textAttachment);
```

`references/examples.md` has the full code for this topic (samples: 4).

Documentation page: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/create-pdf-documents-with-file-attachments.htm

## Rules for all the samples of this skill

- A converter instance can be used only once. For each conversion create a new converter,
  because calling the same instance a second time throws.
- Assign the static field `Licensing.SerialNumber` one time in each process, and do it before any conversion runs.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a `CancellationToken`.

## Code you can run

Versions of the above samples that compile are at: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
