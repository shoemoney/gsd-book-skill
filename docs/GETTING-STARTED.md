<!-- generated-by: gsd-doc-writer -->
# Getting Started with kdp-book-launch

A first-run guide for new users. This skill takes a finished markdown manuscript through a full Amazon KDP launch — editorial review, AI chapter illustrations, cover production, EPUB + PDF builds, and launch collateral.

---

## 1. Prerequisites

You need the following before running anything.

**OS:** macOS or Linux. Windows is not supported (some scripts hardcode macOS font paths).

**Python 3.10+**
Scripts use `str | None` union syntax (PEP 604) and require 3.10 or later.

```bash
python3 --version   # must be >= 3.10
```

**External CLIs** — install all of these before running the build pipeline:

| Tool | Install (macOS) | Install (Linux) | Used by |
|------|----------------|-----------------|---------|
| pandoc | `brew install pandoc` | `apt-get install pandoc` | `build_print_pdf.py` |
| Chrome or Chromium (headless) | Ships with Google Chrome | `apt-get install chromium` | `build_print_pdf.py` |
| ImageMagick 7+ (`magick` binary) | `brew install imagemagick` | `apt-get install imagemagick` | `make_bw_variants.py` |
| epubcheck | `brew install epubcheck` | package varies by distro | EPUB validation |
| Node.js + npx | `brew install node` | `apt-get install nodejs npm` | `kdp-book-generator` EPUB/PDF build |

**API key:**

- `OPENROUTER_API_KEY` — required to generate chapter illustrations and cover art via OpenRouter. Set it in your shell profile:

```bash
export OPENROUTER_API_KEY="sk-or-..."
```

See [docs/CONFIGURATION.md](./CONFIGURATION.md) for full environment variable details.

---

## 2. Install the skill

Clone this repo and symlink the `skill/` directory into `~/.claude/skills/`:

```bash
# Clone
git clone https://github.com/shoemoney/gsd-book-skill ~/Projects/gsd-book-skill

# Symlink the skill so Claude Code can find it
ln -s ~/Projects/gsd-book-skill/skill ~/.claude/skills/kdp-book-launch

# Verify
ls ~/.claude/skills/kdp-book-launch/
# Expected: SKILL.md  scripts/  templates/  references/
```

Claude Code discovers skills by directory name. Once the symlink is in place, Claude will load `kdp-book-launch` whenever you ask it to publish or launch a book on KDP.

---

## 3. Install Python dependencies

From the repo root:

```bash
pip install -r requirements.txt
```

This installs `Pillow >= 10.0` and `pypdf >= 4.0`. On systems that enforce PEP 668 (Debian 12+, Ubuntu 23.04+), use a virtual environment or `pipx`:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

---

## 4. Set up your book project

The skill operates on **your book project** — a separate directory (not this repo). The layout it expects:

```
my-book/
  _launch_config.json       # central config (see below)
  Manuscript.md             # your manuscript (H2 per chapter)
  chapters/                 # OR per-chapter split files
    01-introduction.md
    02-chapter-name.md
  ref_images/               # protagonist reference photos (3-5 images)
  prompts/
    chapters/               # one .txt prompt file per chapter slug
  images/
    chapters/               # generated color illustrations land here
    chapters-bw/            # B&W print variants land here
  covers/                   # cover art files
  dist/                     # build outputs (EPUB, PDFs)
```

### Minimal `_launch_config.json`

Copy the template from this repo and fill in your book's details:

```bash
cp ~/Projects/gsd-book-skill/skill/templates/launch_config.json.template my-book/_launch_config.json
```

The minimum fields to fill before running any script:

```json
{
  "title": "Your Book Title",
  "author": "Your Name",
  "paths": {
    "prompts_dir": "prompts/chapters",
    "color_images_dir": "images/chapters"
  },
  "chapters": [
    {
      "slug": "ch01-opening",
      "display_title": "Chapter 1: The Opening",
      "manuscript_header": "## CHAPTER 1:",
      "has_protagonist": false,
      "use_strong_refs": false
    }
  ]
}
```

Set `has_protagonist: false` for the smoke test — this skips the protagonist reference image lookup so you do not need `ref_images/` set up yet. Once you have real reference photos, set it to `true` and add a `protagonist` block; see `examples/launch_config.json.example` for the full annotated config.

The `slug` field is the join key across `prompts/chapters/{slug}.txt`, `images/chapters/{slug}.png`, and the chapter list in `_launch_config.json`.

---

## 5. Smoke test: generate one chapter image

Before running, create the prompt file the script will read:

```bash
mkdir -p my-book/prompts/chapters
echo "A dramatic establishing shot of a city at night, noir style, no people." \
  > my-book/prompts/chapters/ch01-opening.txt
```

Then, from your book project directory:

```bash
cd my-book
python3 ~/Projects/gsd-book-skill/skill/scripts/generate_chapter_images.py ch01-opening
```

This reads `_launch_config.json` from the current directory (or pass `--config path/to/_launch_config.json` to specify it explicitly), reads the prompt from `prompts/chapters/ch01-opening.txt`, and writes the illustration to `images/chapters/ch01-opening.png`.

A successful run prints something like:

```
-> generating 1 chapter image(s)
  [ch01-opening] attempt 1/3 (refs: 0)…
  [ch01-opening] OK wrote images/chapters/ch01-opening.png (142.3 KB)
```

The script is idempotent — it skips the file if it already exists. Use `--force` to regenerate:

```bash
python3 ~/Projects/gsd-book-skill/skill/scripts/generate_chapter_images.py ch01-opening --force
```

To generate all chapters at once:

```bash
python3 ~/Projects/gsd-book-skill/skill/scripts/generate_chapter_images.py --all
```

If you see `config not found`, check that `_launch_config.json` exists in the current directory or pass `--config`.

---

## 6. Run the full workflow via Claude Code

Once the skill is installed and your project is set up, open Claude Code in your book project directory and say:

```
Launch my book on KDP
```

Claude will load `skill/SKILL.md` and walk you through the five-phase workflow — manuscript lock, chapter illustrations, cover production, EPUB/PDF build, and KDP launch prep — with author-approval gates between each phase.

For the complete workflow reference, see:

- [`skill/SKILL.md`](../skill/SKILL.md) — the canonical runbook Claude loads
- [`docs/ARCHITECTURE.md`](./ARCHITECTURE.md) — how the scripts and phases fit together
- [`docs/CONFIGURATION.md`](./CONFIGURATION.md) — all config fields and environment variables

---

## Common setup issues

**`config not found` on first run**
The scripts look for `_launch_config.json` in the current working directory. Run from your book project root, or pass `--config /path/to/_launch_config.json`.

**`prompt file missing` error**
Each chapter slug requires a corresponding `.txt` file at `prompts/chapters/{slug}.txt`. Create the file with your scene description before running the image generator.

**`OPENROUTER_API_KEY` not set**
Image generation scripts check for this key at call time (not at import time), so `--help` works without it, but actual generation will fail. Set the variable in your shell profile and restart your terminal session.

**`canonical_ref missing` or `strong_refs all missing`**
This happens when `has_protagonist: true` and the reference image file does not exist. Either set `has_protagonist: false` for the chapter, or place your protagonist reference photos in `ref_images/` and update the `protagonist` block in `_launch_config.json`.

**`magick: command not found`**
ImageMagick 7+ provides the `magick` binary. Older versions (6.x) use `convert` instead and are not supported. Install ImageMagick 7: `brew install imagemagick` on macOS.

**Python version too old**
Scripts use `str | None` union syntax introduced in Python 3.10. Running on 3.9 or earlier produces a `SyntaxError`. Use `python3 --version` to verify and upgrade if needed.

**PEP 668 `externally-managed-environment` error**
On Debian 12+ / Ubuntu 23.04+, use a virtual environment: `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`.
