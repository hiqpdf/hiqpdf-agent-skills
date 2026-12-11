---
name: hiqpdf-next-pdf-redaction
description: "Redact PDF documents that already exist, permanently, from .NET code through HiQPdf Next PdfRedactor: delete text located with a search or a regular expression, personal data (email addresses, phone numbers, IBANs, payment card numbers), page areas and entire pages; cover them using a fill color, an overlay text or an image; strip hidden content, metadata, scripts and attachments; mark with redaction annotations ahead of a review; read the redaction result."
---

# HiQPdf Next: redacting PDF documents

Use the `PdfRedactor` class to delete for good the text, the images and the graphics that lie in chosen areas of a PDF document that already exists. A search over every page locates the texts to delete. Personal data, for example email addresses, phone numbers, bank accounts and payment card numbers, is recognized from its structure. A fill color and an overlay text then cover each redacted area. Content hidden under a shape drawn over a page can still be recovered; content deleted this way cannot be recovered from the saved document.

The namespace is `HiQPdf.Next`. Every target platform has its own NuGet package, such as
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`; install a single one of them.

## Types in this skill

- **`PdfRedactor`**: Deletes text, images and graphics inside page areas of a PDF document. Covering is not all it does, because the area content leaves the document: selecting, copying or extracting a text of the area is no longer possible, and image pixels within the area get replaced. You define areas as rectangles or as entire pages, obtain them from a search for text or for personal data in the document, or take them from the redaction annotations the document contains. A color, an image and an overlay text may cover every area. Document metadata and hidden content can also be deleted
- **`PdfRedactionArea`**: A page area whose content PdfRedactor deletes. Its measurements are in points and start at the top left corner of the displayed page
- **`PdfRedactionResult`**: Lists what the redaction took out of the document. Read it from PdfRedactor.Result once the document has been saved
- **`PdfPersonalDataTypes`**: The categories of personal data that PdfRedactor.FindPersonalData can locate. Several values may be combined
- **`PdfTextMatch`**: A text that PdfRedactor.FindText or PdfRedactor.FindPersonalData located on a page. It carries the areas the text covers, one area per line, in points counted from the top left corner of the page as displayed

This skill covers 5 types with 71 public members. For every member and its shipped
summary, read `references/api.md`. When a member name is missing from that file, never guess it.

## The steps of a redaction

1. Open the document with `new PdfRedactor(pdfBytes)` or with a file path. Pass the password too if the document is protected.
2. Select the content to delete. `RedactText` takes a text or a regular expression, `RedactPersonalData` takes personal data,
   `AddRedaction` takes a page area or the matches that `FindText` returned, `RedactPage` and `RedactPages` take pages,
   and `AddRedactionAnnotations` takes the redaction annotations found in a reviewed document.
3. If you want, set how redacted areas look: `FillColor` (its default is black, and null keeps the area empty),
   `OverlayText`, `OverlayTextColor`, `OverlayFontSize`, `RepeatOverlayText` and `SetOverlayImage`. For a single area, a
   `PdfRedactionArea` may replace these settings.
4. If you want, strip other parts of the document too: `RemoveHiddenContent`, `RemoveMetadata`, `RemoveJavaScript` and
   `RemoveEmbeddedFiles`. `RemoveIntersectingAnnotations` is enabled unless you turn it off.
5. Call `Save` or `SaveToFile` to carry out the redactions. Afterwards `Result` tells what was deleted.

To review matches before anything is marked, call `FindText` or `FindPersonalData`: both only return `PdfTextMatch`
objects. To review in a PDF viewer, call `SaveRedactionMarks`, which writes the marks as redaction annotations and
deletes no content. Later, `AddRedactionAnnotations` redacts the document that was reviewed. One redactor can save only
one time, so each document needs a new redactor. In a signed document, any signature that stops matching once the
content is redacted is dropped (`PdfRedactionResult.RemovedSignatures`).

## Text and Personal Data Redaction in PDF

### Text Redaction

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);

// Every occurrence of a name, as a whole word
pdfRedactor.RedactText("Jane Smith", false, true);

// The texts that match a regular expression, for example the customer numbers
pdfRedactor.RedactText(new Regex(@"C-\d{4}-\d{5}"));

byte[] redactedPdf = pdfRedactor.Save();
```

### Personal Data Redaction

```csharp
// All the email addresses, phone numbers and bank accounts
pdfRedactor.RedactPersonalData(PdfPersonalDataTypes.EmailAddress | PdfPersonalDataTypes.PhoneNumber |
    PdfPersonalDataTypes.Iban);

// The payment card numbers found, reviewed one by one
foreach (PdfTextMatch match in pdfRedactor.FindPersonalData(PdfPersonalDataTypes.PaymentCardNumber))
{
    if (match.PageNumber == 1)
        pdfRedactor.AddRedaction(match);
}
```

### Marks Saved for a Review

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);
pdfRedactor.RedactText("Jane Smith", false, true);
pdfRedactor.RedactPersonalData(PdfPersonalDataTypes.All);
// The document with the redaction marks, to review before the content is removed
byte[] markedPdf = pdfRedactor.SaveRedactionMarks();
```

This topic has 4 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/redact-text-and-personal-data-in-pdf.htm

## Area and Page Redaction in PDF

With the `PdfRedactor` class you can delete for good what chosen areas and pages of a PDF document that already exists contain. Text, images and graphics that lie inside an area are deleted. Content that lies only partly inside is cut where the area ends, which keeps the text characters and image pixels beyond the boundary. Afterwards a fill color, an image and an overlay text cover the area.

### Area Redaction

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);

// The payment details table of the first page
pdfRedactor.AddRedaction(1, new PdfRectangleF(36, 288, 525, 62));

// The signature, covered with an image that keeps its aspect ratio
PdfRedactionArea signatureArea = pdfRedactor.AddRedaction(1, new PdfRectangleF(50, 505, 200, 60));
signatureArea.SetOverlayImage(System.IO.File.ReadAllBytes("Redacted_Stamp.png"), true);

byte[] redactedPdf = pdfRedactor.Save();
```

### Page Redaction

```csharp
// The second page loses all its content and receives its own overlay text
PdfRedactionArea pageArea = pdfRedactor.RedactPage(2);
pageArea.OverlayText = "PAGE REMOVED";
pageArea.OverlayFontSize = 24;
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/redact-areas-and-pages-in-pdf.htm

## Redaction Annotations Applied in PDF

A redaction annotation marks an area of a PDF document that has to be redacted while its content still stays in place. Such marks are made in a PDF viewer during a review, or by `PdfRedactor.SaveRedactionMarks`. To apply the annotations, use the `PdfRedactor` class. It deletes for good what every marked area contains, covers the area using the fill color and overlay text taken from the annotation, and leaves no annotations in the saved document.

### Applying the Annotations

```csharp
using PdfRedactor pdfRedactor = new PdfRedactor(inputPdfBytes, password);

// The areas marked in a PDF viewer
int markedCount = pdfRedactor.AddRedactionAnnotations();

// Other redactions can be added to the same operation
pdfRedactor.RedactPersonalData(PdfPersonalDataTypes.All);

byte[] redactedPdf = pdfRedactor.Save();
```

### Producing the Marks

```csharp
// First step: the marks, saved for a review
using (PdfRedactor marker = new PdfRedactor(inputPdfBytes, password))
{
    marker.OverlayText = "REDACTED";
    marker.RedactPersonalData(PdfPersonalDataTypes.All);
    marker.SaveRedactionMarksToFile("Document_with_Redaction_Marks.pdf");
}

// Second step: the reviewed marks, applied
using (PdfRedactor pdfRedactor = new PdfRedactor("Document_with_Redaction_Marks.pdf"))
{
    pdfRedactor.AddRedactionAnnotations();
    pdfRedactor.SaveToFile("Redacted_Document.pdf");
}
```

This topic has 3 samples, and `references/examples.md` holds each one in full.

Online page for the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/apply-redaction-annotations-in-pdf.htm

## Rules for all the samples in this skill

- A converter instance works for one conversion only. For each conversion, construct a fresh converter,
  because calling the same instance a second time throws.
- The `Licensing.SerialNumber` field is static. Assign it a single time in each process, ahead of the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles at https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
