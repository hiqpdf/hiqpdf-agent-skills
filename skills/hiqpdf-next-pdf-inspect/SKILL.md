---
name: hiqpdf-next-pdf-inspect
description: "Examine a PDF that already exists before HiQPdf Next processes it: the PDF version, how many pages it has and their page boxes, tagged, linearized or signed state, presence of embedded files, JavaScript or a form, permission flags and encryption, signature metadata, viewer preferences and document information as stored in the file, form fields, open action and bookmarks."
---

# HiQPdf Next: examining a received PDF

The namespace is `HiQPdf.Next`. Pick the NuGet package of the platform you target, one package only;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Types described in this skill

- **`PdfPageInfo`**: What is known about one page once a document is loaded: size, rotation, boxes. Points are the unit of the dimensions, and box positions count from the top left corner of the page media box
- **`PdfSecurityInfo`**: Data about security that was pulled from a loaded PDF document, namely the encryption status, the flags for permissions and details on the encryption algorithm
- **`PdfSignatureInfo`**: Data about digital signatures that was pulled from a loaded PDF document. You get the presence of signatures and their metadata. You do NOT get a validation of cryptographic integrity, of certificate trust chains, or of timestamp validity. Cryptographic verification is the job of a dedicated validator
- **`PdfCertificationLevel`**: Levels at which a PDF can be certified

In total: 4 types, 29 public members. Look up members in `references/api.md`, which has the full list and
the shipped summaries; never guess a member name missing from it.

## Check a PDF before working on it

Open the existing document with `PdfEditor` to find out what it is while nothing has been changed yet.
No call in this section modifies the file; call `Save` only on purpose.

```csharp
using var editor = new PdfEditor(pdfBytes, null);   // the owner password of a protected PDF, or null

int pages = editor.PageCount;
string version = editor.PdfVersion;

bool tagged = editor.IsTaggedPdf;
bool signed = editor.IsSigned;
bool linearized = editor.IsLinearized;
bool hasForm = editor.ContainsForm;
bool hasScript = editor.ContainsJavaScript;
bool hasAttachments = editor.ContainsEmbeddedFiles;
```

## Geometry of each page

```csharp
for (int i = 1; i <= editor.PageCount; i++)
{
    PdfPageInfo page = editor.GetPdfPageInfo(i);
    // page.PageSize, page.Rotation, page.MediaBox, page.CropBox,
    // page.BleedBox, page.TrimBox, page.ArtBox
}
```

Points are the unit of all boxes. `Rotation` holds 0, 90, 180 or 270. Since it is applied on top of
the box, a viewer may display as landscape a page that `MediaBox` describes as A4 portrait.

## Encryption state and permissions

```csharp
PdfSecurityInfo security = editor.SecurityInfo;
if (security.IsEncrypted)
{
    // security.IsOwnerPasswordUsed tells you whether you opened it with full permissions
    // security.EncryptionMode, security.EncryptionLevel
    // security.AllowPrinting, security.AllowEditContent, security.AllowCopyContent,
    // security.AllowEditAnnotations, security.AllowFormFilling,
    // security.AllowAssembling, security.AllowCopyAccessibilityContent
}
```

## Signature information

```csharp
PdfSignatureInfo signature = editor.SignatureInfo;
// signature.IsSigned, signature.SignatureCount, signature.IsCertified,
// signature.CertificationLevel, signature.ContainsTimestamp
```

What `PdfSignatureInfo` gives is limited to the presence of signatures and their metadata. No check of
cryptographic integrity, of certificate trust chains or of revocation is made. Its result must not
reach a user as "the signature is valid".

## Loaded document: metadata and viewer preferences

Properties come in pairs: one member holds what was read from the loaded document, a separate one holds what
the document is saved with:

| Value read at load time | Value written at save time |
|---|---|
| `editor.PropertiesInfo` (`Title`, `Author`, `Subject`, `Keywords`, `CreationDate`) | `editor.Properties`; if a value is not set, the one that was read stays |
| `editor.ViewerInfo` | `editor.Viewer` |
| `editor.SecurityInfo` | `editor.Security` |
| `editor.SignatureInfo` | `editor.DigitalSignature` |

The loaded document also exposes its bookmarks (`editor.Bookmarks`), its open action (`editor.OpenAction`) and
its form fields (`editor.Form`), for reading and for changing. Details are in `hiqpdf-next-bookmarks-and-toc` and
`hiqpdf-next-pdf-forms`.

## Rules for every sample of this skill

- Use a converter instance once. Calling the same instance a second time throws, so each conversion gets a
  newly created converter.
- `Licensing.SerialNumber` is static. Set this field once in a process, before the first conversion.
- Conversion methods all come with an asynchronous counterpart: its name has the `Async` suffix and a
  `CancellationToken` is among its parameters.
