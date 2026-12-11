# HiQPdf Next agent skills

[![NuGet](https://img.shields.io/nuget/v/HiQPdf.Next?label=HiQPdf.Next&logo=nuget)](https://www.nuget.org/packages/HiQPdf.Next)
[![Documentation](https://img.shields.io/badge/docs-hiqpdf.com-0A7B83)](https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/)
[![MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Knowledge files that teach an AI coding assistant the API of [HiQPdf Next](https://www.hiqpdf.com/hiqpdf-next-dotnet), the PDF library for .NET. With them loaded, the assistant writes C# that uses the real class, method and package names. They work with Claude Code, GitHub Copilot, Cursor, Codex, Gemini CLI and Windsurf, and can be pasted into any chat.

## The problem they solve

A language model knows many PDF libraries and mixes their names. Asked for HiQPdf Next code without help, it tends to call the converter by the name another library uses, to put the serial number on the converter object as HiQPdf Classic does, to reuse one converter for several conversions, or to describe a Windows-only installation. Each skill lists the names and the rules of one task, taken from the API reference, so the assistant copies them instead of guessing.

## What is in the repository

- [`skills/`](skills): 37 skills in the Agent Skills format. A skill is a folder with a `SKILL.md` file and, for most of them, a `references/` folder with the API members and the complete samples of the documentation.
- [`AGENTS.md`](AGENTS.md): the rules and the main facts in one file, read by Codex, Gemini CLI, the Copilot coding agent, Cursor and other tools. [`CLAUDE.md`](CLAUDE.md) points Claude Code to it.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md), [`.cursor/rules/`](.cursor/rules), [`.windsurf/rules/`](.windsurf/rules): the same instructions in the place where each tool looks for them.
- [`.claude-plugin/`](.claude-plugin): the manifest that lets Claude Code install the skills as a plugin.
- [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt): an index and the full text, about 43,000 words of Markdown.

## Install

**Claude Code**, as a plugin:

```bash
/plugin marketplace add hiqpdf/hiqpdf-agent-skills
/plugin install hiqpdf-next@hiqpdf
```

**Any agent supported by the skills CLI:**

```bash
npx skills add hiqpdf/hiqpdf-agent-skills
```

**By hand**, into the skills folder of your user or of one project:

```bash
git clone https://github.com/hiqpdf/hiqpdf-agent-skills
cp -r hiqpdf-agent-skills/skills/* ~/.claude/skills/
```

**GitHub Copilot:** copy `.github/copilot-instructions.md` into your repository, at the same path.

**Cursor:** copy `.cursor/rules/hiqpdf-next.mdc` into `.cursor/rules/` of your project. The rule is applied to C# files, project files and Razor views.

**Codex, Gemini CLI, Aider and other tools that read AGENTS.md:** copy `AGENTS.md` into the root of your repository. For Windsurf copy `.windsurf/rules/hiqpdf-next.md`.

**Claude.ai, ChatGPT, Gemini and other chats:** upload the folder of one skill where the product supports skills, or paste `llms-full.txt` (or a single `SKILL.md`) as the first message or as project instructions.

## A quick test

Ask the assistant: *"With HiQPdf Next, convert an HTML string to an A4 PDF that has a footer with page numbers."* The answer is right when it contains `using HiQPdf.Next;`, `Licensing.SerialNumber`, `new HtmlToPdf()`, `ConvertHtmlToMemory`, and `Document.PdfHtmlFooter.Html` with `{page_number}` and `{total_pages}`. An answer with other class names means the skills were not loaded.

## The 37 skills

| Skill | Use it for |
|---|---|
| **hiqpdf-next-html-to-pdf** | Turn URLs and HTML strings into PDF from .NET code with the HiQPdf Next HtmlToPdf class |
| **hiqpdf-next-page-setup** | Set up the PDF page and the scale of the HTML drawn on it |
| **hiqpdf-next-rendering-modes** | Manage how HiQPdf Next runs its Chromium rendering process |
| **hiqpdf-next-html-loading** | Configure the way HiQPdf Next retrieves the HTML |
| **hiqpdf-next-untrusted-html** | Restrict what HiQPdf Next may do while converting HTML received from users |
| **hiqpdf-next-headers-footers** | Put HTML headers, footers and stamps on PDF pages with HiQPdf Next |
| **hiqpdf-next-bookmarks-and-toc** | Build a PDF document outline and an automatic table of contents using HiQPdf Next |
| **hiqpdf-next-html-element-mapping** | Pick with CSS selectors which parts of an HTML page HiQPdf Next converts or leaves out, and find the place of each element in the PDF afterwards |
| **hiqpdf-next-html-to-image** | Capture a URL or an HTML string as a PNG, JPEG or WebP image from .NET with the HiQPdf Next HtmlToImage class |
| **hiqpdf-next-document-converters** | Convert Word DOCX, Excel XLSX, RTF and Markdown files into PDF from .NET code using HiQPdf Next |
| **hiqpdf-next-to-markdown** | Turn HTML, Word, Excel, RTF and PDF sources into Markdown text from .NET code using HiQPdf Next |
| **hiqpdf-next-pdf-create** | Create new PDF documents in .NET code with the Core PDF API of HiQPdf Next |
| **hiqpdf-next-pdf-edit** | Edit a PDF that already exists with the HiQPdf Next PdfEditor class in .NET |
| **hiqpdf-next-pdf-inspect** | Examine a PDF that already exists before HiQPdf Next processes it |
| **hiqpdf-next-pdf-merge** | Merge PDF documents in .NET using PdfMerge from HiQPdf Next |
| **hiqpdf-next-pdf-split** | Split PDF documents that already exist and extract their pages from .NET code through HiQPdf Next PdfSplit |
| **hiqpdf-next-pdf-annotations** | Put clickable link annotations and sticky-note text annotations on generated or existing PDFs |
| **hiqpdf-next-pdf-attachments** | Embed files in a PDF using HiQPdf Next |
| **hiqpdf-next-pdf-forms** | Handle interactive PDF forms with HiQPdf Next |
| **hiqpdf-next-pdf-redaction** | Redact PDF documents that already exist, permanently, from .NET code through HiQPdf Next PdfRedactor |
| **hiqpdf-next-fonts** | Set up the fonts of PDF documents created by HiQPdf Next |
| **hiqpdf-next-pdf-standards** | Generate PDF that complies with a standard using HiQPdf Next |
| **hiqpdf-next-pdf-tagging** | Make existing PDF documents accessible by tagging them in .NET with the HiQPdf Next PdfTagger |
| **hiqpdf-next-electronic-invoices** | Produce Factur-X, ZUGFeRD and XRechnung electronic invoices and Order-X electronic orders with HiQPdf Next |
| **hiqpdf-next-security-signatures** | Secure and digitally sign PDF documents using HiQPdf Next |
| **hiqpdf-next-pdf-metadata** | Define the description of a PDF document and the way viewers open it with HiQPdf Next |
| **hiqpdf-next-pdf-processor** | Read content out of existing PDF documents using the PDF Processor of HiQPdf Next |
| **hiqpdf-licensing** | Set the HiQPdf Next serial number in a .NET application and choose a HiQPdf license |
| **hiqpdf-next-deployment** | Deploy and install HiQPdf Next |
| **hiqpdf-next-docker** | Deploy HiQPdf Next inside Docker containers, Windows or Linux |
| **hiqpdf-next-azure** | Host HiQPdf Next on Azure |
| **hiqpdf-next-aws** | Deploy HiQPdf Next to AWS |
| **hiqpdf-next-google-cloud** | Host HiQPdf Next on Google Cloud |
| **hiqpdf-next-kubernetes** | Deploy HiQPdf Next to Kubernetes |
| **hiqpdf-next-troubleshooting** | Find the cause of a failing HiQPdf Next conversion |
| **hiqpdf-classic-to-next-migration** | Move a .NET application from HiQPdf Classic to HiQPdf Next |
| **hiqpdf-next-wkhtmltopdf-migration** | Move a .NET application from wkhtmltopdf, DinkToPdf, Rotativa, TuesPechkin or Pechkin to HiQPdf Next |

The skills were written for HiQPdf Next 19.1. The API members in the `references/api.md` files come from the XML documentation of the NuGet packages, and the samples in `references/examples.md` come from the documentation. No file contains a serial number.

## Related

- [hiqpdf-next-samples](https://github.com/hiqpdf/hiqpdf-next-samples): quickstarts that build and run, the documentation samples as files, the ASP.NET Core and console demo applications, and the HiQPdf Classic demo on the Next engine
- [Documentation](https://www.hiqpdf.com/documentation/hiqpdf-next-dotnet/), [quick start](https://www.hiqpdf.com/hiqpdf-next-quick-start), [online demo](https://www.hiqpdf.com/hiqpdf-next-aspnet-demo)
- [HiQPdf Classic to Next migration guide](https://www.hiqpdf.com/hiqpdf-classic-to-next-migration), [wkhtmltopdf to HiQPdf Next](https://www.hiqpdf.com/wkhtmltopdf-to-hiqpdf-next)
- [NuGet packages](https://www.nuget.org/profiles/HiQPdf), [downloads](https://www.hiqpdf.com/downloads), [licenses](https://www.hiqpdf.com/purchase), [support](https://www.hiqpdf.com/support)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: [SECURITY.md](SECURITY.md).

## License

The files of this repository are under the MIT license. HiQPdf Next is commercial software from HiQPdf Software; without a serial number it runs in demo mode.
