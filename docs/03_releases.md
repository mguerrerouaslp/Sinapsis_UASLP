# Release History & Development Milestones — Sinapsis

> [**← Return to README**](../README.md) · [**00 Context**](00_context.md) · [**01 Workflow**](01_workflow.md) · [**02 Nomenclature**](02_nomenclature.md) · [**03 Releases**](03_releases.md)

---

## Architectural Scope: Two-Weight Family (Regular & Bold)

Sinapsis is developed as a **two-weight typeface family: Regular and Bold**. The project prioritizes fidelity to the original notebook manuscripts of Arq. Juan Fernando Cárdenas Guillén, capturing the authentic stroke pressure, ductus, and rhythm of his architectural handwriting while providing a Bold weight for display titles and visual hierarchy.

---

## Release History

### [v1.0.5] - 2026-12-17 (Contextual Handwritten Underline Release)
**Status:** Completed Production Release  
**Focus:** Organic contextual handwritten underline (`lowlinecomb` / `U+0332`) across Regular and Bold masters.

#### Key Engineering Deliverables:
- **Contextual Handwritten Underline (`lowlinecomb` / `U+0332`):** Added organic combining low-line glyphs (`lowlinecomb`, `lowlinecomb.narrow`, `lowlinecomb.space`, `lowlinecomb.wide`, `lowlinecomb.xwide`) across both **Regular** and **Bold** masters (`Bold` scaled +20% vertically for optical weight parity).
- **Width-Adaptive OpenType Lookup (`underline_ancho` in `calt`):** Implemented width-based glyph classes (`@ul_angostas`, `@ul_anchas`, `@ul_xanchas`) and `space` handling so underlines flow continuously beneath words and spaces without gaps.
- **Multi-Format Builds & Distribution Archive (`Version 1.005`):** Recompiled `SinapsisFH-Regular` and `SinapsisFH-Bold` (`OTF`, `TTF`, `WOFF`, `WOFF2`) and packaged `builds/release/Sinapsis-FH_v1.0.5.zip`.

---

### [v1.0.4] - 2026-12-03 (Bold Weight & Kerning Release)
**Status:** Completed Production Release  
**Focus:** New **Bold** style (`Sinapsis-FH Bold`), kerning refinements across the family, and full documentation update.

#### Key Engineering Deliverables:
- **Bold Style (`SinapsisFH-Bold`):** Compiled across Desktop (`OTF`, `TTF`) and Web (`WOFF`, `WOFF2`) formats alongside `SinapsisFH-Regular`.
- **Kerning Refinements:** Updated horizontal kerning pairs in `Version 1.004` builds for improved spacing rhythm.
- **Vertical Metrics Update:** Adjusted `winDescent` to `358` across both weights (`winAscent`: `1060`, `typoAscender`: `935`, `typoDescender`: `-355`).
- **Documentation & Showcase Update:** Updated `README.md`, `docs/`, `EULA.md`, `EULA.txt`, `CONTRIBUTORS.md`, and `index.html` for the two-weight family.

---

### [v1.0.3] - 2026-11-28 (Specimen & Documentation Release)
**Status:** Completed Production Release  
**Focus:** Editorial PDF specimen, naming/documentation adjustments, archival scans, web showcase, and sanitized release packaging.

#### Key Engineering Deliverables:
- **Editorial PDF Specimen:** Added `specimen/Sinapsis_specimen.pdf` showcasing `Sinapsis-FH Regular` in architectural layouts, extended character sets, and Spanish/Catalan texts.
- **Naming & Documentation Adjustments:** Renamed typeface family from `Fh-Sinapsis` to `Sinapsis-FH` (`SinapsisFH-Regular`), aligned repository naming (`Sinapsis_UASLP`), relative asset links, 126-language support documentation, and `.gitignore`.
- **Archival Scans & Web Showcase:** Added 23 manuscript scans in `assets/scans/` and interactive landing page `index.html`.
- **Release Package (`Sinapsis-FH_v1.0.3.zip`):** Aligned `builds/package_release.sh` to bundle only compiled font binaries (`otf`, `ttf`, `woff`, `woff2`), licenses, and distribution `README.md` with resolved GitHub links.

---

### [v1.0.2] - 2026-11-21 (Production Release)
**Status:** Completed Production Release  
**Focus:** OpenType Contextual Alternates (`calt`), Small Caps suite, Kerning refinement, and Production Builds.

#### Key Engineering Deliverables:
- **Contextual Alternates Engine (`calt`):** Scripted lookup tables to dynamically alternate letters (`a`, `n`, `o`, `s`, `y`, `&`), preventing consecutive identical glyphs and emulating genuine handwritten cadence.
- **Stylistic Sets (`ss01`, `ss02`):** Implemented single-story forms (`ss01`) and contextual terminal flourishes for uppercase and lowercase letterforms (`ss02`).
- **Complete Small Capitals Suite (`smcp`, `c2sc`):** Comprehensive `.sc` glyph set covering basic and accented Latin.
- **Extended Language & Diacritics Support:** Full coverage for over 100 Latin-based languages, including Catalan localized punt volat (`periodcentered.loclCAT`) and Turkish dotless/dotted i (`i.loclTRK`).
- **Typographic Numerals & Math:** Fractions (`frac`), numerators (`numr`), denominators (`dnom`), superscripts (`sups`), subscripts/inferiors (`subs`, `sinf`), ordinals (`ordn`), and extended mathematical signs.
- **Comprehensive Kerning:** Optical spacing and group kerning audit across lowercase, uppercase, small caps, numerals, and punctuation.
- **Multi-Format Distribution Binaries:** Compiled Desktop (`OTF`, `TTF`) and Web (`WOFF`, `WOFF2`) binaries in `builds/`.
- **Packaging Automation:** Sanitized `.zip` distribution archive generation via `builds/package_release.sh`.

---

### [v1.0.0] - 2026-11-21 (Production Compilation & Normalization Milestone)
**Status:** Production Milestone  
**Focus:** Vertical metrics standardization, node contour optimization, and QA testing.

#### Key Engineering Deliverables:
- **Vertical Metrics Normalization:** Executed `scripts/AjustarMetricasVerticales.py` aligning typo, hhea, and win metrics to Google Fonts / Type Network standards (`typoAscender` = 935, `typoDescender` = -355, `winAscent` = 1060, `winDescent` = 355).
- **Node Contour Smoothing:** Applied `scripts/Smooth2Sharp.py` for Bézier handle alignment and redundant curve point elimination.
- **Fontbakery QA Audit:** Generated comprehensive compliance report (`tests/FhSinapsis-Regular-fontbakery-typenetwork.html`) and vertical metrics report (`tests/Sinapsis-reporte-metricas-verticales.pdf`).

---

### [v0.1.0] - 2026-11-04 (Initial Architecture)
**Status:** Repository Initialization & Architectural Setup  
**Focus:** Establishing technical repository scaffolding, documentation, licensing, and workflow standards.

#### Key Engineering Deliverables:
- Initialized modular Git repository adhering to font engineering industry standards.
- Prepared initial Glyphs master (`Sinapsis.glyphs`) and visual typographic specimens (`assets/`).
- Authored technical documentation (`docs/00_context.md`, `docs/01_workflow.md`, `docs/02_nomenclature.md`, `docs/03_releases.md`).
- Established legal framework: SIL Open Font License 1.1 (`LICENSE.txt`), EULA (`EULA.md`, `EULA.txt`), and attribution (`CONTRIBUTORS.md`).
- Implemented build tooling: sanitized release packaging automation script (`builds/package_release.sh`).
