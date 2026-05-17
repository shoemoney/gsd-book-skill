<!-- generated-by: gsd-doc-writer -->
# Development Guide

Audience: a contributor who wants to modify the skill itself — scripts, templates, or
reference docs. This doc covers setup, layout, conventions, and the workflow for adding
new scripts or templates.

---

## Dev environment setup

**Python 3.10+** is required. The project uses PEP 604 union syntax (`str | None`)
which is unavailable on earlier versions.

> Note: `pip install -e .` (editable install) is not supported — `pyproject.toml` has
> no `[build-system]` block. Install dependencies directly from `requirements.txt`.

```bash
git clone https://github.com/shoemoney/gsd-book-skill
cd gsd-book-skill

# Recommended: isolate with a venv
python3 -m venv .venv
source .venv/bin/activate

# Install runtime dependencies (Pillow, pypdf)
pip install -r requirements.txt
```

**External CLI tools** — not pip-installable, must be present on `$PATH`:

| Tool | Purpose | Install |
|------|---------|---------|
| `pandoc` | Markdown → HTML for PDF interior | `brew install pandoc` or `apt-get install pandoc` |
| Chrome/Chromium | HTML → PDF (headless) | Install Google Chrome or Chromium normally |

The scripts detect Chrome at standard paths (`/Applications/Google Chrome.app/...`,
`/usr/bin/google-chrome`, `/usr/bin/chromium`). Override with `--chrome` or
`$CHROME_BIN`.

---

## Repo layout

```
skill/
  SKILL.md                    # Claude-loaded runbook (5-phase workflow)
  scripts/
    _config.py                # Shared config loader — imported by every script
    build_book_md.py          # Assemble manuscript markdown
    build_print_pdf.py        # Render print-ready PDF via pandoc + headless Chrome
    build_social_pack.py      # Generate social media image assets
    build_visual_companion.py # Visual companion document builder
    compose_cover_wrap.py     # Full cover wrap (front + spine + back)
    epub_embed_images.py      # Post-process EPUB to embed chapter images
    generate_back_cover.py    # Back cover image generation
    generate_chapter_images.py # Per-chapter illustrations via OpenRouter
    generate_front_cover.py   # Front cover image generation
    make_bw_variants.py       # Convert color images to B&W for print interior
    postprocess.py            # PDF metadata stamping
  templates/
    launch_config.json.template      # Central per-book config (copy → _launch_config.json)
    book_config.json.template        # Config for kdp-book-generator
    chapter-image-prompt.txt.template
    front-cover-prompt.txt.template
    back-cover-prompt.txt.template
    editorial-prompt.md.template
    kdp-listing.md.template
  references/
    aesthetic-libraries.md
    canon-audit-methodology.md
    cover-regen-troubleshooting.md
    editorial-review-methodology.md
    kdp-specifications.md
    likeness-audit-methodology.md
    phase-checklist.md
    prompt-structure-guide.md
```

**Naming rules derived from the codebase:**

- Script files: `snake_case.py`. Shared/private modules get a leading underscore: `_config.py`.
- Template files: `descriptive-name.ext.template`. The `.template` suffix signals
  "copy this, then edit" — copies are gitignored at the consumer level.
- Reference docs: `kebab-case.md`, plain Markdown, no YAML frontmatter.

---

## Coding conventions

These are derived from the existing scripts — not aspirational rules.

### Python version and imports

Every script opens the same way:

```python
#!/usr/bin/env python3
"""Tutorial-style module docstring (see below).
...
"""
from __future__ import annotations

import argparse
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent))
from _config import add_config_arg, load_config, project_root  # noqa: E402
```

The `sys.path.insert` lets scripts run as `python3 skill/scripts/foo.py` from any
working directory without installing the package.

### Module docstrings

Every executable script has a long-form docstring that:

- States purpose in the first sentence (used as `argparse` description)
- Lists pipeline steps (numbered)
- Names required external tools and how to install them
- Includes a `Usage:` block with 2-3 example invocations

This docstring doubles as `--help` text — `description=__doc__.split("\n\n")[0]`.

### Paths

Use `pathlib.Path` everywhere. Never `os.path.join`.

```python
# Correct
config = Path(explicit).expanduser().resolve()

# Wrong
config = os.path.join(os.path.expanduser(explicit))
```

### Error handling

Fail fast with `sys.exit(message)` for unrecoverable errors. Write warnings to
`stderr` for recoverable cases — the script continues.

```python
# Unrecoverable — exits immediately
if not p.exists():
    sys.exit(f"config not found: {p}")

# Recoverable — warn and continue
print(f"  WARN: no image for {slug}", file=sys.stderr)
```

No custom exception classes. No traceback suppression.

### External tool invocation

```python
subprocess.run([tool, arg1, arg2], check=True)
```

`check=True` raises `CalledProcessError` on non-zero exit. Silence noisy tools with
`stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL` when the output is not needed
by the caller (see `build_print_pdf.py` for the headless Chrome invocation).

### Shared argparse pattern

Every script that reads the config adds the standard config argument via `_config`:

```python
ap = argparse.ArgumentParser(description=__doc__.split("\n\n")[0])
add_config_arg(ap)  # adds --config / $KDP_LAUNCH_CONFIG support
args = ap.parse_args()
cfg = load_config(args.config)
root = project_root(args.config)
```

`add_config_arg` attaches `--config` with a consistent help string. Do not add your
own `--config` argument — use the shared helper.

### Type hints

Public functions are type-annotated. Small internal helpers can omit annotations when
the name and signature are self-explanatory.

```python
def resolve_image_path(slug: str, root: Path, color_dir: str, bw_dir: str, print_mode: bool) -> str | None:
    ...
```

Use PEP 604 `X | Y` unions (requires `from __future__ import annotations`).

### Constants

Module-level constants use `UPPER_SNAKE_CASE`:

```python
DEFAULT_CONFIG_NAME = "_launch_config.json"
DEFAULT_CHROME_PATHS = [...]
MODEL = "google/gemini-3-pro-image-preview"
```

### Code style

- PEP 8, single-quote strings, 4-space indent.
- Inline comments reserved for non-obvious regex intent or surprising behavior.
- Lint with `ruff check .` before opening a PR.

---

## Adding a new script

1. Create `skill/scripts/your_script.py` using `snake_case`.
2. Open with `#!/usr/bin/env python3` shebang.
3. Write a tutorial-style module docstring (purpose, pipeline steps, required tools,
   `Usage:` examples).
4. Add `from __future__ import annotations` before all other imports.
5. Insert the `sys.path` / `_config` import block:
   ```python
   sys.path.insert(0, str(Path(__file__).resolve().parent))
   from _config import add_config_arg, load_config, project_root  # noqa: E402
   ```
6. Use `add_config_arg(ap)` in your `argparse` setup.
7. Use `pathlib.Path` for all file operations.
8. Fail fast with `sys.exit(message)`; warn to `stderr` for recoverable issues.
9. If the script is user-facing (run directly by contributors or end users), add an
   entry to `skill/SKILL.md` under the appropriate phase section.
10. Add the script to `requirements.txt` comments if it introduces a new external CLI
    dependency.

---

## Adding a new template

1. Name the file `descriptive-name.ext.template` in `skill/templates/`.
2. Use `{ALL_CAPS_PLACEHOLDER}` syntax for values that humans (or Claude) must fill in.
   Do not use Jinja (`{{ }}`), Mustache, or `${}`.
3. For JSON templates: add a top-level `"_comment"` key documenting copy/edit
   instructions. `_config._strip_comments` removes it at load time so it never
   reaches script logic.
   ```json
   {
     "_comment": "Copy to your project root as _launch_config.json and fill in all placeholders.",
     "title": "{BOOK TITLE}",
     ...
   }
   ```
4. The `.template` suffix tells contributors "copy this, then edit" — do not import or
   parse `.template` files directly.
5. Document the new template in `skill/SKILL.md` if contributors need to know it
   exists.

---

## Git workflow

Use **conventional commit** prefixes:

| Prefix | When to use |
|--------|-------------|
| `feat:` | New script, template, or reference doc |
| `fix:` | Bug in an existing script |
| `docs:` | Changes to `skill/SKILL.md`, `skill/references/`, or repo-level docs |
| `refactor:` | Internal restructuring with no behavior change |
| `test:` | Test additions or changes |
| `chore:` | Tooling, deps, `.gitignore`, CI config |

Reference the related issue number in commit messages:
`fix(generate_chapter_images): handle missing slug gracefully (#42)`

PRs should pass `ruff check .` and `pytest tests/` (once tests exist). Squash before
merge.

---

## Releasing

Releases follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). The project is currently
`[Unreleased]` pre-`0.1.0`.

To cut a release:

1. Move the `[Unreleased]` section in `CHANGELOG.md` to a dated version heading
   (e.g., `## [0.1.0] - 2026-05-15`).
2. Update `version` in `pyproject.toml` to match.
3. Tag the commit: `git tag v0.1.0`.
4. Push the tag: `git push origin v0.1.0`.

Do not edit `CHANGELOG.md` outside of this process — it is the canonical release record.
