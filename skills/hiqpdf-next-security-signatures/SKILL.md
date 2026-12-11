---
name: hiqpdf-next-security-signatures
description: "Secure and digitally sign PDF documents using HiQPdf Next: encryption, passwords and permissions; PAdES digital signatures of level B-B, B-T, B-LT or B-LTA that embed revocation data, where the signing key is in a PFX file, in a certificate of the Windows store, on a smartcard or USB token, or in a hardware security module or cloud key service; signatures on existing PDFs, long-term validation, signature fields when several signers are involved, certification levels and the appearance of the signature."
---

# HiQPdf Next: digital signatures, encryption and permissions

With HiQPdf HTML to PDF Converter, the generated PDF document can carry permissions, for printing and editing for example, and it can be protected by a user password and a separate owner password.

All digital signatures are of the PAdES kind. One `PdfDigitalSignature` object type serves every case: a PDF
generated from HTML takes it in `HtmlToPdf.Document.DigitalSignature`, a PDF created from code takes it in
`PdfDocument.DigitalSignature`, and an existing PDF takes it in the `PdfEditor` constructor. The signature levels, the
signing keys and the appearance options are identical in all of them.

All types live in the `HiQPdf.Next` namespace. A single NuGet package is installed for the target platform:
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` or `HiQPdf.Next.MacOS`, for example.

## Types this skill covers

- **`PdfSecurity`**: Sets the security attributes that the generated PDF document receives
- **`PdfEncryptionMode`**: The mode of PDF encryption
- **`PdfEncryptionLevel`**: The level of encryption
- **`PdfDigitalSignature`**: Groups the options that govern the digital signature a PDF document receives
- **`PdfDigitalSignatureAppearance`**: Groups the options that govern how the digital signature of a PDF document looks
- **`PdfDigitalSignatureProfile`**: The PAdES baseline profile, defined by ETSI EN 319 142-1, that is used when a PDF document is digitally signed. Each higher profile embeds more material into the document than the one before, so that the signature remains verifiable long after the signing certificate has expired
- **`PdfSignatureDigestAlgorithm`**: The digest algorithm that a digital signature uses
- **`IExternalDigitalSignature`**: When the private key must never enter the application process, implement this interface so that the signature value is produced outside it: by a hardware security module reached over PKCS#11, or by a cloud key service such as Azure Key Vault or AWS KMS. For a certificate of the system store, a smartcard or a USB token the interface is not needed, because the PdfDigitalSignature.#ctor constructor accepts them directly. The library builds the PDF signature structures and computes the CMS signed attributes. It then calls IExternalDigitalSignature.Sign, which gets the signature value from the external device, and embeds what is returned. External signing works with all PAdES baseline profiles
- **`PdfLongTermValidationOptions`**: Options that PdfEditor.AddLongTermValidation reads when it adds long-term validation data to the signatures of a PDF document. If PdfLongTermValidationOptions.TimestampServerUrl has a value, the validation data is followed by a document timestamp
- **`PdfSignatureField`**: A signature field that is put empty in a page of the document. A digital signature that has the same field name signs it later. This is the way to prepare a form with one field per signer, where the signers fill in their fields one after another

This skill covers 10 types with 66 public members. `references/api.md` lists every member together with
its shipped summary; a member name that is absent from that list must not be guessed.

If neither `PdfEncryptionMode` nor `EncryptionLevel` is set, the PDF version decides the encryption. RC4 with a
128 bit key encrypts PDF 1.x documents. AES with a 256 bit key encrypts PDF 2.0 documents (PDF/UA-2, PDF/A-4, WTPDF).

## Levels of signature and keys for signing

| `PdfDigitalSignature.Profile` | What you get | Requirements |
|---|---|---|
| `Auto` (the default) | B-B, or B-T if `TimestampServerUrl` has a value | |
| `PadesBaselineB` | authenticity and integrity; the signer declares the signing time | |
| `PadesBaselineT` | a trusted timestamp in addition | `TimestampServerUrl` |
| `PadesBaselineLT` | in addition the certificate chain with its revocation information (OCSP or CRL); once the certificates have expired, verification still works offline | `TimestampServerUrl`, access to the network, and a certificate with revocation information published by its issuer |
| `PadesBaselineLTA` | for archiving, in addition a document timestamp that covers the validation data | the requirements of LT |

Document encryption excludes the LT and LTA levels. To choose the digest, set `DigestAlgorithm` to SHA-256 (the
default), SHA-384 or SHA-512. If the signing certificate is delivered without its chain, complete the chain through
`TrustedCaCertificates`.

```csharp
// PFX file
var signature = new PdfDigitalSignature("signing.pfx", pfxPassword);
// X509Certificate2: Windows certificate store, smartcard, USB token (RSA or ECDSA); the key stays in its store
var signature2 = new PdfDigitalSignature(certificate);
// Hardware security module or cloud key service (Azure Key Vault, AWS KMS): implement IExternalDigitalSignature
var signature3 = new PdfDigitalSignature(new MyKeyVaultSignature(), new[] { signerCertificate.RawData });

signature.Profile = PdfDigitalSignatureProfile.PadesBaselineLT;
signature.TimestampServerUrl = timestampServerUrl;
signature.Reason = "Approved";

var converter = new HtmlToPdf();
converter.Document.DigitalSignature = signature;
byte[] pdf = converter.ConvertUrlToMemory(url);
```

Two members make up `IExternalDigitalSignature`. `GetSignatureAlgorithmName()` gives back one of "RSA",
"RSASSA-PSS", "DSA" and "ECDSA". `Sign(byte[] message)` gives back the signature value of the DER encoded signed
attributes, which it computes with the configured digest. A Windows server may run without a user profile (IIS
application pools, Azure App Service); there, pass `X509KeyStorageFlags.MachineKeySet` when a PFX is loaded into an
`X509Certificate2`. The constructor that takes a PFX file works without that flag.

## Signing existing PDFs, several signers and long-term validation

```csharp
// Sign an existing PDF; signatures already in the document stay valid
using (var editor = new PdfEditor(pdfBytes, password, signature))
    signedPdf = editor.Save();

// or set the signature after loading, for example after filling the form fields
using (var editor = new PdfEditor(pdfBytes))
{
    editor.Form.SetValue("Name", "John Smith");
    editor.DigitalSignature = signature;
    signedPdf = editor.Save();
}

// Prepare a form with an empty field for each signer, then sign the fields one by one by name
using (var editor = new PdfEditor(pdfBytes))
{
    editor.AddSignatureField(new PdfSignatureField("Manager", pageNumber, bounds));   // bounds: PdfRectangleF
    editor.AddSignatureField(new PdfSignatureField("Client", 1, 320, 700, 200, 50));
    prepared = editor.Save();
}
signature.FieldName = "Manager";   // placed in the field of that name, on its page and in its rectangle

// Add validation data (timestamped signatures reach B-LT) and, with TimestampServerUrl, a document timestamp (B-LTA)
using (var editor = new PdfEditor(signedPdf))
{
    editor.AddLongTermValidation(new PdfLongTermValidationOptions { TimestampServerUrl = timestampServerUrl });
    archivedPdf = editor.Save();
}
```

Once a document is signed, the changes it accepts are new signatures, long-term validation data and values for its
form fields (`PdfEditor.Form`; not when the certification of the document is `NoChanges`). Content, pages,
annotations, fields and security options can no longer be added: such a change would invalidate the signatures and is
refused. Therefore put the fields in place before the first signature is applied. If a signature certifies the
document (its `CertificationLevel` is not `NotCertified`), it has to be the first one, and after a certification with
`NoChanges` no other signature is accepted. The document keeps its PDF/A and PDF/UA conformance when it is signed. To
see which signatures a document already has, read `PdfEditor.SignatureInfo`. When long-term validation data is added,
network access is required at the time the document is saved. Encrypted documents refuse this data.

## Permissions and Password for the Generated PDF Document

`references/examples.md` holds the complete code of all 2 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-security-settings.htm

## Digitally Signing the Generated PDF Document

The PDF document generated by HiQPdf HTML to PDF Converter can receive digital signatures. A signature requires a certificate that has a private key and a public key. Such a certificate usually comes as a .pfx or .p12 file in the PKCS#12 format, and a password may protect it. In code, a `PdfDigitalSignature` object stands for a digital signature. The HTML to PDF Converter class exposes an object of this type through its `HtmlToPdf.Document.DigitalSignature` property.

`references/examples.md` holds the complete code of all 2 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-digital-signatures.htm

## Signing an Existing PDF Digitally

To add a digital signature to an existing PDF document, use the `PdfEditor` class. Pass a `PdfDigitalSignature` object to the constructor `PdfEditor.PdfEditor(Byte[], String, PdfDigitalSignature)` or `PdfEditor.PdfEditor(String, String, PdfDigitalSignature)`. The HTML to PDF converter and the PDF creator use this same object, and the signature levels, signing keys and appearance options that the Digital Signatures topic describes are the same here. Saving the document with `PdfEditor.Save` applies the signature. The PDF/A and PDF/UA conformance of the source document carries over to the signed document.

`references/examples.md` holds the complete code of all 3 samples for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/sign-existing-pdf.htm

## Signature Fields Created from HTML Elements

When several people sign a document, each signer needs an empty signature field at the place where the layout shows that signature. Such a document is prepared from a HTML page by HiQPdf HTML to PDF Converter together with the PDF editor. In the page, an element marks where each signature goes. The converter reports the page and the rectangle in which the element was rendered, and a call to `PdfEditor.AddSignatureField(PdfSignatureField)` puts an empty signature field at that place. Afterwards every signer fills in their own prepared field by applying a digital signature with the same field name, as the topic describes. Signatures that the document already holds remain valid.

`references/examples.md` holds the complete code of the 1 sample for this topic.

The full text of the topic: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-signature-fields-from-html-elements.htm

- Permissions and Password for the Generated PDF Document: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-security-settings.htm
- Digitally Signing the Generated PDF Document: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/pdf-digital-signatures.htm
- Signing an Existing PDF Digitally: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/sign-existing-pdf.htm
- Signature Fields Created from HTML Elements: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-signature-fields-from-html-elements.htm

## Rules valid for all samples in this skill

- A converter instance serves one conversion only. Every conversion needs a new converter, because the same
  instance throws on a second call.
- Assign the static field `Licensing.SerialNumber` one time in each process, ahead of the first conversion.
- For each conversion method there is an asynchronous version whose name ends in `Async` and which accepts a
  `CancellationToken`.

## Code you can run

The samples above are available in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
