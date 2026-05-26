# Translating R-Instat

R-Instat's user interface can be displayed in English, French, Portuguese, Russian, Italian, Spanish, or Swahili. This page covers how the translation system works, how developers maintain it, and how translators contribute via CrowdIn.

---

## How Translation Works

R-Instat translates UI text at runtime through a pipeline with three stages:

```
VB source code  →  EN JSON files  →  SQLite database  →  Translated UI
```

**VB source code.** Every UI string originates in the VB.NET codebase — dialog titles, menu items, button labels, tooltip text. These are set via `.Text`, `.ToolTipText`, and setter methods like `.SetLabel()` in the Visual Studio Designer or code.

**EN JSON files.** The two files under `instat/translations/en/` are the canonical English strings:

| File | Contents |
|---|---|
| `r_instat_menus.json` | Menu items, dialog titles |
| `r_instat_not_menus.json` | Labels, button text, checkbox text, tooltip text |

These JSON files feed both the SQLite database (for runtime translation) and CrowdIn (for translator contributions into 6 languages).

**SQLite database.** At runtime, R-Instat reads `instat/translations/rInstatTranslations.db`. The `form_controls` table maps each control to its text via the `id_text` column, which also serves as the lookup key in the `translations` table. The database is auto-generated from the JSON files — when JSON changes on `master`, the `refresh-translations-db.yml` workflow regenerates the `.db` file and opens an auto-PR.

> **Important:** `form_controls.id_text` is not just the display text — it is the key used to look up translations. This is why R-Instat queries the database even when the display language is English. In some cases, `id_text` carries context (e.g. `data1`, `data2`) to allow different translations of the same English word in different dialogs. The text you set in the Visual Studio Designer populates `id_text`, which then becomes the key.

The `id_text` column also controls whether a control is translated at all:

| `id_text` value | Effect |
|---|---|
| *(normal text)* | Translated via the `translations` table |
| `DoNotTranslate` | Text stays as-is — used for dynamic content, R code, user data |
| `ReplaceWithDynamicTranslation` | Text set programmatically at runtime |

`DoNotTranslate` and `ReplaceWithDynamicTranslation` are applied via `translateIgnore.txt` and `translateDynamic.txt` respectively. Prior to each release, a developer runs `UpdateTranslationDatabase()` in `Translations.vb`, which executes SQL to set these flags on matching controls.

---

## Developer Translation Workflow

Developers who add or change UI text in VB code must ensure the English JSON files stay in sync. PR #10159 introduced Python scripts that automate this.

### Prerequisites

- Python 3.11+

### Workflow

```bash
# 1. Edit VB as normal — add controls, change .Text, .ToolTipText, etc.

# 2. Preview what will change
python scripts/sync_translations.py --dry-run

# 3. Apply
python scripts/sync_translations.py

# 4. Review the diff
git diff instat/translations/en/

# 5. Commit VB and JSON together
git add <vb-files> instat/translations/en/
git commit -m "feat: add X dialog"
```

On push, CI runs `check_translations.py --ci`. If it reports missing strings, run step 3 and push again.

---

## Translation Scripts

Five Python scripts live in `scripts/`:

| Script | Mode | Purpose |
|---|---|---|
| `check_translations.py` | Read-only | Reports VB strings missing from EN JSON. Fails CI if gaps found. |
| `sync_translations.py` | Write | Appends missing strings to the correct EN JSON file. `--dry-run` to preview; `--remove_orphan_strings` to also clean up orphans. |
| `remove_translation_strings.py` | Write | Removes orphan EN keys no longer in VB code. Requires `--write --yes`. |
| `translation_common.py` | — | Shared library: VB scanning, pattern matching, JSON I/O. Not called directly. |
| `update_translations_db.py` | — | Converts all language JSON files into `rInstatTranslations.db`. Triggered automatically by `refresh-translations-db.yml`. |

### `check_translations.py`

```text
--ci           CI mode: changed files and GitHub-friendly output
--base=<ref>   Base ref for --ci diff (default: $GITHUB_BASE_REF or master)
               Use --base=origin/master locally to reproduce CI behavior
--verbose      Detailed logs
--json         JSON summary output
files...       Optional explicit VB file list
```

### `sync_translations.py`

```text
--dry-run                 Report changes, write nothing
--remove_orphan_strings   Also run remove_translation_strings as part of sync
--verbose                 Detailed logs
```

### `remove_translation_strings.py`

```text
--dry-run     Report candidates, write nothing
--write       Write deletions (requires --yes)
--yes         Confirm destructive deletion
--verbose     Detailed logs
```

---

## What Gets Extracted

The scanner (in `translation_common.py`) detects these VB patterns:

| Pattern | Example |
|---|---|
| `<control>.Text = "..."` | `lblName.Text = "Summary"` |
| `Me.<control>.Text = "..."` | `Me.lblName.Text = "Summary"` |
| `<control>.ToolTipText = "..."` | `btnRun.ToolTipText = "Execute"` |
| `<control>.SetText("...")` | `ucrBase.SetText("OK")` |
| `<control>.SetLabel("...")` | `ucrHeader.SetLabel("Options")` |
| `<control>.SetLabelText("...")` | `ucrPanel.SetLabelText("Group")` |
| `<control>.SetCheckBoxText("...")` | `ucrCheck.SetCheckBoxText("Show All")` |

Strings passed to other methods are invisible to both check and sync.

**Extractor coverage check.** To prevent silent gaps when new UI text setters are added, `check_translations.py` fails CI if any `Set\w+Text(...)` method appears in `instat/**/*.vb` more than 5 times without a matching extractor regex. If you add a new setter, add its regex to `translation_common.py` and update `KNOWN_TEXT_SETTERS`.

---

## `translateIgnore.txt`

Controls and strings listed here are excluded from translation. The file supports two rule types:

**Control-based patterns** — SQLite-like wildcards (`%` = any sequence, `_` = single char) with `!` negation:

```text
dlgBarChart\_%
!dlgBarChart\_lblTitle
```

**String-based rules** (new in PR #10159) — prefix with `text:` to ignore a literal string globally. Wrap in quotes if the string contains spaces:

```text
text:n:
text:"ww "
!text:n:
```

Control patterns map to `form_controls.id_text = 'DoNotTranslate'` at database update time. `text:` patterns are applied during `sync_translations.py` by removing matching strings from JSON.

---

## CI Integration

`.github/workflows/translation-check.yml` runs `check_translations.py --ci` on every PR to `master` that touches `instat/**/*.vb` or `instat/translations/**`. It posts a comment on the PR with results and fails the check if any strings are missing from EN JSON.

Reproduce a failing CI run locally:

```bash
# Your own PR branch
python scripts/check_translations.py --ci

# A PR you checked out with gh
gh pr checkout <PR-number>
python scripts/check_translations.py --ci --base=origin/master
```

The `--base=origin/master` flag is needed locally because `master` usually exists only as `origin/master`, not a local branch. CI does not need this flag because `fetch-depth: 0` makes `master` available locally.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| CI fails — missing translations | VB strings not in EN JSON | Run `sync_translations.py`; commit JSON |
| CI fails — extractor coverage | New `Set\w+Text()` method >5 times without regex | Add regex to `translation_common.py`; ping @kisinga |
| CI does not run | PR doesn't touch VB or translation files | No action — skipped by design |
| Runtime shows English text | String missing from JSON, so never reached DB | Verify JSON updated; check `master` triggered DB refresh |

---

## For Translators (CrowdIn)

The R-Instat translations are managed through CrowdIn. Translatable strings can be found in:

- `translations/en/r_instat_menus.json` — menus and dialog titles
- `translations/en/r_instat_not_menus.json` — labels and control texts

A guide to using CrowdIn can be found [here](https://docs.google.com/document/d/1Dhx_InG9kyUOA4C9iBL-qTWcsN8sQfQwJ7t4mRJyOp4/edit) and a video demonstration can be found [here](https://drive.google.com/file/d/1yoPdxL_Dj2id7uvCZkNrPPyC8SfMNDoL/view?usp=sharing).

---

[CrowdIn Manager Notes](https://github.com/IDEMSInternational/R-Instat/wiki/Translating-R-Instat)
