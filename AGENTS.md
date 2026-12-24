# AGENTS.md

Preprint source for *"The Diodic Search Architecture: Regex Search without Per-File Metadata Cost"*.
Single-source LaTeX manuscript (`diodic-search.tex`), rendered PDF (`diodic-search.pdf`, tracked as a
distribution artifact), reproducible-artifact index (`artifacts/INDEX.md`), and machine-checked Lean 4
proofs (`lean/`, `AsciiWindow`).
Published as a 2026 Zenodo preprint, DOI [10.5281/zenodo.23453407](https://doi.org/10.5281/zenodo.23453407).
Canonical public mirror: <https://github.com/danalec/rgx-paper>.

## Setup

- TeX Live (full) or MiKTeX (full). The preamble uses `newpxtext`, `newpxmath`, `booktabs`,
  `cleveref`, `hyperref`, `tikz`, `listings`, `titlesec`, `microtype` — a stock install has all of them.
- Lean 4 toolchain pinned at `lean/lean-toolchain` (core library only, no Mathlib dependency).

## Build & Verify

- **PDF:** `pdflatex -interaction=nonstopmode diodic-search.tex` — **three times**.
  Pass 1 writes cross-references, pass 2 reads them, pass 3 settles page breaks.
  Float placement and reference format are unstable without the third pass.
- **Tracked PDF:** `diodic-search.pdf` at the repo root IS tracked so readers can view or download
  the paper without a local TeX installation; rebuild and commit it whenever `diodic-search.tex` changes.
- **Clean output directory:** if building with `pdflatex -output-directory=out`, **delete any stale
  `diodic-search.aux` / `.log` / `.out` from the source directory first** — `pdflatex` still reads
  the source-dir `.aux` first and a leftover file keeps cross-references stale.
- **Log check:** `grep -E 'Warning|undefined|Reference .* undefined' diodic-search.log` — must return
  zero undefined references or citations. `cleveref` is loaded after `hyperref` on purpose.
- **Lean 4:** from `lean/`, run `lake build` and confirm zero `sorry` / `admit` / custom `axiom`
  (only standard core axioms `propext` and `Quot.sound`).

## Project layout

- `diodic-search.tex` — the manuscript source (canonical, complete)
- `diodic-search.pdf` — rendered 51-page preprint PDF (tracked)
- `lean/` — Lean 4 formalization (`AsciiWindow`: `Decode.lean`, `Match.lean`, `Window.lean`)
- `artifacts/INDEX.md` — reproducible-artifact index mapping claims to scripts and corpus digests
- `README.md` — author, abstract, build instructions, citation, license note
- `LICENSE` — CC BY 4.0 for the manuscript
- `.gitignore` — excludes LaTeX intermediate artifacts, `lean/.lake/`, and exported raw `/artifacts/*` except `INDEX.md`
- `.gitattributes` — pins LF line endings; marks `*.pdf` binary so `core.autocrlf` never corrupts PDF streams

## Manuscript style

- Single-column 11pt article, classic preprint look (NeurIPS / arXiv): one column, 1in margins,
  Times-like Newpx text and math, centred title block, unboxed abstract, bold size-contrast
  section headings. Keep that look; do not introduce a two-column or institutional-masthead template.
- One colour (`rgxblue` = `#1F4E79`) is used for figures and code rules so they read as a set.
- Listings use the `rust` style defined in the preamble (`lstdefinelanguage{Rust}{...}`, pure ASCII).
  Do not pull in `minted` or `listingsutf8`.
- Every theorem environment (`theorem`, `lemma`, `proposition`, `definition`, `corollary`, `remark`)
  is declared in the preamble with `amsthm`'s plain style and separate counters so `\Cref` names each accurately.
- Code listings inside the paper are illustrative excerpts of `rgx` (separate repo, dual-licensed
  `AGPL-3.0-only` + commercial license); their license follows `rgx`, not the paper.

## Branch & remote hygiene

- Development history lives on Forgejo (`http://192.168.0.10:3000/danalec/rgx-paper.git`, `main`);
  GitHub (`https://github.com/danalec/rgx-paper.git`, `main`) carries a 1-commit flat mirror.
- Never commit intermediate `diodic-search.aux` / `.log` / `.out` or `lean/.lake/` artifacts.

## Security & licensing

- No secrets, no API keys, no build-time credentials.
- `LICENSE` is CC BY 4.0 for the paper text; do not change the paper license without updating `README.md`
  and Zenodo metadata. Code listings are excerpts of `rgx` (`AGPL-3.0-only` + commercial license).
