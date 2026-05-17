<!-- generated-by: gsd-doc-writer -->
# Testing

## Current State

This project has no automated test suite. Verification happens through real production book
launches — the skill has been exercised end-to-end on at least two published titles
(*Why Winners Win* and *Jeremy Christ*). All 12 scripts under `skill/scripts/` are pure Python
3.10+ and have no test runner, fixtures, or coverage configuration at this time.

## Manual Smoke-Testing Checklist

Contributors can verify the skill is not broken before opening a PR using these steps:

**1. Syntax check all scripts**

```bash
python3 -m py_compile skill/scripts/_config.py
python3 -m py_compile skill/scripts/build_book_md.py
python3 -m py_compile skill/scripts/build_print_pdf.py
python3 -m py_compile skill/scripts/build_social_pack.py
python3 -m py_compile skill/scripts/build_visual_companion.py
python3 -m py_compile skill/scripts/compose_cover_wrap.py
python3 -m py_compile skill/scripts/epub_embed_images.py
python3 -m py_compile skill/scripts/generate_back_cover.py
python3 -m py_compile skill/scripts/generate_chapter_images.py
python3 -m py_compile skill/scripts/generate_front_cover.py
python3 -m py_compile skill/scripts/make_bw_variants.py
python3 -m py_compile skill/scripts/postprocess.py
```

Or as a one-liner:

```bash
python3 -m py_compile skill/scripts/*.py
```

**2. Verify argparse setup (no config needed)**

```bash
python3 skill/scripts/build_book_md.py --help
python3 skill/scripts/generate_chapter_images.py --help
python3 skill/scripts/build_print_pdf.py --help
python3 skill/scripts/compose_cover_wrap.py --help
python3 skill/scripts/postprocess.py --help
```

Each script should print its usage without error. None of these require a config file
or external services to produce `--help` output.

**3. Test a single chapter image generation**

With a valid `_launch_config.json` in your project root and `$OPENROUTER_API_KEY` set:

```bash
python3 skill/scripts/generate_chapter_images.py <slug>
```

Where `<slug>` matches a chapter entry in your config and has a prompt file at
`{prompts_dir}/{slug}.txt`. The script skips existing outputs by default; pass `--force`
to regenerate.

**4. Verify EPUB output with epubcheck**

After running the full build pipeline, validate the EPUB:

```bash
java -jar epubcheck.jar path/to/output.epub
```

Epubcheck must report zero errors for KDP submission. Download epubcheck from
https://github.com/w3c/epubcheck/releases.

**5. Confirm config loading**

```bash
python3 -c "
import sys; sys.path.insert(0, 'skill/scripts')
from _config import load_config
cfg = load_config('skill/templates/launch_config.json.template')
print('title:', cfg.get('title'))
print('_comment keys stripped:', '_comment' not in cfg)
"
```

This exercises `_strip_comments`, `find_config`, and `load_config` against the bundled
template.

## Adding Automated Tests

If you want to contribute a test suite, `pytest` is the recommended framework. Tests should
live in a `tests/` directory at the repo root.

**Install pytest:**

```bash
pip install pytest
```

**Run tests (once added):**

```bash
pytest tests/
```

### Where to Start

The highest-value unit tests, in priority order:

| Area | What to test | File |
|---|---|---|
| `_config.py` | `_strip_comments` removes `_comment` keys recursively | `skill/scripts/_config.py` |
| `_config.py` | `find_config` resolution order: explicit > env > cwd | `skill/scripts/_config.py` |
| `_config.py` | `find_config` exits with message when path is missing | `skill/scripts/_config.py` |
| `build_book_md.py` | `insert_image` Pattern A (header + location block) | `skill/scripts/build_book_md.py` |
| `build_book_md.py` | `insert_image` Pattern B (header + blank fallback) | `skill/scripts/build_book_md.py` |
| `build_book_md.py` | `resolve_image_path` print-mode selects B&W variant | `skill/scripts/build_book_md.py` |
| `launch_config.json.template` | Required top-level keys are present | `skill/templates/launch_config.json.template` |

Example test skeleton for `_config.py`:

```python
# tests/test_config.py
import json
import pytest
from pathlib import Path
import sys

sys.path.insert(0, str(Path(__file__).resolve().parent.parent / "skill" / "scripts"))
from _config import _strip_comments, load_config


def test_strip_comments_removes_comment_keys():
    data = {"title": "My Book", "_comment": "ignore me", "nested": {"_comment": "also ignored", "x": 1}}
    result = _strip_comments(data)
    assert "_comment" not in result
    assert "_comment" not in result["nested"]
    assert result["title"] == "My Book"
    assert result["nested"]["x"] == 1


def test_strip_comments_handles_lists():
    data = [{"_comment": "drop", "val": 42}]
    result = _strip_comments(data)
    assert result == [{"val": 42}]


def test_load_config_strips_comments(tmp_path):
    cfg_file = tmp_path / "_launch_config.json"
    cfg_file.write_text(json.dumps({"title": "Test", "_comment": "ignore"}))
    result = load_config(str(cfg_file))
    assert result["title"] == "Test"
    assert "_comment" not in result
```

## Known Limitations

- **Image generation** (`generate_chapter_images.py`, `generate_front_cover.py`,
  `generate_back_cover.py`) requires `$OPENROUTER_API_KEY` and makes live API calls.
  Integration tests would need recorded fixtures or a mock HTTP layer and are not
  currently set up.

- **PDF builds** (`build_print_pdf.py`) shell out to `pandoc` and headless Chrome.
  These are large external dependencies unsuitable for a lightweight CI environment
  without a custom Docker image.

- **EPUB compilation** is delegated to the `kdp-book-generator` Node CLI (installed
  separately), so end-to-end EPUB tests would require that package to be present.

- **Pillow-based scripts** (`compose_cover_wrap.py`, `make_bw_variants.py`,
  `build_social_pack.py`, `build_visual_companion.py`) require real image assets as
  input and system fonts at expected macOS paths. Synthetic fixtures would be needed
  for headless CI.
