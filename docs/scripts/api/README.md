# AXCL API Doc Generator SOP

This directory contains the Python entrypoint and configuration for generating AXCL API Markdown documents from Doxygen XML.

## 1. Environment Setup

Before running the generator, prepare the following dependencies:

- Linux environment. The current design target is Ubuntu 22.04.
- Python 3.10 or later.
- Doxygen 1.9 or later.
- A C compiler such as `gcc` or `cc`. It is required for the error-code probe step.

If Python 3, Doxygen, or the C compiler are not installed, install them first:

```bash
sudo apt update
sudo apt install -y python3 python3-pip doxygen build-essential
```

Then verify the tools:

```bash
python3 --version
doxygen --version
cc --version
```

## 2. How To Run The Python Generator

Main entry:

```bash
python3 docs/scripts/api/api_docgen.py
```

What this command does:

- Creates required output directories automatically.
- Runs Doxygen to generate XML into `docs/build/api/doxygen/xml`.
- Parses XML and generates Markdown.
- Builds error-code probe outputs.
- Writes reports into the report directory.

Common modes:

```bash
python3 docs/scripts/api/api_docgen.py --skip-doxygen
python3 docs/scripts/api/api_docgen.py --validate-only
```

Usage notes:

- Use `--skip-doxygen` only when `docs/build/api/doxygen/xml` already exists and is valid.
- Use `--validate-only` only when generated Markdown and Doxygen XML already exist.
- If the XML directory is missing or empty, the script fails fast and asks you to run without `--skip-doxygen` first.

Generated Markdown paths:

- API index: `docs/source/en/develop/c/index.md`
- API pages: `docs/source/en/develop/c/*_api.md`
- Reference pages: `docs/source/en/develop/c/reference/*.md`

## 3. Config SOP

Configuration directory:

- `docs/scripts/api/config`

Current config file:

- `docs/scripts/api/config/blacklist.yaml`

Current behavior:

- The generator supports group-level blacklist control for functions and reference symbols.
- Functions and reference symbols with an explicit `@ingroup` for a blacklisted group are excluded from generated Markdown.
- Reference symbols without any `@ingroup` remain in the generated reference pages.
- The default config contains `mockApi`.

Config example:

```yaml
version: 1
groups:
  - id: mockApi
    reason: Mock APIs are not part of public reference documentation.
```

How to edit config:

- Add a new item under `groups` to exclude another Doxygen group id.
- Keep `id` aligned with the actual `@defgroup` group id in headers.
- Keep `reason` human-readable. It is written into the report.

## 4. Report Paths And Meanings

Report root:

- `docs/build/api/report`

Main summary:

- `docs/build/api/report/summary.md`

Detailed reports:

- `excluded_by_config.tsv`: functions and reference symbols filtered out by blacklist config.
- `undefined_defgroup.tsv`: symbols that reference an undefined `@ingroup`.
- `orphaned_symbol.tsv`: public functions that were not assigned to any generated API group.
- `unsupported_symbol_kind.tsv`: top-level symbol kinds currently skipped by the renderer.
- `unsupported_tag.tsv`: unsupported Doxygen tags such as `@pre`, `@post`, or `@example`.
- `broken_link.tsv`: unresolved `@ref` targets or invalid rendered Markdown links.
- `markdown_check.tsv`: generated Markdown structure issues.

Error probe outputs:

- Directory: `docs/build/api/error_probe`
- Typical files include the probe source, host output, device output, and merged TSV results.

## 5. Recommended Daily SOP

1. Activate the Python environment.
2. Check or update `docs/scripts/api/config/blacklist.yaml` if blacklist scope changed.
3. Run `python3 docs/scripts/api/api_docgen.py`. It exits non-zero when any report contains ERROR records.
4. Inspect `docs/build/api/report/summary.md` first.
5. If summary is not clean, open the corresponding TSV report and fix either the source comments or the generator logic.
6. Review generated Markdown under `docs/source/en/develop/c`.
7. Translate the regenerated English pages into the matching Chinese pages under `docs/source/zh/develop/` and commit them together with the source changes.

Maintenance rules (doc-code consistency, comment style, error-code wording, examples, terminology, Chinese/English consistency) are defined in `kwmex/wf/rule/axcl-doc-rule.md`.

## 6. Troubleshooting

- If `--skip-doxygen` fails, regenerate XML first with the full command.
- If the error probe fails, check whether `cc` or `gcc` is installed and available in `PATH`.
- If API pages are missing, first inspect `docs/build/api/doxygen/xml` and then `docs/build/api/report/orphaned_symbol.tsv` and `docs/build/api/report/excluded_by_config.tsv`.

## Python API mode

The same entry point also generates Python API Markdown directly from the current
public bindings and docstrings, without Doxygen or Sphinx autodoc:

```bash
python3 docs/scripts/api/api_docgen.py --language python
python3 docs/scripts/api/api_docgen.py --language python --validate-only
```

The default mode remains C. Python output is written to
`docs/source/en/develop/python/reference/`; coverage and source documentation issues
are recorded in `docs/build/api/python/summary.json`. English pages retain source
descriptions. Chinese Markdown under `docs/source/zh/develop/python/reference/` is
maintained separately, like the Chinese C/C++ documentation, and is never overwritten
or deleted by this generator. Both languages cover public functions, not standalone constants or ctypes types.
`.. note::` directives are extracted into the Note section as MyST admonitions, preserving paragraphs and lists.

Actual Python signatures supply parameter types and defaults; docstrings supply
descriptions, return items and examples. Python calls appear before C++ prototypes.
Missing or truncated descriptions and
C-pointer wording are reported for review, not silently repaired.

From `docs/`, `make python-api` updates English Python pages and `make html` updates
English C and Python pages before building both languages as HTML. Update source
docstrings to regenerate English pages, then translate the matching Chinese Markdown and
commit it together with the docstring changes (see `kwmex/wf/rule/axcl-doc-rule.md`).
`--validate-only` checks the English generated pages against the current source.
Only obsolete English pages carrying the
Python generator marker are removed. Hand-written pages are never overwritten.
