# FigTreeKit User Manual

[中文](user_manual_CN.md) | English | [Docs index](README.md) | [Project README](../README_EN.md)

**Version**: 1.1.4 | **License**: GPL-2.0-or-later | **Python**: 3.11 | **Platform**: macOS (Apple Silicon) and Ubuntu Linux

FigTreeKit is a Python library for programmatic styling of phylogenetic trees for FigTree visualization. It generates FigTree-compatible Nexus files with full annotation support (`[&!hilight]`, `[&!color]`, `[&!font]`), supports taxonomy-aware clade collapse, and integrates command-line image rendering.

## Table of Contents

- [1. Installation](#1-installation)
- [2. Input Formats](#2-input-formats)
- [3. Command-Line Interface — Complete Reference](#3-command-line-interface--complete-reference)
- [4. Python API — Complete Reference](#4-python-api--complete-reference)
- [5. Configuration File (JSON)](#5-configuration-file-json)
- [6. Rendering](#6-rendering)
- [7. Taxonomy Analysis Workflow](#7-taxonomy-analysis-workflow)
- [8. Batch Processing](#8-batch-processing)
- [9. Exit Codes](#9-exit-codes)
- [10. Troubleshooting](#10-troubleshooting)
- [11. FigTree Parameter Reference (--set keys)](#11-figtree-parameter-reference---set-keys)

---

## 1. Installation

### 1.1 From PyPI (recommended)

```bash
pip install figtreekit
```

### 1.2 From source

```bash
git clone https://github.com/ZengZichao/FigTreeKit.git
cd FigTreeKit
pip install -e .
```

### 1.3 Dependencies

| Package | Version | Required | Purpose |
|---------|---------|----------|---------|
| Python | >=3.11 (3.11 verified in CI) | Yes | Runtime |
| biopython | >=1.80, <2.0 | Yes | Tree parsing (Bio.Phylo); bracket-comment preservation requires ≥1.80 |
| psutil | any | No | DEBUG-level memory logging |
| tqdm | any | No | Progress bars (batch mode) |
| pillow | >=10.0 (`figtreekit[render]`) | No | Post-render background/foreground pass for raster output |
| Java 8+ | any | No | Image rendering via FigTree JAR |
| Apache Ant | any | No | Rebuilding the FigTree JAR from source (`--setup-figtree`) |

### 1.4 Verify installation

```bash
figtreekit --self-test
figtreekit --version
```

---

## 2. Input Formats

### 2.1 Tree Files

| Format | Extensions | Description |
|--------|-----------|-------------|
| Newick | `.nwk`, `.newick`, `.tree`, `.tre`, `.treefile`, `.nh`, `.nhy`, `.nhx` | Standard phylogenetic tree format |
| Nexus | `.nex`, `.nexus`, `.nx` | Extended format with metadata blocks |
| PhyloXML | `.xml`, `.phyloxml` | XML-based phylogenetic format (recognized by format detection/validation only; not usable for style injection, rejected by `--validate` with exit code 3) |

### 2.2 Sequence Files (validated formats; only FASTA/FASTQ are used for cross-validation)

| Format | Extensions | Description |
|--------|-----------|-------------|
| FASTA | `.fasta`, `.fa`, `.fas`, `.fna`, `.faa`, `.ffn`, `.frn` | Standard sequence format; only FASTA/FASTQ are supported for tree cross-validation |
| FASTQ | `.fastq`, `.fq` | Sequencing reads with quality scores |
| GenBank | `.gb`, `.gbk`, `.genbank` | GenBank annotation format |
| EMBL | `.embl` | EMBL sequence format |
| Stockholm | `.stockholm`, `.sto` | Multiple sequence alignment format |
| Phylip | `.phylip`, `.phy` | Phylip alignment format |
| Clustal | `.clustal`, `.aln` | Clustal alignment format |

> Sequence formats are used only for `--validate` input checks (and FASTA/FASTQ additionally for `--sequences` cross-validation); they are not used for tree styling.

### 2.3 Taxonomy Mapping Files

Two-column TSV/CSV format (auto-detected), with or without header:

```
name	taxonomy
GB_GCA_000252485.1	d__Bacteria;p__Cyanobacteriota;c__Cyanobacteriia;o__Cyanobacteriales;f__Prochloraceae;g__Prochloron;s__
```

---

## 3. Command-Line Interface — Complete Reference

### 3.1 Synopsis

```
figtreekit [input] [-o OUTPUT] [OPTIONS]
```

`input` can be a single tree file or a directory (batch mode).

### 3.2 General Options

| Option | Description |
|--------|-------------|
| `-h`, `--help` | Show help message and exit |
| `--version` | Show version, git commit hash, python and dependency versions |
| `--self-test` | Run built-in diagnostic checks (11 tests) |
| `-v`, `--verbose` | Increase verbosity: `-v` = INFO, `-vv` = DEBUG logging |
| `-q`, `--quiet` | Quiet mode (raise the log level to ERROR, suppressing WARNING as well as INFO; the default level is WARNING) |
| `-o`, `--output OUTPUT` | Output Nexus file path (or directory in batch mode) |
| `--validate` | Validate input file only (no output) |
| `--config FILE` | JSON configuration file (see Section 5) |
| `--log-file FILE` | Write log output to file (UTF-8). The file handler itself is set to DEBUG, but records are first filtered by the logger level chosen with `-v`/`-q`: the file sees every level only with `-vv`, and `-q` limits it to ERROR |
| `--force` | Overwrite existing output file |
| `--no-clobber` | Do not overwrite an existing output file (unless `--force` is also given, which wins): skip it, log at INFO, and still report success |
| `--strip-annotations` | Strip bracket comments (NHX/bootstrap/posterior) to reduce file size |
| `--low-memory` | Low-memory mode for large trees (>10k tips) |

### 3.3 Layout Options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| `--layout` | `rectilinear`, `polar`, `radial` | `rectilinear` | Tree layout type |
| `--expansion INT` | >= 0 | `50` | Layout expansion value |
| `--zoom FLOAT` | > 0 | `1.0` | Layout zoom factor |

### 3.4 Appearance Options

| Option | Description |
|--------|-------------|
| `--branch-width FLOAT` | Branch line width |
| `--branch-color-attribute ATTR` | Attribute used for branch coloring |
| `--background-color #RRGGBB` | Background color |
| `--foreground-color #RRGGBB` | Foreground (branch) color |
| `--selection-color #RRGGBB` | Selection highlight color |

### 3.5 Tree Rooting and Transform

| Option | Description |
|--------|-------------|
| `--rooted` | Display tree as rooted |
| `--unrooted` | Display tree as unrooted |
| `--rooting-type {user,midpoint}` | Rooting method (user selection / mid-point) |
| `--transform {cladogram,phylogram}` | Transform: cladogram (equal branches) or phylogram (proportional) |
| `--order {increasing,decreasing}` | Branch ordering by node density |
| `--order-branches` | Enable branch ordering (increasing node density) |

### 3.6 Tip Labels

| Option | Description |
|--------|-------------|
| `--tip-labels-show` | Show tip labels |
| `--tip-labels-hide` | Hide tip labels |
| `--font-name NAME` | Font family name (e.g. "Arial") |
| `--font-size PT` | Font size in points (> 0) |
| `--font-style 0-3` | 0=plain, 1=bold, 2=italic, 3=bold-italic |
| `--label-color #RRGGBB` | Tip label color (internally calls `set_tip_label_colors()`, which writes `!color` annotations; a literal `tipLabels.color` value may not be honored by headless rendering) |

### 3.7 Node Labels

| Option | Description |
|--------|-------------|
| `--node-labels-show` | Show node labels |
| `--node-labels-hide` | Hide node labels |
| `--node-display-attribute ATTR` | Attribute to display (e.g. "height", "support") |

### 3.8 Branch Labels

| Option | Description |
|--------|-------------|
| `--branch-labels-show` | Show branch labels |
| `--branch-labels-hide` | Hide branch labels |
| `--branch-display-attribute ATTR` | Attribute to display (e.g. "length", "posterior") |

### 3.9 Scale Bar and Scale Axis

| Option | Description |
|--------|-------------|
| `--scale-bar-show` | Show scale bar |
| `--scale-bar-hide` | Hide scale bar |
| `--scale-axis-show` | Show scale axis (time axis) |
| `--scale-axis-hide` | Hide scale axis |
| `--root-age FLOAT` | Root age for time scale (>= 0) |
| `--scale-factor FLOAT` | Scale factor multiplier (> 0) |

### 3.10 Polar Layout

| Option | Description |
|--------|-------------|
| `--angular-range DEG` | Angular range in degrees (0–360, default: 360) |
| `--root-angle DEG` | Root angle in degrees (0–360) |
| `--align-tip-labels` | Align tip labels radially (applies to the layout selected with `--layout`: rectilinear, radial, or polar) |

### 3.11 Radial Layout

| Option | Description |
|--------|-------------|
| `--radial-spread FLOAT` | Radial spread factor (>= 0) |

### 3.12 Rectilinear Layout

| Option | Description |
|--------|-------------|
| `--curvature INT` | Branch curvature value (>= 0) |
| `--root-length INT` | Root branch length in pixels (>= 0) |

### 3.13 Legend

| Option | Description |
|--------|-------------|
| `--legend-show` | Show legend |
| `--legend-position {top,bottom,left,right}` | Legend position (default: top) |

### 3.14 Clade Collapse

| Option | Description |
|--------|-------------|
| `--clade NAME` | Collapse a clade by taxonomic group name. Checks monophyly; warns and skips if non-monophyletic (or aborts with `--strict`). Repeatable. |
| `--strict` | Abort on non-monophyletic clades instead of skipping |
| `--collapse-taxa TAXA` | Collapse by specific taxon names (comma-separated). Supports `label=NAME` and `type=TYPE` tokens. Repeatable. |
| `--collapse-rank RANK` | Collapse ALL monophyletic groups at the given taxonomic rank (e.g. `phylum`, `class`). Requires taxonomy info. |
| `--collapse-style {collapse,cartoon}` | Collapse style for `--collapse-rank` only (ignored by `--clade` and `--collapse-taxa`): `collapse` (triangle + label) or `cartoon` (triangle preserving branch span). Default: `collapse`. |

**`--collapse-taxa` format examples:**

```bash
# Basic: comma-separated taxon names
--collapse-taxa "TaxonA,TaxonB,TaxonC"

# With explicit label and type
--collapse-taxa "TaxonA,TaxonB,label=MyClade,type=cartoon"
```

### 3.15 Clade Coloring and Highlighting

| Option | Description |
|--------|-------------|
| `--auto-color [RANK]` | Auto-assign colors to all monophyletic groups at the given rank (default: phylum). |
| `--highlight SPEC` | Highlight a clade. Format: `"A,B,C[:#RRGGBB[:width[:offset]]]"`. Repeatable. |
| `--color-clade SPEC` | Color a clade (MRCA branch only). Format: `"A,B,C:#RRGGBB"`. Repeatable. |
| `--color-all` | With `--color-clade`, color ALL descendant branches (set_clade_color_all) |
| `--font-clade SPEC` | Set font for a clade. Format: `"A,B,C:FONTNAME[-STYLE[-SIZE]]"`. Repeatable. |
| `--clear-hilights` | Clear all hilight (`!hilight`) annotations, preserving color and font annotations |

**Examples:**

```bash
# Auto-color all phylum-level groups
figtreekit tree.nwk -o out.nex --auto-color phylum

# Highlight with custom color and width
figtreekit tree.nwk -o out.nex --highlight "A,B,C:#FF0000:6:2"

# Color all descendants of a clade
figtreekit tree.nwk -o out.nex --color-clade "A,B,C:#2196F3" --color-all

# Set bold font for a clade
figtreekit tree.nwk -o out.nex --font-clade "A,B,C:Arial-BOLD-14"
```

### 3.16 Taxonomy Analysis

| Option | Description |
|--------|-------------|
| `--taxonomy-levels SPEC` | Custom rank prefix mapping (e.g. `"d:domain,sp:superphylum,p:phylum,c:class,o:order,f:family,g:genus"`) |
| `--taxonomy-delimiter-mode {reverse,greedy,segment}` | Taxonomy parsing mode (default: `reverse`) |
| `--taxonomy-table-sep CHAR` | Separator for table-format taxonomy (Format B, default: `;`) |
| `--taxonomy-source-priority {embedded,table}` | Priority when both formats are present (default: `table`) |
| `--taxonomy-mapping-file FILE` | External taxonomy mapping file (TSV/CSV) |
| `--table-sep CHAR` | Force the column delimiter of the taxonomy mapping file (default: auto-detected from the file extension) |
| `--ignore-malformed` | Skip labels that fail taxonomy parsing |
| `--analyze-taxonomy [RANK]` | Print monophyly report and exit (default rank: phylum) |
| `--check-monophyly NAME` | Check if a group is monophyletic. Supports special IDs: LUCA/LACA/LBCA/root. Repeatable. |
| `--check-taxonomy` | Check taxonomy completeness for all tips and exit |

### 3.17 Multi-Tree Handling

| Option | Description |
|--------|-------------|
| `--multi-tree MODE` | Strategy: `split`, `first`, `last`, `random`, `all` (= split), `ask` (default) |
| `--seed N` | Random seed for `--multi-tree random` |

### 3.18 Sequence Cross-Validation

| Option | Description |
|--------|-------------|
| `--sequences FILE` | Sequence file (only FASTA/FASTQ) for cross-validation with tree tips |
| `--mol-type {DNA,RNA,protein}` | Expected molecule type for validation |
| `--no-cross-check` | Skip tree-sequence cross-validation |
| `--skip-length-check` | Skip sequence length uniformity check |

### 3.19 Rendering

| Option | Description |
|--------|-------------|
| `--render FILE` | Render output to image file (PNG/PDF/SVG/JPEG by extension) |
| `--render-format {PNG,PDF,SVG,JPEG}` | Explicit render format (overrides extension detection) |
| `--render-width PX` | Render width in pixels (default: 1200) |
| `--render-height PX` | Render height in pixels (default: 800) |

### 3.20 FigTree Setup

| Option | Description |
|--------|-------------|
| `--setup-figtree` | Download FigTree v1.4.4 source, apply patches, and compile |
| `--check-figtree` | Check FigTree JAR availability and status |
| `--figtree-jar PATH` | Path to an existing FigTree JAR |

### 3.21 Advanced: Arbitrary FigTree Parameters

| Option | Description |
|--------|-------------|
| `--set KEY=VALUE` | Set any FigTree parameter directly. Repeatable. |

**Examples:**

```bash
figtreekit tree.nwk -o out.nex --set tipLabels.fontSize=8
figtreekit tree.nwk -o out.nex --set polarLayout.angularRange=180000
figtreekit tree.nwk -o out.nex --set scaleAxis.reverseAxis=true
figtreekit tree.nwk -o out.nex --set scaleAxis.significantDigits=2
figtreekit tree.nwk -o out.nex --set appearance.branchLineWidth=2.5
```

The key names follow FigTree's internal parameter naming convention (e.g. `tipLabels.*`, `nodeLabels.*`, `scaleAxis.*`, `polarLayout.*`, `rectilinearLayout.*`, `appearance.*`).

---

## 4. Python API — Complete Reference

### 4.1 FigTreeStyler Class

The core class for all tree styling operations. All setter methods return `self` for method chaining.

```python
from figtreekit import FigTreeStyler, LayoutType, FontStyle

styler = FigTreeStyler("tree.nwk")  # Load from file
styler = FigTreeStyler()            # Empty, load later
```

#### Loading Trees

| Method | Description |
|--------|-------------|
| `load_tree(source)` | Auto-detect file path vs inline Newick/Nexus content |
| `load_file(file_path, encoding=None)` | Load from file with optional encoding |
| `load_content(content)` | Load from string content |
| `get_tree_content()` | Return raw tree content string |
| `parse_tree()` | Return Bio.Phylo tree object |
| `reset(keep_tree=False)` | Reset all annotations, settings, and taxonomy config. Use `keep_tree=True` to preserve the loaded tree content |

#### Layout Configuration

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_layout(layout_type, expansion=None, zoom=None)` | `LayoutType.RECTILINEAR/POLAR/RADIAL` | Set tree layout |
| `set_polar_layout(**kwargs)` | `angular_range`, `root_angle` | Polar-specific settings |
| `set_radial_layout(**kwargs)` | `spread` | Radial-specific settings |
| `set_rectilinear_layout(**kwargs)` | `curvature`, `root_length` | Rectilinear-specific settings |

#### Appearance

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_appearance(**kwargs)` | `background_color`, `foreground_color`, `branch_line_width`, `selection_color` | Global appearance |
| `set_hilighting(is_shown=None, gradient=None)` | — | Toggle hilight display |

#### Labels

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_tip_labels(**kwargs)` | `is_shown`, `font_name`, `font_size`, `font_style` | Tip label settings. `color` and `align` are not valid mapping keys — they are written out verbatim as unrecognized `tipLabels.*` settings (a literal `tipLabels.color` may not be honored by headless rendering); use `set_tip_label_colors()` for label color and `set_align_tip_labels()` for alignment |
| `set_tip_label_colors(color)` | `#RRGGBB` | Write a `[&!color=...]` node annotation per tip and set `colorAttribute="!color"` |
| `set_node_labels(**kwargs)` | `is_shown`, `display_attribute`, `font_name`, `font_size` | Node label settings |
| `set_branch_labels(**kwargs)` | `is_shown`, `display_attribute`, `font_name`, `font_size` | Branch label settings |
| `set_align_tip_labels(align=True)` | — | Align tip labels radially for the currently active layout (rectilinear / radial / polar) |

#### Scale

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_scale_bar(**kwargs)` | `is_shown`, `font_size` | Scale bar settings |
| `set_scale_axis(**kwargs)` | `is_shown`, `automatic_scale`, `reverse_axis`, `show_grid`, `font_size`, `significant_digits` | Scale axis (time axis) |
| `set_scale(**kwargs)` | `root_age`, `scale_factor` | Scale parameters |

#### Legend

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_legend(**kwargs)` | `is_shown`, `position` | Legend settings |

#### Node Decorations

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_node_bars(**kwargs)` | `is_shown` and FigTree `nodeBars.*` mapping keys | Node bar decorations |
| `set_node_shapes(**kwargs)` | `is_shown` and FigTree `nodeShapes.*` mapping keys | Node shape decorations |

#### Tree Properties

| Method | Parameters | Description |
|--------|-----------|-------------|
| `set_trees(rooting, rooting_type, transform, transform_type, order, order_type)` | See the enums in 4.2 below | Rooting, transform, ordering |

#### Clade Annotations

| Method | Description |
|--------|-------------|
| `highlight_clade(taxon_names, color="#804548", width=4, offset=0.0)` | Add `[&!hilight]` annotation |
| `set_clade_color(taxon_names, color)` | Add `[&!color]` to MRCA branch only |
| `set_clade_color_all(taxon_names, color)` | Add `[&!color]` to ALL descendant branches |
| `set_clade_font(taxon_names, font_name, font_style, font_size)` | Add `[&!font]` annotation |
| `set_clade_stroke(taxon_names, stroke_width)` | Set branch stroke width |
| `set_clade_hilight(clade_identifier, tip_count, height, color)` | Low-level hilight injection |
| `style_monophyletic_clade(taxon_names, color, highlight_color, ...)` | Combined color + highlight + font for monophyletic clades |
| `clear_clade_hilights()` | Remove all hilight annotations |
| `clear_annotations()` | Remove ALL annotations |

#### Clade Collapse

| Method | Description |
|--------|-------------|
| `collapse_clade(taxon_names, label=None, collapse_type="collapse", allow_partial=False)` | Collapse clade by taxon names |
| `cartoon_clade(taxon_names, label=None, allow_partial=False)` | Collapse in cartoon style |
| `collapse_by_group(group_name, pattern=None, mapping_file=None, label=None, collapse_type="collapse")` | Collapse by taxonomic group name |
| `clear_collapses()` | Remove all collapse annotations |
| `get_collapses()` | Return list of current collapses |

#### Taxonomy Analysis

| Method | Description |
|--------|-------------|
| `configure_taxonomy(*, delimiter_mode, table_sep, source_priority, mapping_file, ignore_malformed, file_delimiter)` | Configure taxonomy parsing (keyword-only arguments) |
| `parse_label_taxonomy(pattern)` | Parse all labels with regex pattern |
| `analyze_taxonomy(pattern, mapping_file, rank, style_monophyletic, color, highlight_color)` | Full taxonomy analysis with monophyly detection |
| `analyze_taxonomy_from_mapping(mapping_file, rank, style_monophyletic)` | Analyze from external mapping file |
| `check_monophyly(taxon_names)` | Check if taxa form a monophyletic group |
| `check_monophyly_by_group(group_name, pattern, mapping_file)` | Check monophyly by group name |
| `check_taxonomy_completeness(pattern, mapping_file, required_ranks)` | Report missing taxonomy data |

#### Validation and Export

| Method | Description |
|--------|-------------|
| `validate()` | Run structural validation, return list of issues |
| `get_clade_info(taxon_names)` | Get MRCA info for taxa |
| `get_annotations()` | Return all node annotations |
| `get_settings()` | Return current FigTree settings dict |
| `apply_dict(settings_dict)` | Apply settings from dictionary |
| `set_custom_param(key, value)` | Set arbitrary FigTree parameter |
| `strip_annotations()` | Remove bracket comments from tree content |
| `export(output_file, include_taxa_block=True, single_tree=False)` | Export to Nexus file |
| `render(output_file, format=None, width=1200, height=800, jar_path=None, include_taxa_block=True, keep_nex=False, timeout=120)` | Render to image via FigTree JAR (`timeout` in seconds) |

### 4.2 Enumerations

```python
from figtreekit import LayoutType, FontStyle
from figtreekit.enums import RootingType, TransformType, OrderType
```

| Enum | Values |
|------|--------|
| `LayoutType` | `RECTILINEAR`, `POLAR`, `RADIAL` |
| `FontStyle` | `PLAIN` (0), `BOLD` (1), `ITALIC` (2), `BOLD_ITALIC` (3) |
| `RootingType` | `USER_SELECTION`, `MID_POINT` |
| `TransformType` | `CLADOGRAM`, `PHYLOGRAM` |
| `OrderType` | `INCREASING_NODE_DENSITY`, `DECREASING_NODE_DENSITY` |

### 4.3 Library Mode API

Standardized functions for pipeline integration (Snakemake/Nextflow):

```python
from figtreekit import (
    parse_taxonomy,         # parse_taxonomy(label, mode="reverse")
    parse_taxonomy_auto,    # Auto-detect format
    detect_taxonomy_format, # Detect Format A vs B
    is_monophyletic,        # is_monophyletic(tree, taxon_label, rooted=True)
    load_tree,              # load_tree(path, validate=True)
    cross_validate,         # cross_validate(tree_path, seq_path, strict=True)
    validate_input_file,    # validate_input_file(path)
    deep_validate_newick,   # deep_validate_newick(content, label="<string>")
    deep_validate_fasta,    # deep_validate_fasta(path, expected_alphabet=None)
    apply_cli_args,         # apply_cli_args(styler, args)
)
```

### 4.4 Exception Hierarchy

| Exception | Base | Purpose |
|-----------|------|---------|
| `FigTreeKitError` | `Exception` | Base class for all FigTreeKit exceptions |
| `ParseError` | `FigTreeKitError` | Tree/sequence file parsing errors |
| `ValidationError` | `FigTreeKitError` | Input validation failures |
| `ExportError` | `FigTreeKitError` | Export/render errors |
| `RenderError` | `ExportError` | Rendering failure (missing Java runtime, failed FigTree source download / Ant compilation, non-zero exit from the headless renderer) |
| `PhyloFormatError` | `ParseError` | File format error (Library Mode API alias) |
| `TaxonomyConflictError` | `ValidationError` | Taxonomy conflict (Library Mode API alias) |
| `MonophylyError` | `ValidationError` | Monophyly analysis error (Library Mode API alias) |
| `CompatibilityWarning` | `UserWarning` | FigTree compatibility warning |

---

## 5. Configuration File (JSON)

Apply multiple FigTree settings via a JSON file:

```json
{
    "layout.layoutType": "POLAR",
    "appearance.backgroundColour": "#FAFAFA",
    "appearance.branchLineWidth": 2.0,
    "tipLabels.isShown": true,
    "tipLabels.fontName": "Arial",
    "tipLabels.fontSize": 10,
    "nodeLabels.isShown": false,
    "scaleAxis.isShown": true,
    "scaleAxis.reverseAxis": true,
    "polarLayout.angularRange": 180000,
    "polarLayout.rootAngle": 90000
}
```

```bash
figtreekit input.tre -o output.nex --config style.json
```

---

## 6. Rendering

FigTreeKit includes a patched FigTree v1.4.4 JAR for headless rendering. The PyPI package bundles the pre-built JAR — usually no extra setup is needed.

### Supported output formats

| Format | Extension | Best For |
|--------|-----------|----------|
| PNG | `.png` | Web, presentations, quick preview |
| PDF | `.pdf` | Publication, vector editing |
| SVG | `.svg` | Web, scalable vector graphics |
| JPEG | `.jpg`, `.jpeg` | Small file size (lossy) |

### CLI rendering

```bash
figtreekit input.tre -o out.nex --render tree.png
figtreekit input.tre -o out.nex --render tree.pdf --render-width 2400 --render-height 1600
```

### API rendering

```python
styler.render("tree.png", format="PNG", width=2400, height=1600)
styler.render("tree.pdf", format="PDF", width=2400, height=1600)
```

### Rebuild FigTree JAR (from source)

```bash
figtreekit --setup-figtree
figtreekit --check-figtree
```

`--setup-figtree` downloads the official FigTree v1.4.4 source from GitHub, copies the four FigTreeKit patches from `_figtree_patch/src/figtree/` into the source tree (`treeviewer/treelayouts/RadialTreeLayout.java`, `treeviewer/decorators/AttributableDecorator.java`, `treeviewer/decorators/DiscreteColourDecorator.java`, and `treeviewer/painters/ScaleAxisPainter.java`), adjusts `build.xml` source/target levels for modern JDKs, patches the `javax.activation` dependency in `DiscreteColourScaleDialog.java`, and runs `ant dist`. The compiled JAR defaults to `~/.figtreekit/figtree/dist/figtree.jar`; a JAR passed explicitly with `--figtree-jar` is recorded in `~/.figtreekit/figtree_path.txt`. See [`_figtree_patch/README.md`](../_figtree_patch/README.md) for the equivalent manual build steps.

### Use existing FigTree JAR

```bash
figtreekit --setup-figtree --figtree-jar /path/to/figtree.jar
```

This combination does not trigger the source download or the Ant compilation: `setup_figtree()` only checks that the given JAR path exists and then records it in `~/.figtreekit/figtree_path.txt` for subsequent renders.

---

## 7. Taxonomy Analysis Workflow

FigTreeKit supports two taxonomy label formats:

- **Format A (embedded)**: `GCA_001_d_Archaea_p_Euryarchaeota_c_Methanobacteria_...` (rank markers wrapped in **single underscores**, e.g. `_d_`, `_p_`)
- **Format B (table)**: `d__Archaea;p__Euryarchaeota;c__Methanobacteria;...` (GTDB double-underscore markers, semicolon-separated)

### Complete CLI workflow

```bash
# 1. Check taxonomy completeness
figtreekit tree.nwk --check-taxonomy --taxonomy-levels "d:domain,p:phylum,c:class,o:order,f:family,g:genus"

# 2. Analyze monophyly at phylum level
figtreekit tree.nwk --analyze-taxonomy phylum --taxonomy-levels "d:domain,p:phylum,c:class"

# 3. Check specific group
figtreekit tree.nwk --check-monophyly Cyanobacteriota

# 4. Auto-color + collapse + export + render
figtreekit tree.nwk -o out.nex \
  --taxonomy-levels "d:domain,sp:superphylum,p:phylum,c:class,o:order,f:family,g:genus" \
  --layout polar --auto-color phylum \
  --collapse-rank class --collapse-style cartoon \
  --tip-labels-hide \
  --set polarLayout.angularRange=180000 --set polarLayout.rootAngle=90000 \
  --render out.png --render-width 2400 --render-height 1600 --force
```

### Complete API workflow

```python
from figtreekit import FigTreeStyler, LayoutType, render_with_figtree

# Load and configure
styler = FigTreeStyler("tree.nwk")
styler.set_layout(LayoutType.POLAR)
styler.set_tip_labels(is_shown=False)
styler.set_polar_layout(angular_range=180, root_angle=270)
styler.set_scale_axis(is_shown=True, reverse_axis=False, font_size=14, significant_digits=2)

# Taxonomy-driven coloring
styler.analyze_taxonomy(mapping_file="taxonomy.tsv", rank="phylum",
                        style_monophyletic=True, color="#E91E63")

# Collapse at class level
styler.collapse_by_group("Methanobacteria", collapse_type="cartoon")

# Export and render
styler.export("output.nex")
render_with_figtree("output.nex", "output.png", format="PNG", width=2400, height=1600)
```

---

## 8. Batch Processing

Process all tree files in a directory:

```bash
figtreekit trees_dir/ -o output_dir/ --layout polar --config style.json --force
```

---

## 9. Exit Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 0 | Success | All operations completed successfully |
| 1 | Runtime error | Dependency issues, self-test failures, unexpected errors |
| 2 | Usage error | Invalid command-line arguments, missing input |
| 3 | Data error | Invalid input data (malformed tree, bad sequences) |
| 130 | Interrupted | User pressed Ctrl+C (SIGINT) or SIGTERM received |

> These exit codes are centrally defined by the `ExitCode` (`IntEnum`) in `figtreekit/_cli.py`; the numeric values match the table above.

---

## 10. Troubleshooting

| Problem | Solution |
|---------|----------|
| "File not found" | Ensure input path exists and is a regular file |
| "Multiple trees detected" | Use `--multi-tree first/split/last/random/all` (the default `ask` aborts with exit code 2) |
| "Non-monophyletic group" warning | The collapse is skipped by default with a warning while the remaining operations continue; use `--strict` to abort and report an error instead of skipping |
| "Negative branch length" | Fix tree before processing |
| "Duplicate tip name" | Ensure all tip names are unique |
| "Control character detected" | Remove the control characters from the input file |
| "Tree-sequence cross-validation FAILED" | Use `--no-cross-check` or fix label mismatches |
| Slow processing on large trees | Use `--low-memory`; allow 2–4 GB of RAM for trees with more than 50k tips |
| FigTree JAR not found | Run `figtreekit --setup-figtree` or set `--figtree-jar` |
| `ClassCastException` in FigTree | Avoid applying `set_clade_color()` + `highlight_clade()` to the same taxa; use `set_clade_color_all()` instead |

---

## 11. FigTree Parameter Reference (--set keys)

Common keys for `--set KEY=VALUE`:

| Key | Type | Description |
|-----|------|-------------|
| `tipLabels.isShown` | bool | Show/hide tip labels |
| `tipLabels.fontName` | string | Tip label font family |
| `tipLabels.fontSize` | int | Tip label font size |
| `tipLabels.fontStyle` | int | 0=plain, 1=bold, 2=italic, 3=bold-italic |
| `tipLabels.color` | color | Tip label color (this literal value may not be honored under headless rendering; annotation-based coloring via `--label-color` / `set_tip_label_colors()` is recommended) |
| `nodeLabels.isShown` | bool | Show/hide node labels |
| `nodeLabels.displayAttribute` | string | Node label attribute |
| `branchLabels.isShown` | bool | Show/hide branch labels |
| `appearance.branchLineWidth` | float | Branch line width |
| `appearance.backgroundColour` | color | Background color |
| `layout.layoutType` | string | RECTILINEAR / POLAR / RADIAL |
| `layout.expansion` | int | Layout expansion |
| `layout.zoom` | float | Layout zoom |
| `polarLayout.angularRange` | int | Angular range (the stored value is (360 − angle) × 1000, e.g. 180000 = 180°, 0 = 360°) |
| `polarLayout.rootAngle` | int | Root angle (the stored value is (angle − 180) × 1000, e.g. 90000 = 270°) |
| `radialLayout.spread` | float | Radial spread factor (>= 0, default: 0.5; corresponds to `--radial-spread`) |
| `rectilinearLayout.curvature` | int | Branch curvature |
| `rectilinearLayout.rootLength` | int | Root length (px) |
| `scaleAxis.isShown` | bool | Show/hide scale axis |
| `scaleAxis.reverseAxis` | bool | Reverse axis direction |
| `scaleAxis.fontSize` | int | Axis font size |
| `scaleAxis.significantDigits` | int | Number of significant digits |
| `scaleBar.isShown` | bool | Show/hide scale bar |
| `legend.isShown` | bool | Show/hide legend |
| `trees.rooting` | bool | Rooted/unrooted |
| `trees.transform` | bool | Enable transform |
| `trees.transformType` | string | cladogram / phylogram |
| `trees.order` | bool | Enable branch ordering |
| `trees.orderType` | string | Increasing/Decreasing Node Density |

> **Note**: Polar layout angles are stored as FigTree's internal slider values. For the angular range the stored value is (360 − angle) × 1000, so `--set polarLayout.angularRange=180000` equals 180° and `--set polarLayout.angularRange=0` equals 360°. The root angle carries an additional offset: the stored value is (angle − 180) × 1000, so `--set polarLayout.rootAngle=90000` equals 270°. The Python API `set_polar_layout(angular_range=180)` accepts degrees directly.
