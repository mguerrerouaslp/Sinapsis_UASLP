# OpenType Nomenclature & Font Metadata — Sinapsis

> [**← Return to README**](../README.md) · [**00 Context**](00_context.md) · [**01 Workflow**](01_workflow.md) · [**02 Nomenclature**](02_nomenclature.md) · [**03 Releases**](03_releases.md)

---

## 1. Scope & Two-Weight Family Architecture

Sinapsis is designed and released as a two-weight typeface family: **Regular** (`Sinapsis-FH Regular`) and **Bold** (`Sinapsis-FH Bold`). Both styles preserve the authentic handwriting and drafting pen ductus of architect Juan Fernando Cárdenas Guillén while supporting clear typographic hierarchy.

| Name Table Field | Regular | Bold |
| :--- | :--- | :--- |
| **Family Name (ID 1)** | `Sinapsis-FH` | `Sinapsis-FH Bold` |
| **Subfamily Name (ID 2)** | `Regular` | `Regular` |
| **Unique Font Identifier (ID 3)** | `1.005;BLTY;SinapsisFH-Regular` | `1.005;BLTY;SinapsisFH-Bold` |
| **Full Font Name (ID 4)** | `Sinapsis-FH Regular` | `Sinapsis-FH Bold` |
| **Version String (ID 5)** | `Version 1.005` | `Version 1.005` |
| **PostScript Name (ID 6)** | `SinapsisFH-Regular` | `SinapsisFH-Bold` |
| **Typographic Family Name (ID 16)** | `Sinapsis-FH` | `Sinapsis-FH` |
| **Typographic Subfamily Name (ID 17)** | `Regular` | `Bold` |

---

## 2. Weight Encoding & OS/2 Table Values

`OS/2` and vertical metric values for the `v1.0.5` builds:

| Parameter | Setting | Description |
| :--- | :--- | :--- |
| `usWeightClass` | `400` (Regular) / `700` (Bold) | Normal / Bold weight encoding |
| `usWidthClass` | `5` | Medium (100% normal width) |
| `sFamilyClass` | `0` | No classification |
| `fsSelection` | `0x00C0` (`REGULAR`, `USE_TYPO_METRICS`) | Typo metrics enabled for cross-platform line-height parity |
| `typoAscender` / `typoDescender` / `typoLineGap` | `935` / `-355` / `0` | Google Fonts / Type Network vertical metrics |
| `winAscent` / `winDescent` | `1060` / `358` | Windows clipping boundaries |

---

## 3. Style Grouping Specification

* Applications that support OpenType typographic family grouping (`nameID 16` / `nameID 17`, such as Adobe Illustrator, InDesign, Photoshop, Figma, and browsers) group both weights under **`Sinapsis-FH`** (`Regular` and `Bold`).
* Legacy applications relying solely on `nameID 1` / `nameID 2` list `Sinapsis-FH` and `Sinapsis-FH Bold` as separate menu entries.

---

## 4. PostScript Name Conventions (ID 6) & Binary Filenames

PostScript names do not exceed 29 characters, contain no spaces or special characters, and strictly match the compiled binary filenames:

| Format | Target Directory | Filenames | PostScript Names (ID 6) |
| :--- | :--- | :--- | :--- |
| **Desktop OpenType-CFF** | `builds/otf/proof/` | `SinapsisFH-Regular.otf`, `SinapsisFH-Bold.otf` | `SinapsisFH-Regular`, `SinapsisFH-Bold` |
| **Desktop TrueType** | `builds/ttf/` | `SinapsisFH-Regular.ttf`, `SinapsisFH-Bold.ttf` | `SinapsisFH-Regular`, `SinapsisFH-Bold` |
| **Webfont WOFF** | `builds/woff/proof/` | `SinapsisFH-Regular.woff`, `SinapsisFH-Bold.woff` | `SinapsisFH-Regular`, `SinapsisFH-Bold` |
| **Webfont WOFF2** | `builds/woff2/` | `SinapsisFH-Regular.woff2`, `SinapsisFH-Bold.woff2` | `SinapsisFH-Regular`, `SinapsisFH-Bold` |
| **Release Archive** | `builds/release/` | `Sinapsis-FH_v1.0.5.zip` | — |
