# pdfMole

**See what a PDF file is made of.**

![pdfMole: the structure tree, the page of an object with an explanation for every key, and its bytes highlighted in the hex dump of the file](docs/img/pdfmole-objects.png)

pdfMole is a structure browser for PDF files — not a PDF reader. It shows what is inside a file: objects, dictionaries, streams, the cross-reference table, incremental updates, the page tree, fonts and images. Every element comes with its bytes, highlighted in a hex dump of the actual file. A page preview leads back from what you see on the page to the content-stream command that drew it.

> **Public beta.** pdfMole is free to use. Features may still change; feedback and bug reports are welcome (see [Issues](../../issues)). If a file is shown wrongly, please open an issue — and, only if it holds nothing private, attach the PDF.

## What it does

- **Structure tree** — document (catalog, pages, page tree, outlines, metadata, fonts, attachments), all objects by number, the file layout per revision (header, objects including older versions, xref, trailer, `%%EOF`, gaps) and reports.
- **A page for every node** — dictionaries and arrays as tables with links to referenced objects, a short explanation for every key, "referenced by" and "used as" (what an object is used for, taken from where it is referenced).
- **Streams** — filter chain, lengths and decoded size; content streams as a list of operators with the text they set; fonts with their SFNT tables and `cmap`; ToUnicode maps; colour palettes; XMP and other text streams.
- **Hex dump of the real file** — select a node and its bytes are highlighted; click a byte to see which object it belongs to. Text parts are shown as text, binary parts as hex. Compressed streams can be unpacked in place.
- **Page preview** — pages, form XObjects and annotations, drawn with Direct2D. Click into the preview to jump to the operator that drew it; switch layers on and off; step through the paint order.
- **Reports** — *Findings*: wrong `/Length`, broken xref, missing ToUnicode where it matters, and other problems a reader silently repairs. *Sizes*: where the bytes go. *Images*: every image with its type, packed and unpacked size, how often it is drawn and its effective resolution on the page.
- **Search** — in the hex dump (text, numbers, bytes; optionally inside unpacked streams), filter the tree or one level of it, jump to an object by its number (Ctrl+G).
- **Encrypted files** — opens files protected with a user password (up to AES-256).
- **Attachments and e-invoices** — embedded files with checksum; ZUGFeRD / Factur-X containers are checked for consistency (the invoice data itself is not validated).
- **Command line** — `pdfMole.com` writes a JSON report, lists the files that match given criteria, or finds objects across many files through their cross-reference tables.

## Download

**[Download from Releases](../../releases)** — during the beta, releases are marked as pre-release. pdfMole is portable: signed programs in a ZIP file — no installer, no setup. Unzip and run.

The ZIP holds `pdfMole.exe` (the window) and `pdfMole.com` (the command line). The empty `settings.yaml` next to them keeps all settings in that folder; delete it to store them in your profile instead.

Requires 64-bit Windows 10 or later. More about pdfMole, with screenshots: [smart-software-tools.com/pdfmole](https://smart-software-tools.com/pdfmole/).

**Claude Desktop:** `pdfMole-<version>.mcpb` from the same release installs pdfMole as an extension — ask Claude about a PDF, and say "show me page 12" to see it in the pdfMole window. See [AI agents](docs/manual.md#ai-agents-mcp-server-and-skill).

## Quick start

1. Start `pdfMole.exe` and open a PDF (**File → Open**, Ctrl+O), or drag it onto the window.
2. Browse the tree on the left; the page on the right explains the selected node, the hex dump below shows its bytes.
3. Press F8 for the page preview in its own window.

The [manual](docs/manual.md) explains the rest — it is also built in (**? → Manual**, F1) and [online on the website](https://smart-software-tools.com/pdfmole/manual/).

## Command line

```
pdfMole.com --json file.pdf                      report as JSON
pdfMole.com --has type3,!icc -r C:\Archive       list PDFs with Type 3 fonts and without ICC colour
pdfMole.com --xref "gen>0" -r C:\Archive         objects with a generation above 0, checked in every file
pdfMole.com file.pdf                             open the file in the window
```

`pdfMole.com --help` lists all switches and criteria.

## Good to know

- **Read-only.** pdfMole never changes a PDF. The only thing it writes is an attachment you explicitly save.
- **Offline.** pdfMole does not import a single networking DLL — no telemetry, no update checks. Every release is checked against a baseline of its imports before it is signed.
- **Not a full viewer.** The preview is meant to explain the structure. Some things are not drawn yet: mesh and function-based shadings, and JBIG2 images in the rarely used Huffman, MMR or halftone coding — those show as a placeholder that names the reason.
- **Memory.** Large files currently need about ten times their size in memory (250 MB → about 2.3 GB).
- If the file changes on disk while it is open, pdfMole offers to reload it (F5) — it never reloads silently.

## Support pdfMole

If pdfMole is useful to you, a ⭐ **star** on this repository or a mention to a colleague helps a lot — that is how others find it. Thank you!

## More tools

pdfMole is one of the [Smart Software Tools](https://smart-software-tools.com/) — the website lists the other tools by the same author, such as binMole.

## License

Free to use; redistribution of the unmodified program is allowed. See [LICENSE.md](LICENSE.md); third-party components are listed there as well. The source code of pdfMole is not published.
