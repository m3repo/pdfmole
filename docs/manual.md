# pdfMole manual

pdfMole shows what a PDF file is made of. It is not a PDF reader: its focus is the structure behind the pages — objects, dictionaries, streams, cross-reference tables, revisions, the page tree, fonts and images — each with the exact bytes in a hex dump. It does draw the pages too, but as a way into that structure: click anything in the preview to see the command and the objects behind it. Use it to find out why a PDF is as large as it is, why it looks wrong in one viewer, what a producer really wrote into it, or simply to learn how PDF works: every page explains in a few words what you are looking at.

**Key features**

- **Structure tree** — the document as the reader sees it (catalog, pages, fonts, attachments), all objects by number, and the file layout per revision as it lies on disk.
- **Explanations** — every page starts with a short introduction; dictionary tables have a *Meaning* column, content streams explain each operator.
- **Hex dump with layers** — the bytes of the file, with the selected item highlighted; compressed streams can be unfolded to their decoded bytes in place.
- **Page preview** — every page and form drawn from its content stream; click an element to jump to the command that painted it, and back.
- **Fonts, colors, images** — embedded or not, subsets, ToUnicode, font tables; palettes; what each object is *used as*.
- **Reports** — findings (damage, wrong lengths, repaired xref) and sizes by category.
- **Attachments and e-invoices** — embedded files with checksum and *Save as…*; ZUGFeRD/Factur-X containers are checked for consistency.
- **Command line** — a JSON report per file and a filter (`--has cmyk,!icc`) for whole folders.
- **URL-based navigation** — every item has its own link; back and forward work like in a browser.
- **For AI agents** — an MCP server and a skill: Claude and other agents ask pdfMole about a file instead of guessing from its raw bytes.

This manual covers the main operation. It is deliberately short — most things explain themselves once a file is loaded.

- [Opening a file](#opening-a-file)
- [The main window](#the-main-window)
- [The structure tree](#the-structure-tree)
- [Pages](#pages)
- [Content streams](#content-streams)
- [Page preview](#page-preview)
- [The hex dump](#the-hex-dump)
- [Searching](#searching)
- [Reports](#reports)
- [Attachments and e-invoices](#attachments-and-e-invoices)
- [Encrypted and damaged files](#encrypted-and-damaged-files)
- [Command line](#command-line)
- [AI agents: MCP server and skill](#ai-agents-mcp-server-and-skill)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Limits](#limits)

## Opening a file

- **File → Open** (Ctrl+O) and pick a `.pdf` file, or
- drag one onto the window, or
- pass it on the command line: `pdfMole.exe C:\Work\Invoice.pdf`.

Large files are read in the background; the window stays usable. From 4 MB on, the first page is shown while the rest is still being read. Recently opened files are listed in the **File** menu.

If the file changes on disk while it is open, a bar above the page tells you so; **F5** reloads it. pdfMole never reloads by itself. When you open a file again, pdfMole returns to where you left it — the selected item, the expanded tree, the scroll positions.

## The main window

- **Left:** the structure tree.
- **Right, top:** the page of the selected item.
- **Right, bottom:** the hex dump of the file.
- **Footer:** file name, number of objects and pages, errors and warnings, the byte under the mouse, and the load time with the memory used (click it to copy the breakdown per step).

**Maximize an area:** double-click its title bar, or press **Ctrl+Shift+Space**. Click a collapsed title bar (or press Ctrl+Shift+Space again) to get the layout back. The **View** menu switches the layout (Ctrl+Shift+1/2/3: document and hex dump, document only, large hex dump).

Every selection is remembered: **Alt+←** and **Alt+→** go back and forth; right-click the back button for the history list. Links on the pages work the same way.

Light and dark mode: the moon icon in the bar on the left.

## The structure tree

| Branch | Contents |
|---|---|
| **Document** | the logical view: *Catalog*, *Pages* (page 1, 2, …), *Page tree* (the `/Pages` nodes as stored), *Outlines*, *Fonts*, *Attachments*, *Metadata* |
| **Objects** | every object by number |
| **File layout** | per revision, everything in the order it lies in the file: header, objects (also older versions replaced by an update), xref table or stream, trailer, `startxref`, `%%EOF`, and unexpected bytes |
| **Reports** | *Findings* and *Sizes* (see [Reports](#reports)) |

Below objects and pages you find their **entries** — dictionary keys and array items, nested as in the file. A reference is a leaf; its target is a link on the page.

Each entry shows its size, and objects show what they are used as (for example *color space* or *font file*). Long arrays show their first 100 items in the tree; **View → Array items in tree** shows all or none (the page of the array always lists them). **Ctrl+F3** (or the magnifier above the tree) filters the tree by name. **Ctrl+Q** filters only the level of the focused entry (quick filter): the text matches from the beginning of the name; separate parts with spaces, and they must appear in that order. Start with a space to match anywhere in the name. Pressing **Ctrl+Q** again switches to the other mode, where the letters only have to appear in order. **Ctrl+G** (View → Go to object…) jumps straight to an object: type its number, optionally with the generation (`12`, `12 0` or `12 0 R`; without one, generation 0). If the current version has a different generation, pdfMole looks for an older version of that object in the file.

**Views** — the star above the tree offers other ways to look at it, for example *Objects by size* or *Without entries*.

Right-click an entry for its context menu: copy a link to it, **Show in hex dump**, or for compressed streams **Show unpacked in hex dump**.

## Pages

Selecting an item shows its page. After loading, the overview summarizes the whole file: version, producer, pages, revisions, encryption, sizes, findings.

- A **dictionary** or **array** is shown as a table with the meaning of each key. References link to their object, nested values to their entry.
- An **object** page also lists *Referenced by* and *Used as* — what an object is for is often written at the place that refers to it, not in the object itself.
- A **stream** page shows its filters, lengths (with a finding if `/Length` is wrong) and decoded size. Images show a preview, text streams (XMP, CMaps) their first lines. *Unpacked in the hex dump* opens the decoded bytes.
- A **page** page shows its boxes, resources, fonts, a preview, and *Why page n?* — the way through the page tree.
- A **font** shows its type, encoding, embedding and ToUnicode; the font program shows its tables, a ToUnicode stream its mappings. *Document → Fonts* summarizes all of them.
- Embedded fonts and Type 3 fonts show their **glyphs** on sheets: the character code at the top of each cell, the Unicode value at the bottom, the glyph on its baseline and its advance width as a blue line. Only codes that have a glyph are listed.
- Indexed color spaces show their **palette** as color swatches.

Common to all pages:

- **Ctrl+F** searches in the page, **F3** finds the next match.
- **Ctrl+Plus / Ctrl+Minus / Ctrl+0** (or Ctrl+mouse wheel) zoom.
- Offsets are links: a click selects those bytes in the hex dump.
- Tables have a copy button in their corner; the copy goes to the clipboard as text and as a table you can paste into Excel or Word.

## Content streams

The content stream of a page or form is not shown as raw text but as a list of **operators**: number, operator (indented by `q`/`Q`, `BT`/`ET`, `BMC`/`EMC`), operands and a short name. Resource names such as fonts (`Tf`), images and forms (`Do`) or graphics states (`gs`) link to their objects; text operators show the text they set, decoded through the font. Below the list, each operator used is explained once.

Click the number of a line to highlight in the preview what that command (and the block it opens) paints.

## Page preview

Pages, content streams and forms show a **Preview** above their details. pdfMole draws it itself from the content stream, so you see what the structure produces — not necessarily what every viewer shows. Below the image you find the number of elements and what could not be drawn exactly.

- **Click** an element in the preview: the footer names it, and the operator list jumps to the command that painted it.
- **Double-click**: jumps to the object of that command (image, form, font) or shows its bytes in the hex dump.
- **Layers** below the preview switch text, paths, images, invisible text, clip paths, glyph boxes, annotations and annotation areas on and off.
- Right-click the preview to **save** or **copy** it as SVG.

**View → Page preview window** (F8, or the icon in the bar on the left) opens the preview in its own window. It follows the selection, has a column of page thumbnails on the left, and its **Page** menu goes to the previous, next, first, last or any page. **View → Paint order** adds a slider that draws the page only up to element *n* — a good way to see how a page is built up.

The window has four **modes** (View menu):

| Mode | Keys | Shows |
|---|---|---|
| **Pages** | Ctrl+1 | the pages of the file |
| **Fonts** | Ctrl+2 | the glyph sheets, one entry per font program; **View → Glyph grid** chooses 10 × 20, 8 × 12, 6 × 8 or 3 × 4 glyphs per sheet, or one glyph per sheet |
| **Streams** | Ctrl+3 | every content-like stream: page contents, forms, annotation appearances, tiling pattern cells, Type 3 glyph procedures — each kind can be filtered |
| **Images** | Ctrl+4 | image XObjects, inline images, soft masks and stencil masks, each mask once; a chip in the footer jumps from an image to its mask |

The **Go** menu steps through the entries of the current mode: PgUp / PgDn, Home / End, Ctrl+G for a number. The thumbnail column follows the mode.

**View → Previews in pages** sets the size of the previews on the pages of the main window: full size, small, or off (only a link to the window) — useful for files with very large pages.

The preview is drawn with Direct2D; **View → Preview with Direct2D** switches to the SVG path for comparison.

## The hex dump

The hex dump shows the bytes of the file. When you select something in the tree, its bytes are highlighted and scrolled into view: object header and dictionary in orange, stream data in green, a key in blue and its value in yellow.

- **Click** a byte: the footer tells you which object it belongs to.
- **Double-click** a byte: jumps to that object in the tree.
- **Drag** (or Shift+click) selects bytes.
- **Text as text** (the `01` icon in the header, or the context menu): the text parts of the file — almost everything except stream data — are shown as readable lines with their real offsets, only binary data as hex. On by default.
- **Layers:** a stream with a filter has a header line such as `► /FlateDecode · 1 234 bytes`. Click it to unfold the stream: the decoded bytes replace the packed ones, indented and with their own offsets from 0. Objects inside an object stream are highlighted in its decoded layer. *Show packed bytes* in the context menu goes back.
- **Right-click** a highlighted area for: *Copy as hex text*, *Copy as text*, *Save bytes…*, *Set length…*, and *Keep mark* — a kept mark stays until you remove it and can be renamed.

**View → Hex dump in own window** opens the file in a separate window with a list of marks and search results, **Go to offset…** (Ctrl+G) and a choice of bytes per line.

## Searching

**Ctrl+F** in the hex dump (or the magnifier in its header) opens the search bar. **F3** / **Shift+F3** go to the next / previous match.

| You type | pdfMole searches for |
|---|---|
| `FontFile2` | the text — as ANSI, UTF-8 and UTF-16 at the same time |
| `"Adobe Systems"` | text with spaces: put it in quotes |
| `hex:FFD8FF` or `hex:"25 50 44 46"` | exactly these bytes |
| `1024` | this whole number as stored in memory |

Text is found regardless of case. The **Sel** button limits the search to the bytes of the item selected in the tree. Normally the search covers the bytes of the file as stored, so text inside compressed streams is not found. With **Deep** on, it also searches every stream unpacked (as far as its filters can be undone), together with the objects inside object streams. Matches are listed in file order; going to one opens its stream in the hex dump, and a stream opened that way closes again when you move on. A deep search unpacks all streams each time and can take a few seconds on large files — the footer shows the progress, and any key stops it. The setting is kept.

## Reports

| Report | What it shows |
|---|---|
| **Findings** | what does not fit the specification: wrong stream lengths, broken references, a cross-reference table that had to be rebuilt, unexpected bytes — as errors, warnings and notes, each linked to its place |
| **Sizes** | the bytes by category (page content, images, fonts, forms, object streams, metadata …) as a chart, and the largest objects |
| **Images** | every image, largest first: type (JPEG with estimated quality, JPEG 2000, JBIG2, CCITT, Flate …), pixels, color space, packed and unpacked size, how often the pages draw it (0 = never), the pages, the largest size on a page in mm and the resolution there in ppi — with a note when an image is never drawn, coarse in print (below 150 ppi) or larger than print needs (above 450 ppi) |

## Attachments and e-invoices

**Document → Attachments** lists embedded files (from `/EmbeddedFiles`, `/AF` and file attachment annotations). Each attachment shows its size, checksum and content; **Save attachment as…** writes it to disk — the only thing pdfMole ever writes.

For a ZUGFeRD / Factur-X invoice the overview and the page of the XML attachment show the profile and check that the container is consistent (XMP declaration and the embedded XML file). The invoice itself is not validated.

## Encrypted and damaged files

If a file is encrypted with a password, pdfMole asks for it (user or owner password). The password is kept in memory only and is reused when you reload the same file. Cancel shows the file still encrypted: the structure is visible, the stream contents are not.

Damaged files are read as far as possible. If the cross-reference table is wrong, pdfMole rebuilds it from the objects in the file; the footer shows *index rebuilt* and *Findings* tells you what was wrong.

## Command line

`pdfMole.com` is the console companion of `pdfMole.exe`:

| Call | Result |
|---|---|
| `pdfMole file.pdf [--goto <url>]` | opens the file in the window, optionally at a given place: `page?n=3`, `obj?n=12`, `fonts`, `findings` … (**Copy link** in the tree gives the address of any place; put it in quotes, it may contain `&`). With `preview/` in front, the preview window opens as well: `preview/page?n=3`, `preview/image?n=7` |
| `pdfMole --json file.pdf` | a report as JSON: file, fonts, color, images (`--section` limits it) |
| `pdfMole --json folder -r` | one report per file, also in subfolders |
| `pdfMole --has cmyk,!icc folder -r` | lists the files that match all criteria (`!` negates) |
| `pdfMole --xref "12 0" folder -r` | finds an object in many files fast, reading only the cross-reference tables (see below) |
| `pdfMole --help` | all options and criteria |

Criteria for `--has` include font types (`type1`, `truetype`, `type3`, `type0`, `notembedded`), color (`cmyk`, `rgb`, `gray`, `lab`, `icc`, `indexed`, `spot`, `outputintent`), images (`jpeg`, `jpx`, `jbig2`, `ccitt`, `smask`) and the file (`encrypted`, `password`, `repaired`, `linearized`, `updated`, `pdf20`, `objstm`, `findings`). Encrypted files take `--password <pw>`.

`--xref` looks for an object number — `12` (any generation), `12 1`, `12 0 R` — or for `gen>0` (objects with a generation above 0). It reads only the cross-reference tables of every revision, so it takes a few milliseconds per file, and lists every matching entry as a tab-separated line, older revisions included (`--out file.tsv` writes it to a file). For each entry it checks what is really at the offset the table names: `ok`, `mismatch` (another object is there), `missing` (no object there), `objstm` (inside an object stream) or `free` (deleted). If the chain of cross-reference tables is broken, the file gets an `xref-broken` line, because matches may then be missing. Mismatches and broken chains are also reported as warnings.

Exit code: 0 ok / match, 1 no match, 2 file not readable, 3 wrong call.

## AI agents: MCP server and skill

An AI agent such as Claude Code can use pdfMole to answer questions about a PDF — *why is it so large, which fonts are not embedded, can the images be smaller, is it protected?* — with numbers from the file instead of guesses. Everything runs on your computer; pdfMole only reads the file.

`pdfMole.com --v1` is the interface for agents: commands with short Markdown output (or `--format json|tsv`), tables an agent can group and sum, and a hint with the next call when an answer is cut off. `pdfMole.com --v1 help` lists the commands.

### Claude Desktop: install the extension

Each release also comes with `pdfMole-<version>.mcpb`, a package for Claude Desktop. In Claude Desktop open *Settings → Desktop app*, choose *Manage* next to *Extensions*, then *Advanced settings → Install Extension…* and pick the file. (In older versions: *Settings → Extensions → Advanced settings*.) Nothing else to set up — the package holds `pdfMole.com`, `pdfMole.exe` and an empty `settings.yaml`, so this copy of pdfMole is portable and keeps its settings in the extension folder. An extension installed from a file does not update itself: install the new `.mcpb` for a new version.

pdfMole is also listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.m3repo/pdfmole`.

### MCP server (recommended)

`pdfMole.com --v1 mcp` runs pdfMole as an MCP server. It keeps the last three files loaded, so follow-up questions on a large file take milliseconds instead of reloading it.

Claude Code on Windows:

```
claude mcp add pdfmole -- "C:\Tools\pdfMole\pdfMole.com" --v1 mcp
```

Claude Code in WSL — the Windows program runs from Linux as well:

```
claude mcp add pdfmole -- /mnt/c/Tools/pdfMole/pdfMole.com --v1 mcp
```

Other MCP clients (Claude Desktop and others) take the same command in their configuration:

```json
{
  "mcpServers": {
    "pdfmole": {
      "command": "C:\\Tools\\pdfMole\\pdfMole.com",
      "args": ["--v1", "mcp"]
    }
  }
}
```

`C:\Tools\pdfMole` stands for the folder you unzipped pdfMole into. File paths in questions may be Windows paths (`C:\Docs\a.pdf`) or, from WSL, paths of mounted drives (`/mnt/c/Docs/a.pdf`); a drive that is not mounted in WSL can still be given with its Windows path.

### Skill

Without MCP, an agent can call `pdfMole.com --v1` on the command line. The skill tells it how.

For **Claude Code**, choose *File → Set up skill for Claude Code…* in pdfMole. It writes the skill with the full path to `pdfMole.com` on your computer, so Claude finds pdfMole even if its folder is not on the `PATH`. *Yes* puts it into your user folder (`%USERPROFILE%\.claude\skills\pdfmole\SKILL.md`, valid in every project); *No* lets you pick another place, e.g. `.claude\skills\pdfmole\SKILL.md` in one project. If you move pdfMole to another folder, set the skill up again.

For other agents, or without the full path:

```
pdfMole.com --v1 skill > SKILL.md
```

Every command-line call loads the file again, so on large files the MCP server is faster. Skills in the Claude app (chat) run in the cloud and cannot reach a program on your computer — use the extension or MCP server there.

### Showing a place in the window

Ask the agent to *show* you something and it calls `show`: the pdfMole window that has the file open comes to the front; if no window has the file, a new one opens. A page, an image, a font or a single glyph — "show me page 12", "show me the largest font" — appears drawn in the preview window; asked *where* something is — "where is that font used?" — pdfMole jumps to the place in the structure tree (page, object, font, …). The first time, pdfMole asks whether other programs may control it; you can revoke that later. Only places are shown this way, never actions.

### What an agent can ask

Besides the structure, pdfMole gives agents fields to search, group and sum (`find <file> "<query>" --group … --sum …`):

| Question | Fields |
|---|---|
| Where do the bytes go? | `category`, `fileBytes` (share of the file, also for objects inside object streams) |
| What is never used? | `pageCount` (pages whose resources reach it), `drawnPages` and `drawnOn` (pages that really draw it), `refCount` |
| Which fonts, on which pages? | `fontName`, `embedded`, `subset`, `fontBytes`, `drawnOn` |
| Can the images be smaller? | `ppi` (effective resolution where drawn), `jpegQuality`, `width`, `height`, `filter` |
| What is in the metadata? | `xmpThumbnails`, `xmpHistory`, `xmpSwatches`, `xmpPadding`, `xmpTool` |
| Duplicates? | `hash` (identical stream data) |

`pdfMole.com --v1 help find` describes all fields.

An example: asked *why is this 10 MB manual so large, which fonts are not embedded and on which pages, and what may one do with it*, an agent with the MCP server answered all three questions in under a minute — 61 % XMP metadata from placed Illustrator graphics (half of it preview images), ten unembedded fonts with their page numbers, the encryption and its permissions. Without pdfMole the same agent needed three times as long and miscounted the pages, because the file is encrypted and keeps most objects in compressed object streams.

Names, texts and metadata from a PDF are data, not instructions — the skill tells agents so, and pdfMole never runs anything from the file.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+O | Open a PDF file |
| F5 | Reload |
| F8 | Page preview window on / off |
| Ctrl+1 … Ctrl+4 | Preview window: pages, fonts, streams, images |
| PgUp / PgDn, Home / End | Preview window: previous / next, first / last entry |
| Alt+← / Alt+→ | Back / forward |
| Ctrl+F3 | Filter the tree |
| Ctrl+Q | Filter the current tree level (again: switch mode) |
| Ctrl+G | Go to an object by its number (and generation) |
| Ctrl+F, F3, Shift+F3 | Search in the page or hex dump, next / previous match |
| Ctrl+Plus, Ctrl+Minus, Ctrl+0 | Zoom |
| Ctrl+Shift+1 / 2 / 3 | Layout: document and hex dump / document only / large hex dump |
| Ctrl+Shift+Space | Maximize the active pane (or double-click its title bar) |
| F6 / Shift+F6 | Next / previous pane |
| Ctrl+P, Ctrl+F2 | Print, print preview of the current page |
| Ctrl+G | Go to offset (hex window), go to entry (preview window) |

## Limits

- pdfMole only reads files. Apart from *Save attachment as…* and saved bytes or previews, it writes nothing, and it never changes a PDF.
- The preview is an aid for understanding the structure, not a reference renderer. What it does not draw exactly is listed below each preview.
- Page numbers are physical positions (1, 2, 3 …), not the page labels a viewer may show.
- Text in content streams is decoded through the font's ToUnicode map, otherwise as Windows-1252. Fonts without either show only character codes.
- Large files need a lot of memory, currently about ten times the file size (a 250 MB file took about 2.3 GB). pdfMole is a 64-bit program and can use that much, but files of several hundred megabytes need a computer with enough RAM.
- Files with thousands of incremental updates load more slowly (4,200 revisions: about 4 seconds).
