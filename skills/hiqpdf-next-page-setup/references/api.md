# Page setup and scaling: complete API surface

Generated from the XML documentation shipped in the HiQPdf Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## PageLayoutMethod

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PageLayoutMethod.htm

The layout method that sets how the HTML is laid out on the PDF page

### Fields and values

- `FitBrowserWindowToPage`: A fixed page with the browser window scaled to the page width. The layout of a new converter
- `LayoutAtPageWidth`: A fixed page with the HTML laid out at the page width, without scaling
- `Manual`: The browser window width and the zoom have values set directly; they are used as they are
- `PageWidthFromBrowserWindow`: A page as wide as the browser window, with the HTML drawn without scaling
- `PrintLikeChrome`: The output of the Save as PDF command of the Chrome browser
- `SinglePageOfWidth`: One page of a fixed width, as tall as the content

## PdfPageSize

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfPageSize.htm

This class represents a PDF page size

### Properties

- `Height`: Gets or sets the page height in points. 1 point is 1/72 inch
- `Width`: Gets or sets the page width in points. 1 point is 1/72 inch

### Fields and values

- `A0`: Represents the A0 size of a PDF page
- `A1`: Represents the A1 size of a PDF page
- `A10`: Represents the A10 size of a PDF page
- `A2`: Represents the A2 size of a PDF page
- `A3`: Represents the A3 size of a PDF page
- `A4`: Represents the A4 size of a PDF page
- `A5`: Represents the A5 size of a PDF page
- `A6`: Represents the A6 size of a PDF page
- `A7`: Represents the A7 size of a PDF page
- `A8`: Represents the A8 size of a PDF page
- `A9`: Represents the A9 size of a PDF page
- `ArchA`: Represents the ArchA size of a PDF page
- `ArchB`: Represents the ArchB size of a PDF page
- `ArchC`: Represents the ArchC size of a PDF page
- `ArchD`: Represents the ArchD size of a PDF page
- `ArchE`: Represents the ArchE size of a PDF page
- `B0`: Represents the B0 size of a PDF page
- `B1`: Represents the B1 size of a PDF page
- `B2`: Represents the B2 size of a PDF page
- `B3`: Represents the B3 size of a PDF page
- `B4`: Represents the B4 size of a PDF page
- `B5`: Represents the B5 size of a PDF page
- `Executive`: Represents the Executive size of a PDF page
- `Flsa`: Represents the Flsa size of a PDF page
- `HalfLetter`: Represents the HalfLetter size of a PDF page
- `Ledger`: Represents the Ledger size of a PDF page
- `Legal`: Represents the Legal size of a PDF page
- `Letter`: Represents the Letter size of a PDF page
- `Letter11x17`: Represents the 11x17 size of a PDF page
- `Note`: Represents the Note size of a PDF page

## PdfPageOrientation

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfPageOrientation.htm

This enumeration represents the possible orientations of the PDF pages of a PDF document

### Fields and values

- `Landscape`: Landscape
- `Portrait`: Portrait

## PdfMargins

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfMargins.htm

The PDF document margins class used by PDF pages

### Properties

- `Bottom`: The bottom margin in points
- `Left`: The left margin in points
- `Right`: The right margin in points
- `Top`: The top margin in points of the PDF page

### Fields and values

- `Empty`: Represents an empty margin (all values set to 0)
