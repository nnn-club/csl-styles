# csl-styles

Custom CSL citation styles for Mendeley / Zotero / Word.

## Styles

| Journal | File | Install URL (raw) |
|---|---|---|
| Plasma Sources Science and Technology (PSST, IOP) | `plasma-sources-science-and-technology.csl` | https://raw.githubusercontent.com/nnn-club/csl-styles/main/plasma-sources-science-and-technology.csl |
| Plasma Science and Technology (PST, IOP/ASIPP) | `plasma-science-and-technology.csl` | https://raw.githubusercontent.com/nnn-club/csl-styles/main/plasma-science-and-technology.csl |

CDN mirror (same file, cache-friendly):

```
https://cdn.jsdelivr.net/gh/nnn-club/csl-styles@main/plasma-sources-science-and-technology.csl
```

## PSST style — what it produces

In-text: `[1]`, `[48, 52]`, `[6–8]` (en dash, no space).

Bibliography (no article title, no issue, no DOI):

```
[1] Wu B, Kumar A and Pamarthy S 2010 J. Appl. Phys. 108 5
[4] Cunge G, Kogelschatz M, Joubert O and Sadeghi N 2005 Plasma Sources Sci. Technol. 14 S42
[5] Kemaneci E H 2014 Modelling of plasmas with complex chemistry: application to microwave deposition reactors PhD Thesis Eindhoven University of Technology
[6] Lieberman M A and Lichtenberg A J 2005 Principles of Plasma Discharges and Materials Processing 2nd edn (Wiley-Interscience)
```

Rules encoded:

- Authors: `Surname I I` (initials without periods, separated by spaces), `A, B and C`, no comma before `and`.
- `et al` only when there are **more than 10** authors (11+); `et al` with no period.
- Journal name italic, **volume bold**, then start page / article number; no article title, no issue number.
- Page ranges abbreviated IOP-style: `424–41`, `2498–507`.
- Thesis: `Author Year Title PhD Thesis Institution, City` — title roman, degree type italic.
- Book: `Author Year Title italic 2nd edn (Publisher)` — no place of publication.
- Patent: `Author Year Title US Patent 11,776,789`.

## Mendeley field mapping

| CSL output | Mendeley field |
|---|---|
| Journal abbreviation | Journal or Book abbreviation / Journal Abbreviation (`container-title-short`); falls back to full journal name if empty |
| Volume in bold | Volume |
| Pages / article number | Pages |
| `PhD Thesis` | Type (genre) — if empty, defaults to `PhD Thesis` |
| Institution | Institution (`publisher`) |
| City | City (`publisher-place`) |

Fill **Journal Abbreviation** for every journal entry; otherwise the full journal title is printed.

## Install in Mendeley

Mendeley Reference Manager → **Cite** → *Styles* → **Add a custom style** → paste the raw URL above.

Mendeley Cite (Word add-in) picks the style up under the same name.

Zotero: Preferences → Cite → Styles → `+` → paste the URL.
