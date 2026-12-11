---
name: hiqpdf-next-fonts
description: "Set up the fonts of PDF documents created by HiQPdf Next: the 14 standard PDF fonts, TrueType and OpenType fonts registered out of files, directories and the system font directories, CJK base fonts, font styles, and subsets limited to Unicode ranges."
---

# HiQPdf Next font handling

Everything here is in the `HiQPdf.Next` namespace. The target platform decides which single NuGet package to install;
`HiQPdf.Next.Windows`, `HiQPdf.Next.Linux` and `HiQPdf.Next.MacOS` are among the choices.

## The types involved

- **`PdfFontManager`**: Loading, registering and creating PDF fonts is done through the methods of this class
- **`PdfFont`**: The font object a PDF document relies on to render text
- **`PdfBaseFont`**: Base font, the starting point when fonts with a style are created
- **`PdfStandardFont`**: The built-in standard fonts of PDF, present in any PDF reader at all times. They need no embedding, a good fit when the file must stay small
- **`PdfFontStyle`**: Style flags of a font, applied while text is rendered
- **`PdfUnicodeRanges`**: Ready-made Unicode character ranges that PdfFontManager.CreateBaseFont accepts. Each of them is an array with two integers, the Unicode codepoints where the range starts and ends, both included

The skill covers 6 types having 77 public members. `references/api.md` has the full member list and the shipped
summaries; if a name is missing from it, do not make one up.

## Which kinds of font exist

**Standard fonts**: every PDF reader comes with these 14 fonts. A document never embeds them, so
they leave its file size unchanged. PDF/A and PDF/UA documents cannot use them for that same
reason; in such documents, build the fonts out of a font file.

```csharp
PdfFont font = PdfFontManager.CreateStandardFont(PdfStandardFont.Helvetica, 12f);
var title = new PdfTextElement("Report", font) { X = 20, Y = 20 };
```

**Registered fonts**: you supply them as TrueType or OpenType files. One registration is enough, and
afterwards the family name is all it takes to create a font.

```csharp
PdfFontManager.RegisterFont("fonts/Inter-Regular.ttf");
PdfFontManager.RegisterFontDirectory("fonts");
PdfFontManager.RegisterSystemFontDirectories();

PdfFont body = PdfFontManager.CreateRegisteredFont("Inter", 11f, PdfFontStyle.Normal);
```

What is available at run time can be queried through `PdfFontManager.IsFontRegistered`, `GetRegisteredFamilies()`
and `GetRegisteredFonts()`. The answer matters when the code runs in a container whose host has no fonts installed.

**CJK base fonts**: these handle Chinese, Japanese and Korean.

```csharp
PdfBaseFont cjkBase = PdfFontManager.CreateCjkBaseFont("STSong-Light", "UniGB-UCS2-H");
PdfFont cjk = PdfFontManager.CreateFont(cjkBase, 12f);
```

## Existing documents with standard fonts

An existing document may use standard fonts and not embed them. Once such a document is written for a PDF standard
where embedded fonts are mandatory, all its standard fonts are swapped for embedded ones; this happens when
`PdfTagger` saves a PDF/UA document (`hiqpdf-next-pdf-tagging`). The font that replaces a standard font is the one
given to `PdfFontManager.SetStandardFontSubstitute`, or a default font when nothing was given.

```csharp
PdfBaseFont substitute = PdfFontManager.CreateBaseFont("fonts/LiberationSans-Regular.ttf", true, null);
PdfFontManager.SetStandardFontSubstitute(PdfStandardFont.Helvetica, substitute);
```

For a standard font that is bold or italic and lacks a replacement of its own, the replacement set for the regular
font of the family is used. A substitute set before goes away when `null` is passed as the font.

## Writing only a subset

Call `PdfFontManager.CreateBaseFont(path, subset, unicodeRanges)` to load a font file. Setting `subset`
writes only those glyphs that the document uses, but keep the full font where form fields are editable.
Through `unicodeRanges` the ToUnicode map is limited, which is meant for fonts with large character sets
like CJK; predefined ranges for it are in `PdfUnicodeRanges`.

## Where HTML gets its fonts

HTML content behaves as it does in a browser: a font it references is looked up among the fonts installed
on the machine and in the `@font-face` rules of the page, never in `PdfFontManager`.

`PdfFontManager` is for the Core PDF API, meaning the text you draw yourself, as a
`PdfTextElement`, into a `PdfDocument`, a `PdfEditor` or a `PdfTemplate`.

## Measuring a text

The width of a text set on one line in a font, expressed in points, is returned by `PdfFont.GetTextWidth(text)`.
The distances between the baseline and the top and the bottom of the line box are in `Ascent` and `Descent`. With
these values a text can be fitted or aligned ahead of being added. Fonts for Word documents are a converter matter,
chosen through `UseEmbeddedFonts`, `FontFiles` and `FallbackFontFiles` (`hiqpdf-next-document-converters`).

## Rules that every sample here follows

- Do not reuse a converter instance: it is single use, a second call on it throws, so each conversion
  gets a newly created converter.
- Assign `Licensing.SerialNumber`, a static field, once per process and before any conversion takes place.
- Asynchronous variants exist for all conversion methods; their names end in `Async` and they take a `CancellationToken`.
