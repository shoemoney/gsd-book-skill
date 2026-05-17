<!-- generated-by: gsd-doc-writer -->
# Architecture

`kdp-book-launch` (installed as a Claude Code skill) is a Python toolkit for taking a finished manuscript through an Amazon KDP launch — editorial review, AI-generated chapter illustrations, cover art, EPUB and print PDF compilation, and launch collateral. The skill is genre-agnostic and parameterized entirely through a single JSON config file.

---

## Repository layout

```
gsd-book-skill/
├── skill/
│   ├── SKILL.md                   Claude skill manifest + operator runbook
│   ├── scripts/                   12 Python 3.10+ executable scripts
│   │   ├── _config.py             shared config loader (imported by every script)
│   │   ├── generate_chapter_images.py
│   │   ├── generate_front_cover.py
│   │   ├── generate_back_cover.py
│   │   ├── make_bw_variants.py
│   │   ├── build_book_md.py
│   │   ├── epub_embed_images.py
│   │   ├── build_print_pdf.py
│   │   ├── compose_cover_wrap.py
│   │   ├── build_visual_companion.py
│   │   ├── build_social_pack.py
│   │   └── postprocess.py
│   ├── templates/                 *.template files with {ALL_CAPS_PLACEHOLDER} syntax
│   └── references/                methodology markdown docs (editorial, likeness audit, etc.)
├── examples/                      skeleton configs for new projects
└── docs/                          project documentation
```

The `skill/` subtree is what gets installed to `~/.claude/skills/kdp-book-launch/`. The root contains repo-level docs and tooling.

---

## Component diagram

```mermaid
graph TD
    CFG[_launch_config.json] --> scripts
    MS[Manuscript.md] --> BBM[build_book_md.py]
    BBM --> BMD[_build_book.md]
    BMD --> KBG[kdp-book-generator\nexternal Node CLI]
    KBG --> EPUB[dist/book.epub]
    EPUB --> EEI[epub_embed_images.py]
    BMD --> BPP[build_print_pdf.py]
    BPP --> PDF[dist/book-paperback.pdf\ndist/book-hardcover.pdf]
    PDF --> POST[postprocess.py]
    GCI[generate_chapter_images.py] --> IMGS[images/chapters/*.png]
    IMGS --> MBW[make_bw_variants.py]
    MBW --> BW[images/chapters-bw/*.png]
    GFC[generate_front_cover.py] --> CART[covers/*.jpg]
    GBC[generate_back_cover.py] --> CART
    CART --> CCW[compose_cover_wrap.py]
    CCW --> WRAP[dist/*-wrap.pdf]
    CFG --> BVC[build_visual_companion.py]
    CFG --> BSP[build_social_pack.py]
    BVC --> VCP[visual-companion.pdf]
    BSP --> SOC[social/*.jpg]
```

---

## Data flow — manuscript to launch

The toolkit operates in five sequential phases. Each phase's outputs feed the next.

**Phase 1 — Manuscript Lock**

The author supplies `Manuscript.md` (a single Markdown file with `## CHAPTER N:` H2 headers). Claude performs an editorial read using `templates/editorial-prompt.md.template` and an optional canon audit using the methodology docs in `references/`. No scripts run in this phase.

**Phase 2 — Chapter Illustrations**

1. The author writes one prompt file per chapter to `prompts/chapters/{slug}.txt`, where `{slug}` matches `chapters[].slug` in `_launch_config.json`.
2. `generate_chapter_images.py` reads each prompt, attaches protagonist reference images from `ref_images/`, and calls the OpenRouter API (model: `google/gemini-3-pro-image-preview`). Output: `images/chapters/{slug}.png`.
3. `make_bw_variants.py` converts each color PNG to grayscale for print interiors. Calls `magick` (ImageMagick 7). Output: `images/chapters-bw/{slug}.png`.

The slug is the connective tissue: `chapters[].slug` → `prompts/chapters/{slug}.txt` → `images/chapters/{slug}.png` → inserted into the manuscript by `build_book_md.py` via `chapters[].manuscript_header`.

**Phase 3 — Cover Production**

1. `generate_front_cover.py` and `generate_back_cover.py` each read a prompt from `prompts/Covers/` and call the same OpenRouter model. Output: art-only PNGs in `covers/`.
2. The author overlays typography in a vector editor and exports `covers/front-cover.jpg` and `covers/back-cover.jpg` at 300 DPI.
3. `compose_cover_wrap.py` (Pillow) stitches front, spine, and back into a single landscape PDF sized to KDP wrap specifications. Spine width is calculated programmatically from page count and paper type.

Note: `compose_cover_wrap.py` requires the final page count, which is only known after Phase 4. On a first pass, estimate; rebuild after Phase 4 is complete.

**Phase 4 — Build and Compile**

1. `build_book_md.py` reads `Manuscript.md` and `_launch_config.json`, inserts chapter images after each chapter header (keyed by `manuscript_header` literal), promotes chapter H2s to H1 for pagination, and writes `_build_book.md`.
2. The user runs `kdp-book-generator` (external Node CLI, installed separately) against `_build_book.md` to produce `dist/book.epub`.
3. `epub_embed_images.py` patches the EPUB in-place: scans OEBPS XHTML for `<img src>` references, copies the image files into the zip, and adds manifest entries to `content.opf`. (`kdp-book-generator` references but does not bundle images.)
4. `build_print_pdf.py` converts `_build_book.md` to HTML via `pandoc`, wraps it in print CSS (6×9 trim, KDP margins, EB Garamond), then renders to PDF via headless Chrome.
5. `postprocess.py` (pypdf) stamps PDF metadata (title, author, subject, keywords) on the output files.

**Phase 5 — Launch Prep**

1. `build_visual_companion.py` (Pillow) composes a Letter-size PDF — cover page, one page per chapter illustration with caption extracted from the prompt's `SCENE:` block.
2. `build_social_pack.py` (Pillow) renders 30+ JPGs across six platform/size combinations, pulling quote and premise copy from `_launch_config.json`.

---

## Key abstractions

### `_config.py` — shared config loader

Every script in `skill/scripts/` imports `_config.py` via an explicit `sys.path` insert so it works whether called from the skill install directory or copied locally.

Public surface:
- `find_config(explicit)` — resolves config path from `--config` arg, `$KDP_LAUNCH_CONFIG` env var, or `./_launch_config.json` in cwd. Calls `sys.exit()` if nothing is found.
- `load_config(explicit)` — loads JSON and strips `_comment` keys so inline doc comments do not reach consumers.
- `project_root(cfg_path)` — returns the directory containing the config file. All relative paths in the config are resolved against this.
- `add_config_arg(ap)` — registers `--config` on any `argparse.ArgumentParser`.

### Slug-keyed chapters

`chapters[].slug` is the single identifier that spans the whole pipeline:

| Asset | Path |
|---|---|
| Prompt | `prompts/chapters/{slug}.txt` |
| Color illustration | `images/chapters/{slug}.png` |
| B&W illustration | `images/chapters-bw/{slug}.png` |
| Config entry | `chapters[].slug` in `_launch_config.json` |
| Manuscript anchor | `chapters[].manuscript_header` (H2 literal matched by `build_book_md.py`) |

If a slug is in the config but the prompt or image is missing, each script issues a `WARN` to stderr and continues rather than exiting.

### Idempotent generators

`generate_chapter_images.py`, `make_bw_variants.py`, and `build_visual_companion.py` all skip existing outputs by default. Pass `--force` to rebuild. `generate_chapter_images.py` additionally hard-caps API retries at 3 attempts per slug to bound OpenRouter spend.

### External dependency boundary at `kdp-book-generator`

This skill does not shell out to `kdp-book-generator`. It prepares `_build_book.md` as input and post-processes the EPUB output, but the user runs `kdp-book-generator` directly as a separate step. This keeps the external Node dependency out of the Python scripts entirely.

---

## External tool boundaries

| Tool | Used by | Purpose |
|---|---|---|
| OpenRouter API (`google/gemini-3-pro-image-preview`) | `generate_chapter_images.py`, `generate_front_cover.py`, `generate_back_cover.py` | AI image generation |
| `magick` (ImageMagick 7) | `make_bw_variants.py` | Grayscale conversion for print interiors |
| `pandoc` | `build_print_pdf.py` | Markdown → HTML conversion |
| Headless Chrome / Chromium | `build_print_pdf.py` | HTML → print PDF with embedded images |
| `epubcheck` | User-run validation step | EPUB spec compliance before KDP upload |
| `kdp-book-generator` (Node CLI) | User-run build step | Markdown → EPUB |
| Pillow (PIL) | `compose_cover_wrap.py`, `build_visual_companion.py`, `build_social_pack.py` | Image compositing and PDF assembly |
| `pypdf` | `postprocess.py` | PDF metadata stamping |

`pandoc` and `imagemagick` install via `brew install pandoc imagemagick`. Chrome must be present at one of the standard paths (`/Applications/Google Chrome.app/...`, `/usr/bin/google-chrome`, `/usr/bin/chromium`, `/usr/bin/chromium-browser`) or specified via `--chrome` / `$CHROME_BIN`.

---

## Configuration contract

A single JSON file (`_launch_config.json` at the consumer project root) drives every script. The canonical template is `skill/templates/launch_config.json.template`.

Top-level sections:

| Section | Purpose |
|---|---|
| `title`, `subtitle`, `author`, `year`, `keywords` | Book metadata used in EPUB front matter and PDF metadata |
| `paths` | All directory and file paths relative to project root (`manuscript_md`, `build_md`, `prompts_dir`, `color_images_dir`, `bw_images_dir`, `covers_dir`, `dist_dir`, `social_dir`) |
| `protagonist` | `canonical_ref` (single reference image) and `strong_refs` (multi-image bundle) for AI likeness anchoring |
| `chapters[]` | One entry per chapter: `slug`, `display_title`, `manuscript_header`, `has_protagonist`, optional `use_strong_refs`, optional `custom_refs` |
| `cover` | Paths to front/back art; spine text, color, and background colors used by `compose_cover_wrap.py` |
| `social` | Pull quotes, premise text, and comp-title strings for `build_social_pack.py` |
| `pdf_metadata` | Title, author, subject, keywords, producer, creator stamped by `postprocess.py` |

The `_config._strip_comments()` function removes `_comment` keys at load time, so the template file can carry inline documentation without breaking JSON consumers.

---

## Python conventions

- Python 3.10+ throughout. Uses PEP 604 type unions (`str | None`), `from __future__ import annotations`, `pathlib.Path` for all filesystem paths.
- Every executable script opens with `#!/usr/bin/env python3` and a module docstring that describes purpose, pipeline steps, required tools, and `Usage:` examples. The docstring doubles as `--help` text via `description=__doc__.split("\n\n")[0]`.
- Error handling is fail-fast: `sys.exit(message)` for unrecoverable errors, `print(..., file=sys.stderr)` warnings for recoverable ones (missing image for a slug, etc.).
- Template placeholder syntax: `{ALL_CAPS_PLACEHOLDER}` — filled by the author editing the file directly, never by Python `str.format()`.
