# pdfScope

**See what a PDF file is made of.**

<!-- Screenshot or GIF to follow (only own or freely licensed PDFs) -->

pdfScope is a structure browser for PDF files — not a PDF reader. It shows what is inside a file: objects, dictionaries, streams, the cross-reference table, incremental updates, the page tree, fonts and images. Every element comes with its bytes, highlighted in a hex dump of the actual file. A page preview leads back from what you see on the page to the content-stream command that drew it.

> **Public beta.** pdfScope is free to use. Features may still change; feedback and bug reports are welcome (see [Issues](../../issues)). If a file is shown wrongly, please open an issue — and, only if it holds nothing private, attach the PDF.

## What it does

- **Structure tree** — document (catalog, pages, page tree, outlines, metadata, fonts, attachments), all objects by number, the file layout per revision (header, objects including older versions, xref, trailer, `%%EOF`, gaps) and reports.
- **A page for every node** — dictionaries and arrays as tables with links to referenced objects, a short explanation for every key, "referenced by" and "used as" (what an object is used for, taken from where it is referenced).
- **Streams** — filter chain, lengths and decoded size; content streams as a list of operators with the text they set; fonts with their SFNT tables and `cmap`; ToUnicode maps; colour palettes; XMP and other text streams.
- **Hex dump of the real file** — select a node and its bytes are highlighted; click a byte to see which object it belongs to. Text parts are shown as text, binary parts as hex. Compressed streams can be unpacked in place.
- **Page preview** — pages, form XObjects and annotations, drawn with Direct2D. Click into the preview to jump to the operator that drew it; switch layers on and off; step through the paint order.
- **Findings** — wrong `/Length`, broken xref, missing ToUnicode where it matters, and other problems a reader silently repairs.
- **Encrypted files** — opens files protected with a user password (up to AES-256).
- **Attachments and e-invoices** — embedded files with checksum; ZUGFeRD / Factur-X containers are checked for consistency (the invoice data itself is not validated).
- **Command line** — `pdfScope.com` writes a JSON report or lists the files that match given criteria.

## Download

**[Download from Releases](../../releases)** — during the beta, releases are marked as pre-release. pdfScope is portable: signed programs in a ZIP file — no installer, no setup. Unzip and run.

The ZIP holds `pdfScope.exe` (the window) and `pdfScope.com` (the command line). The empty `settings.yaml` next to them keeps all settings in that folder; delete it to store them in your profile instead.

Requires 64-bit Windows 10 or later.

## Quick start

1. Start `pdfScope.exe` and open a PDF (**File → Open**, Ctrl+O), or drag it onto the window.
2. Browse the tree on the left; the page on the right explains the selected node, the hex dump below shows its bytes.
3. Press F8 for the page preview in its own window.

The [manual](docs/manual.md) explains the rest — it is also built in (**? → Manual**, F1).

## Command line

```
pdfScope.com --json file.pdf                      report as JSON
pdfScope.com --has type3,!icc -r C:\Archive       list PDFs with Type 3 fonts and without ICC colour
pdfScope.com file.pdf                             open the file in the window
```

`pdfScope.com --help` lists all switches and criteria.

## Good to know

- **Read-only.** pdfScope never changes a PDF. The only thing it writes is an attachment you explicitly save.
- **Offline.** pdfScope does not import a single networking DLL — no telemetry, no update checks. Every release is checked against a baseline of its imports before it is signed.
- **Not a full viewer.** The preview is meant to explain the structure. Some things are not drawn yet: JBIG2 images (shown as a placeholder), mesh and function-based shadings.
- If the file changes on disk while it is open, pdfScope offers to reload it (F5) — it never reloads silently.

## License

Free to use; redistribution of the unmodified program is allowed. See [LICENSE.md](LICENSE.md); third-party components are listed there as well. The source code of pdfScope is not published.
