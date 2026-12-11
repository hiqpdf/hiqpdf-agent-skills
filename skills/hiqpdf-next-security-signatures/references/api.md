# Encryption, permissions and digital signatures: complete API surface

Generated from the XML documentation shipped in the HiQPdf Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## PdfSecurity

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfSecurity.htm

Controls the security attributes of the generated PDF document

### Properties

- `AllowAssembling`: Controls if the assembling operations are allowed for the generated PDF document when the document is strongly encrypted. Assembling operations are insert, rotate or delete pages and create bookmarks or thumbnail images. This property is true by default
- `AllowCopyAccessibilityContent`: Controls if copying or extracting text and graphics for accessibility from the document is allowed. The content of a tagged document stays available to assistive technology regardless of this value, as PDF/UA requires. This property is true by default
- `AllowCopyContent`: Controls if copying or extracting text and graphics from the document is allowed. This property is true by default
- `AllowEditAnnotations`: Controls if it is allowed to add or modify text annotations or to fill in interactive form fields. If both this property and PdfSecurity.AllowEditContent are true then it is also allowed create or modify interactive form fields (including signature fields). This property is true by default
- `AllowEditContent`: Controls if it is allowed to modify the contents of the document by operations other than those controlled by PdfSecurity.AllowEditAnnotations and PdfSecurity.AllowFormFilling. This property is true by default
- `AllowFormFilling`: If this property is true then it is allowed to fill the PDF form even if PdfSecurity.AllowEditAnnotations is false. When this property, PdfSecurity.AllowEditContent and PdfSecurity.AllowEditAnnotations are false the form filling is not allowed.
- `AllowHighResolutionPrinting`: Controls if printing the PDF document at high resolution is allowed. When this property is false and printing is allowed, the PDF viewer prints the document at a reduced quality. This property is true by default
- `AllowPrinting`: Controls if printing the PDF document is allowed. This property is true by default
- `EncryptionLevel`: Controls the encryption level. When this property is not set, the High level (128 bit key) is used for PDF 1.x documents and the VeryHigh level (256 bit key) is used for PDF 2.0 documents, like the PDF/UA-2 documents
- `EncryptionMode`: Controls the encryption mode which can be RC4 or AES. When this property is not set, the RC4 mode is used for PDF 1.x documents and the AES mode is used for PDF 2.0 documents, like the PDF/UA-2 documents. PDF 2.0 documents encrypted with AES at the VeryHigh level use the encryption revision 6 defined in ISO 32000-2
- `OpenPassword`: Controls the password to open the PDF document
- `PermissionsPassword`: Controls the password to open the PDF document as owner. The owner has the right to open the document and to change the PDF document permissions in a PDF editor

## PdfEncryptionMode

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfEncryptionMode.htm

The PDF encryption mode

### Fields and values

- `AES`: AES encryption
- `RC4`: RC4 encryption

## PdfEncryptionLevel

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfEncryptionLevel.htm

The encryption level

### Fields and values

- `High`: Ecrypt PDF document with a 128-bit key
- `Low`: Encrypt PDF document with a 40-bit key
- `VeryHigh`: Ecrypt PDF document with a 256-bit key

## PdfDigitalSignature

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfDigitalSignature.htm

This class encapsulates the options used to control the digital signature applied to a PDF document

### Properties

- `Appearance`: Gets the object that controls the digital signature appearance in the PDF document. You can configure the page where the signature is displayed, the bounds in the PDF page, and the appearance text or image
- `AppearanceEnabled`: Gets or sets a value indicating whether the signature appearance is displayed in a PDF page using the configured page number and bounding rectangle
- `Certificate`: Gets the signing certificate given to the PdfDigitalSignature.#ctor constructor, or null when another constructor was used
- `CertificationLevel`: Gets or sets the certification level of the signature. The default is PdfCertificationLevel.NotCertified, an approval signature. The other values produce a certification signature (DocMDP), which declares the changes the document accepts after signing: none, form filling and signing, or also annotations. A certification signature must be the first signature of the document
- `ContactInfo`: Gets or sets the signer contact information
- `DigestAlgorithm`: Gets or sets the digest algorithm of the signature. The default is PdfSignatureDigestAlgorithm.Sha256
- `ExternalSignature`: Gets the implementation that produces the signature value with a private key held outside the application, given to the PdfDigitalSignature.#ctor constructor, or null when another constructor was used
- `ExternalSignatureSizeEstimate`: Gets or sets the maximum size in bytes of the signature value produced by PdfDigitalSignature.ExternalSignature or with a PdfDigitalSignature.Certificate, used to reserve space in the document before the signature is requested. The default of 512 bytes covers RSA keys up to 4096 bits and every ECDSA key
- `FieldName`: Gets or sets the signature field name in the PDF document. By default, it is null and a predefined field name is used. When the document already contains an empty signature field with this name, for example a form prepared with a field for each signer, the signature is placed in that field, on its page and in its rectangle, with the text and image of PdfDigitalSignature.Appearance. A field that is already signed or that is not a signature field is refused
- `Location`: Gets or sets the signing location
- `PfxCertificateData`: Gets or sets the PFX certificate data provided directly in the constructor or loaded from the file specified in the constructor
- `PfxCertificatePassword`: Gets or sets the PFX certificate password provided in the constructor. It can be null if no password is required
- `Profile`: Gets or sets the PAdES baseline profile of the produced signature, as defined by ETSI EN 319 142-1. The default is PdfDigitalSignatureProfile.Auto, which preserves the behavior of the previous versions: PAdES B-T when PdfDigitalSignature.TimestampServerUrl is configured, PAdES B-B otherwise. The PdfDigitalSignatureProfile.PadesBaselineLT and PdfDigitalSignatureProfile.PadesBaselineLTA profiles additionally embed the certificate chains and their revocation information into the document and, for LTA, apply a document timestamp, enabling validation long after the certificates expire. Both long-term profiles require PdfDigitalSignature.TimestampServerUrl to be set
- `Reason`: Gets or sets the signing reason
- `SignerCertificates`: Gets the certificate chain embedded in the signature, as DER encoded X.509 certificates ordered from the signer certificate to the highest known certificate authority: the chain stored in the PFX certificate, the chain given to the PdfDigitalSignature.#ctor constructor or, for a PdfDigitalSignature.Certificate, the chain found in the certificate stores of the system and in PdfDigitalSignature.TrustedCaCertificates
- `TimestampServerPassword`: Gets or sets the optional password for the timestamp server, used together with PdfDigitalSignature.TimestampServerUsername
- `TimestampServerUrl`: Gets or sets the URL of the timestamp server used when signing the document. Leave empty or null to skip timestamping
- `TimestampServerUsername`: Gets or sets the optional username for the timestamp server when it requires HTTP Basic authentication. Most public timestamp servers do not require it
- `TimestampTokenSizeEstimate`: Gets or sets the estimated size in bytes reserved in the signature for the timestamp token. The default is 16384 bytes, which works for most timestamp servers
- `TrustedCaCertificates`: Gets or sets an optional set of additional trusted certificate authority certificates, as DER encoded X.509 certificates. They complete the chain of a PdfDigitalSignature.Certificate and, when producing PdfDigitalSignatureProfile.PadesBaselineLT or PdfDigitalSignatureProfile.PadesBaselineLTA signatures, the signer and timestamp certificate chains whose issuers cannot be located through the Authority Information Access extension of the certificates

## PdfDigitalSignatureAppearance

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfDigitalSignatureAppearance.htm

This class encapsulates the options used to control the appearance of the digital signature applied to a PDF document

### Properties

- `BoundingRectangle`: The appearance bounding rectangle in PDF page relative to the top left corner of the PDF page
- `DisplayOnLastPage`: Gets or sets a value indicating whether the appearance is displayed on the last page of the PDF document instead of the specified page number. The default value is false
- `KeepAspect`: Gets a value indicating whether the aspect ratio of the image is preserved, as specified in the SetImage() method call
- `PageNumber`: Gets or sets the page number, starting at 1, on which to display the signature appearance. By default, the page number is 1. If the page number is larger than the total number of pages in the PDF document, the signature appears on the last page
- `Text`: Gets or sets the text to display in the appearance. It can be null, in which case default text is displayed, containing the signer common name, signing date, reason, location and signer contact information, if they were set. The text is positioned at the top of the bounding rectangle

### Methods

- `SetImage`: Sets the background image to display in the appearance based on image data. The image format is automatically determined from the data. The supported formats are Jpeg, Png and Webp
- `SetImage`: Sets the background image to display in the appearance based on the full path to an image file. The image format is automatically determined from the image data. The supported formats are Jpeg, Png and Webp

## PdfDigitalSignatureProfile

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfDigitalSignatureProfile.htm

The PAdES baseline profile applied when digitally signing a PDF document, as defined by ETSI EN 319 142-1. Higher profiles embed progressively more material into the document so the signature can be validated long after the signing certificate expires

### Fields and values

- `Auto`: The signature level is selected automatically from the other signature settings, preserving the behavior of previous versions: when PdfDigitalSignature.TimestampServerUrl is configured the produced signature is PAdES B-T, otherwise PAdES B-B
- `PadesBaselineB`: PAdES Baseline-B: a CAdES signature with the signing certificate attribute. The signing time is declared by the signer and there is no independent proof of when the document was signed
- `PadesBaselineLT`: PAdES Baseline-LT (long-term): Baseline-T extended with a Document Security Store embedding the certificate chains and their revocation information (OCSP responses, or CRLs when no OCSP responder is available), so the signature remains verifiable without any external service, even years after the certificates expire. Requires PdfDigitalSignature.TimestampServerUrl. The revocation information is downloaded during signing from the URLs published in the certificates, so signing requires network access. A revoked certificate refuses the signature
- `PadesBaselineLTA`: PAdES Baseline-LTA (long-term with archive timestamp): Baseline-LT extended with a document timestamp that seals the whole document including the embedded validation data, enabling decades-long archival. Requires PdfDigitalSignature.TimestampServerUrl. For very long retention periods the document timestamp should be periodically renewed before its certificate expires
- `PadesBaselineT`: PAdES Baseline-T: Baseline-B extended with an RFC 3161 signature timestamp obtained from the configured timestamp server, providing independent proof of the signing time. Requires PdfDigitalSignature.TimestampServerUrl

## PdfSignatureDigestAlgorithm

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfSignatureDigestAlgorithm.htm

The digest algorithm of a digital signature

### Fields and values

- `Sha256`: SHA-256, the default
- `Sha384`: SHA-384
- `Sha512`: SHA-512

## IExternalDigitalSignature

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_IExternalDigitalSignature.htm

Implement this interface to produce the signature value with a private key that never enters the application process: a hardware security module accessed over PKCS#11 or a cloud key service such as Azure Key Vault or AWS KMS. A certificate of the system store, a smartcard or a USB token can be given directly to the PdfDigitalSignature.#ctor constructor instead. The library prepares the PDF signature structures, computes the CMS signed attributes, calls IExternalDigitalSignature.Sign to obtain the signature value from the external device, and embeds the result. All PAdES baseline profiles are supported with external signing

### Methods

- `GetSignatureAlgorithmName`: Returns the signature key algorithm name: "RSA" for RSASSA-PKCS1-v1_5, "RSASSA-PSS", "DSA" or "ECDSA". The digest of the signed attributes is the one configured in PdfDigitalSignature.DigestAlgorithm
- `Sign`: Signs the given message, which contains the DER encoded CMS signed attributes, with the configured digest algorithm and returns the signature value produced by the external device or service. ECDSA and DSA values can be returned DER encoded or as the concatenation of r and s, the form produced by the .NET ECDsa class

## PdfLongTermValidationOptions

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfLongTermValidationOptions.htm

The options used by PdfEditor.AddLongTermValidation to add long-term validation data to the signatures of a PDF document. When PdfLongTermValidationOptions.TimestampServerUrl is set, a document timestamp is added after the validation data

### Properties

- `TimestampServerPassword`: Gets or sets the password for the timestamp server, when the server requires authentication
- `TimestampServerUrl`: Gets or sets the URL of the RFC 3161 timestamp server used for the document timestamp added over the validation data. When this property is not set, only the validation data is added
- `TimestampServerUsername`: Gets or sets the user name for the timestamp server, when the server requires authentication
- `TimestampTokenSizeEstimate`: Gets or sets the estimated size in bytes reserved for the document timestamp token. The default is 16384 bytes
- `TrustedCaCertificates`: Gets or sets an optional set of additional certificate authority certificates, as DER encoded X.509 certificates, used to complete the certificate chains that cannot be completed from the issuer URLs published in the certificates

## PdfSignatureField

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfSignatureField.htm

An empty signature field placed in a page of the document, to be signed later by a digital signature with the same field name. A form with a field for each signer is prepared this way, and each signer fills in a field in turn

### Properties

- `Description`: The description of the field shown by PDF viewers as a tooltip and read by assistive technology. The field name is used when it is not set
- `Height`: The height of the field, in points
- `Name`: The field name. A digital signature with this field name is placed in the field
- `PageNumber`: The 1-based number of the page where the field is placed
- `Width`: The width of the field, in points
- `X`: The left position of the field in the page, in points
- `Y`: The top position of the field in the page, in points
