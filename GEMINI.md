# UPSC Current Affairs Vault — Workspace Rules

This workspace (`/Users/z/work/notes/CA1`) is an **Obsidian vault** for **UPSC CSE (Prelims & Mains)** Current Affairs notes.

## 1. Input Sources
* **Where to look:** Voice recordings (e.g., `.aac`, `.m4a`, `.mp3`) and class notes PDFs in `~/Downloads` (or files explicitly provided by the user).
* **Exclusions:** **Always ignore** any CV/resume or unrelated personal files in `~/Downloads`.
* **Completeness:** Process the entire voice recording (split large audio files in scratch if needed so nothing at the end is truncated) and all relevant slides in the PDF.

## 2. File Routing (By UPSC GS Paper)
Place notes into the matching subject file instead of dumping everything into `CA.md`:
* `CA.md` — **Master Index & Lecture Log** (`[[wikilinks]]` to subject files + processed lectures).
* `01-Art-and-Culture.md` — **GS I:** Festivals, fairs, architecture, heritage, literature, GI-tagged traditions.
* `02-Polity-and-Governance.md` — **GS II:** Judiciary, constitutional offices, Fundamental Rights, statutory/regulatory bodies, Parliament & governance.
* `03-Social-Justice-and-Schemes.md` — **GS II:** Women & child, skill development, education, health welfare, digital portals & schemes.
* `04-International-Relations.md` — **GS II:** Bilateral ties, multilateral groupings, FTAs/connectivity, global geopolitics & conflicts.
* `05-Economy-and-Infrastructure.md` — **GS III:** Banking, corporate governance, infrastructure/aviation, telecom regulation, trade & agriculture.
* `06-Science-Health-and-Environment.md` — **GS II / III:** Public health & food safety (FSSAI), environmental treaties/pollution, S&T & emerging threats.
* `07-Internal-Security.md` — **GS III:** Intelligence & surveillance architecture, counter-terrorism, border & cyber security.
* `08-Mapping-Places-in-News.md` — **Prelims:** Consolidated Indian & world places in news (borders, rivers, ports, heritage sites).

## 3. Clubbing & Merging Protocol
* **Merge updates, don't duplicate:** If new material updates an already-covered topic, append a dated bullet (`* **Update (DD Mon YYYY):** ...`) inside that existing topic's `###` section.
* **Club similar topics:** Place related topics under the same thematic `##` heading (e.g., all state festivals under *Festivals, Fairs & Maritime Traditions*). Add a new `##` heading only if no existing bucket fits.
* **Cross-cutting topics:** File in the primary GS paper and add a one-line `[[File#Heading]]` cross-reference in secondary files (plus geographic pointers in `08-Mapping-Places-in-News.md`).
* **Never delete existing curated notes** unless the user explicitly asks.

## 4. Note Style (Obsidian Markdown)
* **Simple, one-glance English:** Use plain, everyday words you can understand instantly—avoid heavy/formal phrasing (e.g., write *"ban"* not *"proscribe"*, *"honours"* not *"commemorates"*).
* **Zero fact loss (compact, not incomplete):** Keep bullets short using `—`, `/`, or `|` instead of filler words, **without ever dropping historical or geographical details** (exact dynasties, regions, rivers, ghats, borders, legends, articles, dates, limits, and Prelims traps).
* **Tags & Links:** Use `*(<Lecture Date>)*`, `**Prelims Trap (Audio):**` for verbal insights from recordings, and Obsidian `[[wikilinks]]` for cross-references.
* **Log:** After adding notes from a lecture, update **Lecture & Study Log** in `CA.md` (lecture date and topic links only—no raw audio/PDF filenames).
