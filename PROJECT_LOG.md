# CTonetti.github.io — Development Log

Newest entries go on top.

---
## Session log — 2026-12-16 — RSI video link and neutral CSS comments

- `research.html`: added a `[ Video ]` link to the RSI entry, after `[ Slides ]` in the same `paper-links` block, pointing to Chad's 10-minute explainer at https://www.youtube.com/watch?v=3Lq-6pyga6U. This is the first video link on the site.
- Searched all tracked text files (HTML, CSS, README, CNAME, this log) and the commit history for mentions of Claude, Anthropic, or AI authorship; none found. The only matches are research content (titles, abstracts).
- `style.css`: rewrote eight comments that read like edit notes addressed to the author ("you prefer", "Keep your … fix", "Changed from 0 to 20px", "now lives OUTSIDE the media queries", etc.) as neutral descriptions of the code; deleted one redundant inline comment. No CSS rules changed.
- Noted that this log is publicly served by GitHub Pages at christophertonetti.com/PROJECT_LOG.md; left in place.

**Where to start next:** Decide whether `PROJECT_LOG.md` should stay in the public repository, and whether `RSI.webp` belongs on the site.

---
## Session log — 2026-12-15 — Recursive Self-Improvement paper on research and home pages

- `research.html`: completed the author's partial RSI entry (it had a copy of the Weak-Link Asymmetry entry under the new title). The title now links to the local `files/papers/JonesHermleJonesKorinekTonettiMcCrory_RecursiveSelfImprovement.pdf`, which is byte-identical to the Anthropic Institute Working Paper 2026-04 PDF; the date is December 2026; the six authors follow the bibtex order (Charles I. Jones, Johannes Hermle, Benjamin F. Jones, Anton Korinek, Christopher Tonetti, Peter McCrory), with author-supplied homepage links for B. Jones, Korinek, and McCrory and no link for Hermle; the abstract is verbatim from the paper (checked against the PDF text). Added a Slides link to `..._RecursiveSelfImprovement_Slides.pdf` in the standard `paper-links` block.
- Decided to drop the "The Anthropic Institute Working Paper 2026-04" line after trying it; if a series line is used for a future paper, set it in roman like an NBER number, not italic like a journal.
- `index.html`: added a "Dec 2026" Research Updates item for the paper directly below the Weak-Link Asymmetry item (author's placement), with short names "w/ Chad Jones & Johannes Hermle & Ben Jones & Anton Korinek & Peter McCrory". This places a Dec 2026 item below two Nov 2026 items.
- Left uncommitted: `files/pictures/RSI.webp` and three old headshot files that predate this session.

**Where to start next:** Add a homepage link for Johannes Hermle if one is wanted, and decide whether `RSI.webp` belongs on the site.

---
## Session log — 2026-11-14 (cont. 1) — Full month names for dormant working papers

- `research.html`: spelled out the abbreviated dates in the Dormant Working Papers section ("Dec 2014" → "December 2014", "Sep 2014" → "September 2014", "Dec 2019" → "December 2019"), so every `paper-date` on the page now uses the full month name.
- Decided to leave the dormant papers' PDFs untouched and not to check them for the abstract typos fixed on the website in the previous entry.
- Located the flagged hyphenation items by section: "slowly-improving" (Past Automation) and "1 percent"/"one percent" (Weak-Link Asymmetry) are in Research in Progress; "likelihood based", "real world", "time varying" (Nakata–Tonetti, JAE 2015) and "fast growing", "catchup" (Benhabib–Perla–Tonetti, JEG 2014) are in published papers; "high dimensional" is in the dormant Smith–Tonetti paper. All left unchanged for now.

**Where to start next:** Decide whether to apply any of the hyphenation fixes, starting with the two in-progress abstracts.

---
## Session log — 2026-11-14 — Typo and consistency pass on index.html and research.html

- Proofread `index.html` and `research.html` after the author's own fix of two missing spaces in the Automation abstract ("perform task-based", "rapidly improving").
- `research.html`: fixed "a estimation" → "an estimation" (Smith–Tonetti abstract) and "individuals holdings" → "individuals' holdings" (LTCI Puzzle abstract); normalized the AER: Insights and Econometrica citations to the `Vol. X (Y): pages` format; replaced straight quotes around "safe haven" and "collateral rents" with `<q>` tags (Collateral Values abstract).
- `index.html`: alt text "Green Street NYC" → "Greene Street NYC"; address "Stanford CA, 94305-7298" → "Stanford, CA 94305-7298"; Risky Insurance update date "Apr 2026" → "Sep 2026" to match research.html.
- Flagged but left unchanged: "slowly-improving" vs "rapidly improving" hyphenation; "likelihood based", "real world", "time varying", "fast growing", "high dimensional" (unhyphenated compound modifiers); "catchup" vs "catch-up"; "1 percent" vs "one percent" in the Weak-Link Asymmetry abstract; mixed month formats in dormant-paper dates; non-chronological ordering in both lists (author chose to keep the order); possible title mismatch "Land-use Regulations" vs "Land-use Restrictions" in the HOP comment entry.

**Where to start next:** Decide on the flagged hyphenation items and verify the HOP comment title against the JME page.
