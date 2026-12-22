# pdfMole-Handbuch

pdfMole zeigt, woraus eine PDF-Datei besteht. Es ist kein PDF-Reader: Im Mittelpunkt steht die Struktur hinter den Seiten — Objekte, Dictionaries, Streams, Querverweistabellen, Revisionen, der Seitenbaum, Schriften und Bilder — jeweils mit den genauen Bytes in einem Hex-Dump. Die Seiten zeichnet es auch, aber als Einstieg in diese Struktur: Klicken Sie in der Vorschau auf irgendetwas, um den Befehl und die Objekte dahinter zu sehen. So finden Sie heraus, warum ein PDF so groß ist, warum es in einem Viewer falsch aussieht, was ein Erzeuger wirklich hineingeschrieben hat — oder Sie lernen einfach, wie PDF funktioniert: Jede Seite erklärt in wenigen Worten, was Sie gerade sehen.

**Das Wichtigste**

- **Strukturbaum** — das Dokument, wie der Leser es sieht (Katalog, Seiten, Schriften, Anhänge), alle Objekte nach Nummer und der Dateiaufbau je Revision, wie er auf der Platte liegt.
- **Erklärungen** — jede Seite beginnt mit einer kurzen Einführung; Tabellen zu Dictionaries haben eine Spalte *Bedeutung*, bei Content-Streams wird jeder Operator erklärt.
- **Hex-Dump mit Ebenen** — die Bytes der Datei, der ausgewählte Eintrag ist hervorgehoben; gepackte Streams lassen sich an Ort und Stelle zu ihren dekodierten Bytes aufklappen.
- **Seitenvorschau** — jede Seite und jedes Formular, gezeichnet aus dem Content-Stream; ein Klick auf ein Element springt zu dem Befehl, der es gezeichnet hat, und zurück.
- **Schriften, Farben, Bilder** — eingebettet oder nicht, Teilmengen, ToUnicode, Schrifttabellen; Paletten; wozu jedes Objekt *benutzt* wird.
- **Berichte** — Befunde (Schäden, falsche Längen, reparierte xref) und Größen nach Kategorie.
- **Anhänge und E-Rechnungen** — eingebettete Dateien mit Prüfsumme und *Anhang speichern unter…*; ZUGFeRD-/Factur-X-Container werden auf Stimmigkeit geprüft.
- **Kommandozeile** — ein JSON-Bericht je Datei und ein Filter (`--has cmyk,!icc`) für ganze Ordner.
- **Navigation über URLs** — jeder Eintrag hat seinen eigenen Link; Zurück und Vor funktionieren wie im Browser.
- **Für KI-Agenten** — ein MCP-Server und ein Skill: Claude und andere Agenten fragen pdfMole nach einer Datei, statt aus ihren rohen Bytes zu raten.

Dieses Handbuch beschreibt die wichtigsten Bedienschritte. Es ist bewusst kurz — das meiste erklärt sich von selbst, sobald eine Datei geladen ist.

- [Eine Datei öffnen](#eine-datei-öffnen)
- [Das Hauptfenster](#das-hauptfenster)
- [Der Strukturbaum](#der-strukturbaum)
- [Seiten](#seiten)
- [Content-Streams](#content-streams)
- [Seitenvorschau](#seitenvorschau)
- [Der Hex-Dump](#der-hex-dump)
- [Suchen](#suchen)
- [Berichte](#berichte)
- [Anhänge und E-Rechnungen](#anhänge-und-e-rechnungen)
- [Verschlüsselte und beschädigte Dateien](#verschlüsselte-und-beschädigte-dateien)
- [Kommandozeile](#kommandozeile)
- [KI-Agenten: MCP-Server und Skill](#ki-agenten-mcp-server-und-skill)
- [Tastenkürzel](#tastenkürzel)
- [Grenzen](#grenzen)

## Eine Datei öffnen

- Wählen Sie über **Datei → Öffnen** (Strg+O) eine `.pdf`-Datei, oder
- ziehen Sie eine auf das Fenster, oder
- übergeben Sie sie auf der Kommandozeile: `pdfMole.exe C:\Work\Invoice.pdf`.

Große Dateien werden im Hintergrund gelesen; das Fenster bleibt bedienbar. Ab 4 MB erscheint die erste Seite schon, während der Rest noch gelesen wird. Zuletzt geöffnete Dateien stehen im Menü **Datei**.

Ändert sich die Datei auf der Platte, während sie geöffnet ist, sagt es eine Leiste über der Seite; **F5** lädt neu. Von selbst lädt pdfMole nie neu. Öffnen Sie eine Datei wieder, kehrt pdfMole dorthin zurück, wo Sie aufgehört haben — der ausgewählte Eintrag, der aufgeklappte Baum, die Rollpositionen.

## Das Hauptfenster

- **Links:** der Strukturbaum.
- **Rechts oben:** die Seite des ausgewählten Eintrags.
- **Rechts unten:** der Hex-Dump der Datei.
- **Fußzeile:** Dateiname, Anzahl der Objekte und Seiten, Fehler und Warnungen, das Byte unter der Maus sowie die Ladezeit mit dem belegten Speicher (ein Klick darauf kopiert die Aufschlüsselung je Schritt).

**Einen Bereich maximieren:** Doppelklicken Sie auf seine Titelleiste oder drücken Sie **Strg+Umschalt+Leertaste**. Ein Klick auf eine eingeklappte Titelleiste (oder noch einmal Strg+Umschalt+Leertaste) stellt die Aufteilung wieder her. Das Menü **Ansicht** wechselt die Aufteilung (Strg+Umschalt+1/2/3: Dokument und Hex-Dump, nur Dokument, Hex-Dump groß).

Jede Auswahl wird gemerkt: **Alt+←** und **Alt+→** gehen zurück und vor; ein Rechtsklick auf den Zurück-Knopf zeigt die Verlaufsliste. Links auf den Seiten funktionieren genauso.

Heller und dunkler Modus: das Mond-Symbol in der Leiste links.

## Der Strukturbaum

| Zweig | Inhalt |
|---|---|
| **Dokument** | die logische Sicht: *Katalog*, *Seiten* (Seite 1, 2, …), *Seitenbaum* (die `/Pages`-Knoten, wie sie gespeichert sind), *Lesezeichen*, *Schriften*, *Anhänge*, *Metadaten* |
| **Objekte** | jedes Objekt nach Nummer |
| **Dateiaufbau** | je Revision alles in der Reihenfolge, in der es in der Datei liegt: Kopf, Objekte (auch ältere, durch eine Änderung ersetzte Fassungen), xref-Tabelle oder -Stream, Trailer, `startxref`, `%%EOF` und unerwartete Bytes |
| **Berichte** | *Befunde*, *Größen* und *Bilder* (siehe [Berichte](#berichte)) |

Unter Objekten und Seiten finden Sie ihre **Einträge** — Dictionary-Schlüssel und Array-Elemente, verschachtelt wie in der Datei. Ein Verweis hat im Baum keine Kinder; sein Ziel ist ein Link auf der Seite.

Jeder Eintrag zeigt seine Größe, und Objekte zeigen, wozu sie benutzt werden (zum Beispiel als Farbraum oder Schriftdatei). Lange Arrays zeigen im Baum ihre ersten 100 Elemente; über **Ansicht → Array-Einträge im Baum** zeigen Sie alle oder keine (die Seite des Arrays führt sie immer auf). **Strg+F3** (oder die Lupe über dem Baum) filtert den Baum nach Namen. **Strg+Q** filtert nur die Ebene des fokussierten Eintrags (Schnellfilter): Der Text wird ab dem Anfang des Namens verglichen; trennen Sie Teile mit Leerzeichen, sie müssen in dieser Reihenfolge vorkommen. Beginnen Sie mit einem Leerzeichen, um überall im Namen zu suchen. Noch einmal **Strg+Q** schaltet in den anderen Modus um, in dem die Buchstaben nur in dieser Reihenfolge vorkommen müssen. **Strg+G** (Ansicht → Zum Objekt…) springt direkt zu einem Objekt: Tippen Sie seine Nummer, wahlweise mit der Generation (`12`, `12 0` oder `12 0 R`; ohne Angabe gilt Generation 0). Hat die aktuelle Fassung eine andere Generation, sucht pdfMole in der Datei nach einer älteren Fassung dieses Objekts.

**Ansichten** — der Stern über dem Baum bietet andere Sichten auf den Baum, zum Beispiel *Objekte nach Größe* oder *Ohne Einträge*.

Ein Rechtsklick auf einen Eintrag öffnet sein Kontextmenü: einen Link darauf kopieren, **Im Hex-Dump zeigen** oder bei gepackten Streams **Entpackt im Hex-Dump zeigen**.

## Seiten

Wählen Sie einen Eintrag, erscheint seine Seite. Nach dem Laden fasst die Übersicht die ganze Datei zusammen: Version, Erzeuger, Seiten, Revisionen, Verschlüsselung, Größen, Befunde.

- Ein **Dictionary** oder **Array** erscheint als Tabelle mit der Bedeutung jedes Schlüssels. Verweise führen zu ihrem Objekt, verschachtelte Werte zu ihrem Eintrag.
- Die Seite eines **Objekts** nennt außerdem *Verwiesen von* und *Benutzt als* — wozu ein Objekt dient, steht oft an der Stelle, die darauf verweist, nicht im Objekt selbst.
- Die Seite eines **Streams** zeigt seine Filter, Längen (mit einem Befund, wenn `/Length` falsch ist) und die dekodierte Größe. Bilder zeigen eine Vorschau, Text-Streams (XMP, CMaps) ihre ersten Zeilen. *Entpackt im Hex-Dump* öffnet die dekodierten Bytes.
- Eine **Seite** des Dokuments zeigt ihre Boxen, Ressourcen, Schriften, eine Vorschau und *Warum Seite n?* — den Weg durch den Seitenbaum.
- Eine **Schrift** zeigt Typ, Kodierung, Einbettung und ToUnicode; das Schriftprogramm zeigt seine Tabellen, ein ToUnicode-Stream seine Zuordnungen. *Dokument → Schriften* fasst alle zusammen.
- Eingebettete Schriften und Type-3-Schriften zeigen ihre **Glyphen** auf Blättern: oben in jeder Zelle der Zeichencode, unten der Unicode-Wert, dazwischen die Glyphe auf ihrer Grundlinie und ihre Vorschubbreite als blaue Linie. Aufgeführt sind nur Codes, zu denen es eine Glyphe gibt.
- Indizierte Farbräume zeigen ihre **Palette** als Farbfelder.

Für alle Seiten gilt:

- **Strg+F** sucht auf der Seite, **F3** findet den nächsten Treffer.
- **Strg+Plus / Strg+Minus / Strg+0** (oder Strg+Mausrad) zoomen.
- Offsets sind Links: Ein Klick markiert diese Bytes im Hex-Dump.
- Tabellen haben in der Ecke einen Kopierknopf; die Kopie liegt als Text und als Tabelle in der Zwischenablage, die Sie in Excel oder Word einfügen können.

## Content-Streams

Der Content-Stream einer Seite oder eines Formulars erscheint nicht als roher Text, sondern als Liste von **Operatoren**: Nummer, Operator (eingerückt nach `q`/`Q`, `BT`/`ET`, `BMC`/`EMC`), Operanden und ein kurzer Name. Ressourcennamen wie Schriften (`Tf`), Bilder und Formulare (`Do`) oder Grafikzustände (`gs`) führen zu ihren Objekten; Textoperatoren zeigen den gesetzten Text, dekodiert über die Schrift. Unter der Liste ist jeder benutzte Operator einmal erklärt.

Klicken Sie auf die Nummer einer Zeile, um in der Vorschau hervorzuheben, was dieser Befehl (und der Block, den er öffnet) zeichnet.

## Seitenvorschau

Seiten, Content-Streams und Formulare zeigen über ihren Details eine **Vorschau**. pdfMole zeichnet sie selbst aus dem Content-Stream; Sie sehen also, was die Struktur ergibt — nicht unbedingt, was jeder Viewer zeigt. Unter dem Bild stehen die Anzahl der Elemente und was sich nicht genau zeichnen ließ.

- **Klick** auf ein Element in der Vorschau: Die Fußzeile nennt es, und die Operatorliste springt zu dem Befehl, der es gezeichnet hat.
- **Doppelklick**: springt zum Objekt dieses Befehls (Bild, Formular, Schrift) oder zeigt seine Bytes im Hex-Dump.
- **Ebenen** unter der Vorschau schalten Text, Pfade, Bilder, unsichtbaren Text, Clip-Pfade, Glyphen-Boxen, Anmerkungen und Anmerkungsflächen ein und aus.
- Per Rechtsklick auf die Vorschau **speichern** oder **kopieren** Sie sie als SVG.

**Ansicht → Fenster Seitenvorschau** (F8 oder das Symbol in der Leiste links) öffnet die Vorschau in einem eigenen Fenster. Es folgt der Auswahl, hat links eine Spalte mit Miniaturen der Seiten, und über sein Menü **Gehe zu** kommen Sie zur vorherigen, nächsten, ersten, letzten oder einer beliebigen Seite. **Ansicht → Malreihenfolge** blendet einen Schieberegler ein, der die Seite nur bis Element *n* zeichnet — so sehen Sie gut, wie eine Seite aufgebaut ist.

Das Fenster hat vier **Modi** (Menü Ansicht):

| Modus | Tasten | Zeigt |
|---|---|---|
| **Seiten** | Strg+1 | die Seiten der Datei |
| **Schriften** | Strg+2 | die Glyphenblätter, ein Eintrag je Schriftprogramm; **Ansicht → Glyphenraster** wählt 10 × 20, 8 × 12, 6 × 8 oder 3 × 4 Glyphen je Blatt oder eine Glyphe je Blatt |
| **Streams** | Strg+3 | jeden Stream mit Zeichenbefehlen: Seiteninhalte, Formulare, Erscheinungen von Anmerkungen, Zellen von Kachelmustern, Type-3-Glyphenprozeduren — jede Art lässt sich filtern |
| **Bilder** | Strg+4 | Bild-XObjects, Inline-Bilder, Soft-Masks und Stencil-Masken, jede Maske einmal; ein Feld in der Fußzeile springt von einem Bild zu seiner Maske |

Das Menü **Gehe zu** blättert durch die Einträge des jeweiligen Modus: Bild↑ / Bild↓, Pos1 / Ende, Strg+G für eine Nummer. Die Spalte mit den Miniaturen folgt dem Modus.

**Ansicht → Vorschauen in Seiten** legt fest, wie groß die Vorschauen auf den Seiten des Hauptfensters sind: volle Größe, klein oder aus (nur ein Link auf das Fenster) — nützlich bei Dateien mit sehr großen Seiten.

Gezeichnet wird die Vorschau mit Direct2D; **Ansicht → Vorschau mit Direct2D** schaltet zum Vergleich auf den Weg über SVG um.

## Der Hex-Dump

Der Hex-Dump zeigt die Bytes der Datei. Wählen Sie etwas im Baum, werden seine Bytes hervorgehoben und in den sichtbaren Bereich gerollt: Objektkopf und Dictionary in Orange, Stream-Daten in Grün, ein Schlüssel in Blau und sein Wert in Gelb.

- **Klick** auf ein Byte: Die Fußzeile nennt das Objekt, zu dem es gehört.
- **Doppelklick** auf ein Byte: springt im Baum zu diesem Objekt.
- **Ziehen** (oder Umschalt+Klick) markiert Bytes.
- **Text als Text** (das Symbol `01` in der Titelleiste oder das Kontextmenü): Die Textteile der Datei — fast alles außer Stream-Daten — erscheinen als lesbare Zeilen mit ihren echten Offsets, nur binäre Daten als Hex. Ist von Anfang an eingeschaltet.
- **Ebenen:** Ein Stream mit Filter hat eine Kopfzeile wie `► /FlateDecode · 1 234 bytes`. Ein Klick darauf klappt den Stream auf: Die dekodierten Bytes ersetzen die gepackten, eingerückt und mit eigenen Offsets ab 0. Objekte in einem Objekt-Stream werden in dessen dekodierter Ebene hervorgehoben. *Gepackte Bytes zeigen* im Kontextmenü führt zurück.
- **Rechtsklick** auf einen hervorgehobenen Bereich bietet: *Als Hex-Text kopieren*, *Als Text kopieren*, *Bytes speichern…*, *Länge festlegen…* und *Marke behalten* — eine behaltene Marke bleibt, bis Sie sie entfernen, und lässt sich umbenennen.

**Ansicht → Hex-Dump im eigenen Fenster** öffnet die Datei in einem eigenen Fenster mit einer Liste der Marken und Suchtreffer, **Gehe zu Offset…** (Strg+G) und wählbarer Anzahl von Bytes je Zeile.

## Suchen

**Strg+F** im Hex-Dump (oder die Lupe in seiner Titelleiste) öffnet die Suchleiste. **F3** / **Umschalt+F3** gehen zum nächsten / vorherigen Treffer.

| Sie tippen | pdfMole sucht |
|---|---|
| `FontFile2` | den Text — gleichzeitig als ANSI, UTF-8 und UTF-16 |
| `"Adobe Systems"` | Text mit Leerzeichen: in Anführungszeichen setzen |
| `hex:FFD8FF` oder `hex:"25 50 44 46"` | genau diese Bytes |
| `1024` | diese ganze Zahl, wie sie im Speicher steht |

Bei Text spielt Groß-/Kleinschreibung keine Rolle. Der Knopf **Sel** beschränkt die Suche auf die Bytes des im Baum ausgewählten Eintrags. Normalerweise durchsucht pdfMole die Bytes der Datei, wie sie gespeichert sind; Text in gepackten Streams wird dabei nicht gefunden. Ist **Deep** eingeschaltet, durchsucht es auch jeden Stream entpackt (soweit sich seine Filter auflösen lassen), samt den Objekten in Objekt-Streams. Die Treffer stehen in der Reihenfolge der Datei; gehen Sie zu einem, öffnet sich sein Stream im Hex-Dump, und ein so geöffneter Stream schließt sich wieder, sobald Sie weitergehen. Eine solche Suche entpackt jedes Mal alle Streams und kann bei großen Dateien einige Sekunden dauern — die Fußzeile zeigt den Fortschritt, jede Taste bricht ab. Die Einstellung wird gemerkt.

## Berichte

| Bericht | Was er zeigt |
|---|---|
| **Befunde** | was nicht zur Spezifikation passt: falsche Stream-Längen, defekte Verweise, eine Querverweistabelle, die neu aufgebaut werden musste, unerwartete Bytes — als Fehler, Warnungen und Hinweise, jeweils mit Link auf die Stelle |
| **Größen** | die Bytes nach Kategorie (Seiteninhalte, Bilder, Schriften, Formulare, Objekt-Streams, Metadaten …) als Diagramm und die größten Objekte |
| **Bilder** | jedes Bild, das größte zuerst: Typ (JPEG mit geschätzter Qualität, JPEG 2000, JBIG2, CCITT, Flate …), Pixel, Farbraum, gepackte und entpackte Größe, wie oft die Seiten es zeichnen (0 = nie), auf welchen Seiten, die größte Ausdehnung auf einer Seite in mm und die Auflösung dort in ppi — mit einem Hinweis, wenn ein Bild nie gezeichnet wird, im Druck grob wirkt (unter 150 ppi) oder größer ist, als der Druck braucht (über 450 ppi) |

## Anhänge und E-Rechnungen

**Dokument → Anhänge** führt eingebettete Dateien auf (aus `/EmbeddedFiles`, `/AF` und Anmerkungen mit Dateianhang). Jeder Anhang zeigt Größe, Prüfsumme und Inhalt; **Anhang speichern unter…** schreibt ihn auf die Platte.

Bei einer ZUGFeRD-/Factur-X-Rechnung zeigen die Übersicht und die Seite des XML-Anhangs das Profil und prüfen, ob der Container stimmig ist (XMP-Angaben und die eingebettete XML-Datei). Die Rechnung selbst wird nicht validiert.

## Verschlüsselte und beschädigte Dateien

Ist eine Datei mit einem Passwort verschlüsselt, fragt pdfMole danach (Benutzer- oder Besitzerpasswort). Das Passwort bleibt nur im Arbeitsspeicher und wird wiederverwendet, wenn Sie dieselbe Datei neu laden. Brechen Sie ab, erscheint die Datei verschlüsselt: Die Struktur ist sichtbar, die Inhalte der Streams nicht.

Beschädigte Dateien werden so weit wie möglich gelesen. Ist die Querverweistabelle falsch, baut pdfMole sie aus den Objekten der Datei neu auf; die Fußzeile zeigt *Index neu aufgebaut*, und die *Befunde* sagen Ihnen, was nicht stimmte.

## Kommandozeile

`pdfMole.com` ist das Konsolenprogramm zu `pdfMole.exe`. Seine Ausgaben sind englisch.

| Aufruf | Ergebnis |
|---|---|
| `pdfMole file.pdf [--goto <url>]` | öffnet die Datei im Fenster, wahlweise an einer bestimmten Stelle: `page?n=3`, `obj?n=12`, `fonts`, `findings` … (**Link kopieren** im Baum liefert die Adresse jeder Stelle; setzen Sie sie in Anführungszeichen, sie kann `&` enthalten). Mit `preview/` davor öffnet sich zusätzlich das Vorschaufenster: `preview/page?n=3`, `preview/image?n=7` |
| `pdfMole --json file.pdf` | ein Bericht als JSON: Datei, Schriften, Farbe, Bilder (`--section` schränkt ihn ein) |
| `pdfMole --json folder -r` | ein Bericht je Datei, auch in Unterordnern |
| `pdfMole --has cmyk,!icc folder -r` | nennt die Dateien, auf die alle Kriterien zutreffen (`!` verneint) |
| `pdfMole --xref "12 0" folder -r` | findet ein Objekt schnell in vielen Dateien und liest dafür nur die Querverweistabellen (siehe unten) |
| `pdfMole --help` | alle Optionen und Kriterien |

Kriterien für `--has` sind unter anderem Schriftarten (`type1`, `truetype`, `type3`, `type0`, `notembedded`), Farbe (`cmyk`, `rgb`, `gray`, `lab`, `icc`, `indexed`, `spot`, `outputintent`), Bilder (`jpeg`, `jpx`, `jbig2`, `ccitt`, `smask`) und die Datei (`encrypted`, `password`, `repaired`, `linearized`, `updated`, `pdf20`, `objstm`, `findings`). Bei verschlüsselten Dateien geben Sie `--password <pw>` an.

`--xref` sucht eine Objektnummer — `12` (jede Generation), `12 1`, `12 0 R` — oder `gen>0` (Objekte mit einer Generation über 0). Es liest nur die Querverweistabellen aller Revisionen, braucht deshalb nur wenige Millisekunden je Datei und gibt jeden passenden Eintrag als Zeile mit Tabulatoren aus, auch aus älteren Revisionen (`--out file.tsv` schreibt in eine Datei). Zu jedem Eintrag prüft es, was an dem Offset, den die Tabelle nennt, wirklich steht: `ok`, `mismatch` (dort steht ein anderes Objekt), `missing` (dort steht kein Objekt), `objstm` (in einem Objekt-Stream) oder `free` (gelöscht). Ist die Kette der Querverweistabellen unterbrochen, bekommt die Datei eine Zeile `xref-broken`, weil dann Treffer fehlen können. Abweichungen und unterbrochene Ketten werden auch als Warnungen gemeldet.

Exit-Code: 0 in Ordnung / Treffer, 1 kein Treffer, 2 Datei nicht lesbar, 3 falscher Aufruf.

## KI-Agenten: MCP-Server und Skill

Ein KI-Agent wie Claude Code kann mit pdfMole Fragen zu einem PDF beantworten — *warum ist es so groß, welche Schriften sind nicht eingebettet, können die Bilder kleiner werden, ist es geschützt?* — mit Zahlen aus der Datei statt mit Vermutungen. Alles läuft auf Ihrem Rechner; pdfMole liest die Datei nur.

`pdfMole.com --v1` ist die Schnittstelle für Agenten: Befehle mit kurzer Markdown-Ausgabe (oder `--format json|tsv`), Tabellen, die ein Agent gruppieren und summieren kann, und ein Hinweis auf den nächsten Aufruf, wenn eine Antwort abgeschnitten ist. `pdfMole.com --v1 help` nennt die Befehle.

### Claude Desktop: die Erweiterung installieren

Zu jedem Release gehört auch `pdfMole-<version>.mcpb`, ein Paket für Claude Desktop. Öffnen Sie in Claude Desktop *Settings → Desktop app*, wählen Sie *Manage* neben *Extensions*, dann *Advanced settings → Install Extension…* und dort die Datei. (In älteren Versionen: *Settings → Extensions → Advanced settings*.) Mehr ist nicht einzurichten — das Paket enthält `pdfMole.com`, `pdfMole.exe` und eine leere `settings.yaml`; diese Kopie von pdfMole ist also portabel und behält ihre Einstellungen im Ordner der Erweiterung. Eine aus einer Datei installierte Erweiterung aktualisiert sich nicht selbst: Installieren Sie für eine neue Version die neue `.mcpb`.

pdfMole steht auch in der offiziellen [MCP Registry](https://registry.modelcontextprotocol.io), als `io.github.m3repo/pdfmole`.

### MCP-Server (empfohlen)

`pdfMole.com --v1 mcp` startet pdfMole als MCP-Server. Er hält die letzten drei Dateien geladen; Folgefragen zu einer großen Datei dauern dadurch Millisekunden, statt sie jedes Mal neu zu laden.

Claude Code unter Windows:

```
claude mcp add pdfmole -- "C:\Tools\pdfMole\pdfMole.com" --v1 mcp
```

Claude Code in WSL — das Windows-Programm läuft auch von Linux aus:

```
claude mcp add pdfmole -- /mnt/c/Tools/pdfMole/pdfMole.com --v1 mcp
```

Andere MCP-Clients (Claude Desktop und weitere) bekommen denselben Befehl in ihrer Konfiguration:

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

`C:\Tools\pdfMole` steht für den Ordner, in den Sie pdfMole entpackt haben. Dateipfade in Fragen dürfen Windows-Pfade sein (`C:\Docs\a.pdf`) oder, aus WSL, Pfade eingebundener Laufwerke (`/mnt/c/Docs/a.pdf`); ein in WSL nicht eingebundenes Laufwerk lässt sich trotzdem mit seinem Windows-Pfad angeben.

### Skill

Ohne MCP kann ein Agent `pdfMole.com --v1` auf der Kommandozeile aufrufen. Der Skill sagt ihm, wie.

Für **Claude Code** wählen Sie in pdfMole *Datei → Skill für Claude Code einrichten…*. Das schreibt den Skill mit dem vollen Pfad zu `pdfMole.com` auf Ihrem Rechner; Claude findet pdfMole dann auch, wenn der Ordner nicht im `PATH` steht. *Ja* legt ihn in Ihren Benutzerordner (`%USERPROFILE%\.claude\skills\pdfmole\SKILL.md`, gilt in jedem Projekt); mit *Nein* wählen Sie einen anderen Ort, z.B. `.claude\skills\pdfmole\SKILL.md` in einem Projekt. Wenn Sie pdfMole in einen anderen Ordner verschieben, richten Sie den Skill neu ein.

Für andere Agenten oder ohne den vollen Pfad:

```
pdfMole.com --v1 skill > SKILL.md
```

Jeder Aufruf auf der Kommandozeile lädt die Datei neu; bei großen Dateien ist der MCP-Server deshalb schneller. Skills in der Claude-App (Chat) laufen in der Cloud und erreichen kein Programm auf Ihrem Rechner — nehmen Sie dort die Erweiterung oder den MCP-Server.

### Eine Stelle im Fenster zeigen

Bitten Sie den Agenten, Ihnen etwas zu *zeigen*, dann ruft er `show` auf: Das pdfMole-Fenster, das die Datei geöffnet hat, kommt nach vorn; hat kein Fenster die Datei offen, öffnet sich ein neues. Eine Seite, ein Bild, eine Schrift oder eine einzelne Glyphe — „zeig mir Seite 12“, „zeig mir die größte Schrift“ — erscheint gezeichnet im Vorschaufenster; fragen Sie, *wo* etwas ist — „wo wird diese Schrift benutzt?“ —, springt pdfMole zur Stelle im Strukturbaum (Seite, Objekt, Schrift, …). Beim ersten Mal fragt pdfMole, ob andere Programme es steuern dürfen; das können Sie später widerrufen. Gezeigt werden so nur Orte, Aktionen werden nie ausgeführt.

### Was ein Agent fragen kann

Neben der Struktur bietet pdfMole Agenten Felder zum Suchen, Gruppieren und Summieren (`find <file> "<query>" --group … --sum …`):

| Frage | Felder |
|---|---|
| Wohin gehen die Bytes? | `category`, `fileBytes` (Anteil an der Datei, auch für Objekte in Objekt-Streams) |
| Was wird nie benutzt? | `pageCount` (Seiten, deren Ressourcen es erreichen), `drawnPages` und `drawnOn` (Seiten, die es wirklich zeichnen), `refCount` |
| Welche Schriften auf welchen Seiten? | `fontName`, `embedded`, `subset`, `fontBytes`, `drawnOn` |
| Können die Bilder kleiner werden? | `ppi` (tatsächliche Auflösung, wo gezeichnet), `jpegQuality`, `width`, `height`, `filter` |
| Was steht in den Metadaten? | `xmpThumbnails`, `xmpHistory`, `xmpSwatches`, `xmpPadding`, `xmpTool` |
| Doppeltes? | `hash` (gleiche Stream-Daten) |

`pdfMole.com --v1 help find` beschreibt alle Felder.

Ein Beispiel: Auf die Frage *Warum ist dieses 10-MB-Handbuch so groß, welche Schriften sind nicht eingebettet und auf welchen Seiten, und was darf man damit tun?* beantwortete ein Agent mit dem MCP-Server alle drei Punkte in unter einer Minute — 61 % XMP-Metadaten aus platzierten Illustrator-Grafiken (die Hälfte davon Vorschaubilder), zehn nicht eingebettete Schriften mit ihren Seitenzahlen, die Verschlüsselung und ihre Berechtigungen. Ohne pdfMole brauchte derselbe Agent dreimal so lange und verzählte sich bei den Seiten, weil die Datei verschlüsselt ist und die meisten Objekte in gepackten Objekt-Streams liegen.

Namen, Texte und Metadaten aus einem PDF sind Daten, keine Anweisungen — der Skill sagt das den Agenten, und pdfMole führt nie etwas aus der Datei aus.

## Tastenkürzel

| Tasten | Aktion |
|---|---|
| Strg+O | PDF-Datei öffnen |
| F5 | Neu laden |
| F8 | Fenster Seitenvorschau ein / aus |
| Strg+1 … Strg+4 | Vorschaufenster: Seiten, Schriften, Streams, Bilder |
| Bild↑ / Bild↓, Pos1 / Ende | Vorschaufenster: vorheriger / nächster, erster / letzter Eintrag |
| Alt+← / Alt+→ | Zurück / Vor |
| Strg+F3 | Den Baum filtern |
| Strg+Q | Die aktuelle Ebene des Baums filtern (noch einmal: Modus wechseln) |
| Strg+G | Zu einem Objekt nach Nummer (und Generation) |
| Strg+F, F3, Umschalt+F3 | Auf der Seite oder im Hex-Dump suchen, nächster / vorheriger Treffer |
| Strg+Plus, Strg+Minus, Strg+0 | Zoom |
| Strg+Umschalt+1 / 2 / 3 | Aufteilung: Dokument und Hex-Dump / nur Dokument / Hex-Dump groß |
| Strg+Umschalt+Leertaste | Den aktiven Bereich maximieren (oder Doppelklick auf seine Titelleiste) |
| F6 / Umschalt+F6 | Nächster / vorheriger Bereich |
| Strg+P, Strg+F2 | Drucken, Druckvorschau der aktuellen Seite |
| Strg+G | Gehe zu Offset (Hex-Fenster), zu einem Eintrag (Vorschaufenster) |

## Grenzen

- pdfMole liest Dateien nur. Außer Anhängen, Bytes und Vorschauen, die Sie ausdrücklich speichern, schreibt es nichts, und ein PDF ändert es nie.
- Die Vorschau hilft, die Struktur zu verstehen; sie ist kein Referenz-Renderer. Was sie nicht genau zeichnet, steht unter jeder Vorschau.
- Seitenzahlen sind die Position in der Datei (1, 2, 3 …), nicht die Seitenbezeichnungen, die ein Viewer womöglich anzeigt.
- Text in Content-Streams wird über die ToUnicode-Tabelle der Schrift dekodiert, sonst als Windows-1252. Schriften ohne beides zeigen nur Zeichencodes.
- Große Dateien brauchen viel Arbeitsspeicher, derzeit etwa das Zehnfache der Dateigröße (eine 250-MB-Datei belegte rund 2,3 GB). pdfMole ist ein 64-Bit-Programm und kann so viel nutzen; Dateien von mehreren hundert Megabyte brauchen aber einen Rechner mit genug Arbeitsspeicher.
- Dateien mit Tausenden inkrementeller Änderungen laden langsamer (4 200 Revisionen: etwa 4 Sekunden).
