# Tag PDF for accessibility: complete API surface

Generated from the XML documentation shipped in the HiQPdf Next NuGet packages.
Every public member of the types below is listed; the summaries are the shipped ones.

## PdfTagger

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfTagger.htm

Adds tags to a PDF document that has none. The headings, the paragraphs, the lists, the tables, the images, the links and the form fields of the pages are found and written as the structure of the document in reading order, while page headers, page footers and decorations are marked as artifacts. The pages look the same after tagging

### Properties

- `AddBookmarks`: When true, a document without bookmarks receives a bookmark for each heading found in its pages. The default is true
- `DrawingsAsFigures`: When true, the drawings made of lines and curves, such as charts and diagrams, are tagged as figures, with the alternative text of the images. By default they are marked as artifacts and the text inside them is tagged as text. The default is false
- `FirstTableRowIsHeader`: When true, the cells of the first row of each table are tagged as header cells. The default is true
- `ImageAlternativeText`: The alternative text given to the images. The default is "Image"
- `ImageAlternativeTextProvider`: A function that gives the alternative text of each tagged image. When it returns null or an empty text the image receives PdfTagger.ImageAlternativeText
- `ImagesAsArtifacts`: When true, the images are marked as artifacts and are not a part of the document structure. The default is false
- `IsTagged`: True when the loaded document is already a tagged PDF
- `KeepStandardFonts`: When true, the fonts the document uses without embedding them are left as they are. By default, when a PDF standard is set, the standard fonts are replaced by embedded fonts, with the text kept at the same positions, and the other fonts are embedded when they are installed on the system. The fonts that replace the standard fonts can be set with PdfFontManager.SetStandardFontSubstitute
- `Language`: The language of the text, as a language code such as en-US, for a document that does not declare its language. By default the language is found from the text of the document, and en-US is used when it cannot be found
- `PageCount`: The number of pages of the loaded document
- `PdfStandard`: The PDF standard the tagged document is written for: PdfStandard.PdfUa1, which is the default, PdfStandard.PdfUa2, or PdfStandard.None for a tagged PDF without a standard identification. It is set before PdfTagger.AutoTag
- `ReplaceExistingTags`: When true, the tags of a document that is already a tagged PDF are replaced. By default such a document is left as it is
- `Result`: What the tagging added to the document. It is available after PdfTagger.AutoTag
- `RunTimeoutSec`: The maximum time in seconds allowed for the analysis of the document pages. The default is 120
- `Title`: The title for a document that has no title. By default the first heading of the document is used

### Methods

- `AutoTag`: Finds the structure of the document and tags its content. A document that is already a tagged PDF is left as it is unless PdfTagger.ReplaceExistingTags is set
- `AutoTagAsync`: Finds the structure of the document and tags its content. A document that is already a tagged PDF is left as it is unless PdfTagger.ReplaceExistingTags is set
- `Dispose`: Releases the loaded document
- `Dispose`: Releases the loaded document
- `Save`: Saves the tagged document to a byte array. The tagger cannot be used after the document is saved
- `SaveAsync`: Saves the tagged document to a byte array. The tagger cannot be used after the document is saved
- `SaveToFile`: Saves the tagged document to a file. The tagger cannot be used after the document is saved
- `SaveToFileAsync`: Saves the tagged document to a file. The tagger cannot be used after the document is saved

## PdfTaggingResult

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfTaggingResult.htm

What the tagging added to the document, available from PdfTagger.Result after PdfTagger.AutoTag

### Properties

- `AlreadyTagged`: True when the loaded document was already a tagged PDF and its tags were kept
- `Annotations`: The number of annotations other than links and form fields
- `Bookmarks`: The number of bookmarks added to the document
- `Captions`: The number of captions of figures and tables
- `FontsNotEmbedded`: The names of the fonts of the document that are not embedded. PDF/UA requires embedded fonts
- `FontsWithoutUnicode`: The names of the fonts of the document whose characters have no Unicode values. PDF/UA requires Unicode values for all the text
- `FormFields`: The number of form fields
- `Headings`: The number of headings
- `Images`: The images tagged as figures, with the alternative text each one received
- `Language`: The language of the tagged document
- `Links`: The number of links
- `ListItems`: The number of list items
- `Lists`: The number of lists
- `Notes`: The number of footnotes
- `PagesWithoutText`: The 1-based numbers of the pages that show only an image, as scanned pages do. Their text can be tagged after it is recognized
- `Paragraphs`: The number of paragraphs
- `StandardFontsReplaced`: The names of the fonts of the document that were replaced by embedded fonts
- `TableOfContentsItems`: The number of entries of the table of contents
- `Tables`: The number of tables
- `Title`: The title of the tagged document
- `UntaggedPages`: The 1-based numbers of the pages whose content could not be read. These pages were left as they were

## PdfTaggedImage

Reference: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/T_HiQPdf_Next_PdfTaggedImage.htm

An image or a drawing tagged as a figure

### Properties

- `AlternativeText`: The alternative text of the image
- `Bounds`: The bounds of the image on the page in points, measured from the top left corner of the page
- `Index`: The 0-based index of the image among the tagged images of its page
- `IsDrawing`: True for a drawing made of lines and curves, such as a chart or a diagram, false for an image
- `PageNumber`: The 1-based number of the page that shows the image
