---
name: hiqpdf-next-bookmarks-and-toc
description: "Build a PDF document outline and an automatic table of contents using HiQPdf Next: GenerateDocumentOutline reads the HTML headings or one CSS selector per level (OutlineHeadingSelectors), GenerateTableOfContents is styled through PdfTableOfContents and HeadingSelectors; also covers bookmarks added from code or read and edited in existing PDFs, the document open action, a table of contents for documents created from code, page counting and offsets, internal links."
---

# Bookmarks and the table of contents in HiQPdf Next

To get a hierarchy of bookmarks in the PDF document without writing them yourself, turn on the `Document.GenerateDocumentOutline` option. HiQPdf HTML to PDF Converter then builds the bookmarks automatically out of the H1 to H6 head tags that the HTML document contains. The `HtmlToPdf.Document` property gives access to an object whose type is `Document`.

All types live in the `HiQPdf.Next` namespace. A single NuGet package, picked by target platform, has to be installed;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are examples.

## Types in this skill

- **`PdfTableOfContents`**: Holds the options that control the table of contents generated automatically in the PDF, either out of the HTML heading tags (H1 to H6) or out of elements that carry the data-heading attribute. To make any element an entry of the table of contents, give its data-heading a level between 1 and 6, data-heading="2" for example. The text of the entry comes from the data-heading-text attribute if the element has one, and from the text of the element if it has not. To keep a real heading out, mark it with data-heading="false". Only custom mode takes the custom data-heading attribute into account
- **`PdfBookmarkCollection`**: Bookmarks kept in order, either those at the top level of a document outline or those that are children of one bookmark
- **`PdfBookmark`**: One entry of the document outline. It opens either a web address or a location inside a document page, and child bookmarks can be placed under it
- **`PdfDocumentTableOfContents`**: Table of contents for a document that is created from code. When the document is saved, pages are inserted at its beginning, and they list with page numbers the headings of the HTML content that was added to the document, meaning the H1 to H6 tags and the elements that carry the data-heading attribute. Every entry is a link to the heading it names
- **`PdfFieldAction`**: Something the PDF viewer does in response to an event of a form field, a click on a push button for instance. Use the static methods of the class to create any of the available actions. To have several actions performed one after another, chain them through PdfFieldAction.Next
- **`PdfGoToPageAction`**: Action that shows one page of the document
- **`PdfGoToNamedDestinationAction`**: Action that shows one named destination of the document
- **`PdfOpenUrlAction`**: Action that makes the web browser open a URL
- **`PdfNamedAction`**: One of the actions that the PDF viewer predefines, for instance moving to the next page or showing the print dialog
- **`PdfNamedActionType`**: Lists the actions that a PDF viewer predefines
- **`PdfJavaScriptAction`**: Action that makes the PDF viewer run JavaScript code

In total there are 11 types exposing 70 public members. Open `references/api.md` to see every member together
with its shipped summary, and never guess a member name that this list does not contain.

| Goal | API to use |
|---|---|
| Bookmarks out of the H1 to H6 HTML headings | `Document.GenerateDocumentOutline = true` |
| Bookmarks out of other elements, a CSS selector for each level | `Document.OutlineHeadingSelectors = new[] { "h1.chapter", ".section-title" }` |
| Table of contents built out of the headings | `Document.GenerateTableOfContents = true`; `PdfTableOfContents` sets its style |
| Entries of the table of contents taken out of other elements | `PdfTableOfContents.HeadingSelectors`, which are independent of the selectors for bookmarks |
| Bookmarks added from code, behind the generated ones | `Document.Bookmarks.Add(title, pageNumber, location)`, `AddUrl(title, url)` |
| Document opened at a page, a zoom, a named destination, a script or a URL | `Document.OpenAction = new PdfGoToPageAction(2, PdfLinkPageLocation.FitWidth(0))` |
| Same things for a document created from code | `PdfDocument.Bookmarks`, `PdfDocument.OpenAction`, `PdfDocument.TableOfContents` (`PdfDocumentTableOfContents`) |
| Read, modify, reorder or delete bookmarks in an existing PDF | `PdfEditor.Bookmarks` (`Find`, `Insert`, `Remove`, `Children`), `PdfEditor.OpenAction` |
| Bookmarks when documents are merged | `PdfMerge.KeepSourceBookmarks`, `PdfMerge.Bookmarks` |

The target of a bookmark (`PdfBookmark`) is either a URL to open or a page shown at a `PdfLinkPageLocation`. The locations
are `FitPage()`, `FitWidth(top)`, `FitHeight(left)` and `AtCoordinates(left, top, zoom)`, all measured starting at the top
left corner of the page. A bookmark accepts `Children`, and its title takes `Bold`, `Italic` or `Color`. For bookmarks of
the converter, the page numbers include the pages of the table of contents and those of any PDF documents that were added
ahead of the HTML content.

## Hierarchical bookmarks created automatically

For the 3 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/auto-outlines-and-links.htm

## Table of contents created automatically

To have a table of contents in a PDF document without building it yourself, turn on the `Document.GenerateTableOfContents` option. HiQPdf HTML to PDF Converter then creates it automatically out of the H1 to H6 heading tags that the HTML document contains. You reach the object of the `Document` type through the `HtmlToPdf.Document` property. Use the following code to switch on the generation of the table of contents for the PDF document.

```csharp
// Create a HTML to PDF converter object with default settings
HtmlToPdf htmlToPdfConverter = new HtmlToPdf();

// Enable or disable the automatic creation of a table of contents in the PDF document based on H1 to H6 HTML tags
htmlToPdfConverter.Document.GenerateTableOfContents = true;
```

### Title of the table

```csharp
// Set the table of contents title
htmlToPdfConverter.Document.TableOfContents.Title = "Table of Contents";
```

### Table of contents placed inline

```csharp
                  // Create the table of contents inline
htmlToPdfConverter.Document.TableOfContents.Inline = true;
```

For the 10 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/auto-create-table-of-contents.htm

## Internal links from HTML to PDF

Every internal link of the HTML becomes an internal link of the PDF, and HiQPdf HTML to PDF Converter does this automatically.

For the 3 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/auto-outlines-and-links.htm

## Bookmarks and open action for the generated PDF

The HTML to PDF converter can create the bookmarks of the generated PDF document automatically out of the HTML document headings, as described in the topic. Code can also add bookmarks to the `Document.Bookmarks` collection, where they follow the ones created out of the headings. The target of a bookmark is a web address or a page displayed at a given location and zoom. Child bookmarks are allowed, and the title can be bold, italic or colored.

### Bookmarks added from code

```csharp
PdfBookmarkCollection bookmarks = htmlToPdfConverter.Document.Bookmarks;

PdfBookmark contentBookmark = bookmarks.Add("HTML content", 1, PdfLinkPageLocation.FitPage());
contentBookmark.Open = true;
contentBookmark.Bold = true;
contentBookmark.Color = PdfColor.DarkBlue;
contentBookmark.Children.Add("Second page at 150%", 2, PdfLinkPageLocation.AtCoordinates(0, 0, 1.5f));

// A bookmark that opens a web address in the browser
bookmarks.AddUrl("Product web site", "https://www.hiqpdf.com");

// Display the bookmarks panel when the document is opened
htmlToPdfConverter.Document.Viewer.PageMode = PdfPageMode.Outlines;
```

### Setting the open action

```csharp
// The viewer opens the document at the second page, fitted to the window width
htmlToPdfConverter.Document.OpenAction = new PdfGoToPageAction(2, PdfLinkPageLocation.FitWidth(0));
```

For the 3 complete samples that belong to this topic open `references/examples.md`.

Topic in the documentation: https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/html/add-bookmarks-and-open-action.htm

## Rules valid for all the samples above

- A converter instance works for one conversion only. Construct another converter whenever you convert again,
  because the instance throws if it is called a second time.
- Set the static field `Licensing.SerialNumber` a single time in each process, and do it before the first conversion runs.
- For asynchronous code, use the variant of a conversion method whose name ends in `Async`; all of them accept a
  `CancellationToken`.

## Code you can run

The samples shown above exist in a form that compiles: https://github.com/hiqpdf/hiqpdf-next-samples/tree/main/docs-samples
