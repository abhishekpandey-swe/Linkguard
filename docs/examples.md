# Common usage examples

This guide shows practical ways to run Linkguard in documentation repositories and CI. It uses the current CLI and composite Action inputs.

## 1. GitHub Actions for a documentation repository

Run Linkguard on pushes and pull requests. The example treats permanent redirects as failures and also fails when the configured path contains no Markdown files.

Create `.github/workflows/linkguard.yml`:

```yaml
name: Check documentation links

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  linkguard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: Check documentation links
        uses: Aws-Abdulsattar/Linkguard@v0.4.0
        with:
          path: .
          strict-redirects: "true"
          fail-on-empty: "true"
```

Pin the Action to a full commit SHA in production workflows, and update that SHA deliberately when upgrading. The version tag above is easier to read in an introductory example.

`strict-redirects` makes permanent HTTP redirects (301/308) fail the job. `fail-on-empty` prevents a typo or wrong path from silently passing when no Markdown files were scanned.

## 2. Scan only the documentation directory in a monorepo

A monorepo may contain multiple applications, each with its own documentation. Set the Action's `path` input to the directory you want Linkguard to scan:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- name: Check docs links
  uses: Aws-Abdulsattar/Linkguard@v0.4.0
  with:
    path: packages/product-a/docs
    strict-redirects: "true"
    fail-on-empty: "true"
```

The equivalent local command is:

```bash
uvx linkguard-cli packages/product-a/docs --strict-redirects --fail-on-empty
```

Use a path relative to the repository working directory. Linkguard recursively searches the selected directory for `.md` and `.markdown` files.

## 3. Run Linkguard with pre-commit

The repository provides a pre-commit hook. Add this to your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/Aws-Abdulsattar/Linkguard
    rev: v0.4.0
    hooks:
      - id: linkguard
```

Install and run the hook:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

The bundled hook runs Linkguard in internal-only mode against the repository. That checks local file targets and heading anchors without making HTTP requests. For external URLs and redirect checks, run the CLI separately or configure a CI workflow.

## 4. Ignore generated files and localhost URLs

Use `--ignore-url` with a regular expression. A match against either a link target or its source Markdown file path causes that link to be skipped.

For example, ignore localhost URLs and links found in generated documentation:

```bash
linkguard docs/ --ignore-url 'localhost|127\.0\.0\.1' --ignore-url '^docs/generated/'
```

The first expression matches targets containing `localhost` or `127.0.0.1`. The second matches source paths beginning with `docs/generated/`. Patterns are regular expressions, not shell globs.

The same setting is available in the GitHub Action:

```yaml
- uses: Aws-Abdulsattar/Linkguard@v0.4.0
  with:
    path: docs/
    ignore-url: 'localhost|127\.0\.0\.1|docs/generated/'
```

Quote patterns in YAML and shell commands so the shell or YAML parser does not reinterpret special characters.

## 5. Configure defaults in pyproject.toml

Linkguard reads defaults from the nearest `pyproject.toml` at or above the scanned path. Add a `[tool.linkguard]` table:

```toml
[tool.linkguard]
internal_only = false
strict_redirects = true
fail_on_empty = true
timeout = 10.0
ignore_urls = [
  "localhost",
  "127\\.0\\.0\\.1",
  "^docs/generated/",
]
```

Then run:

```bash
linkguard docs/
```

Command-line flags can enable boolean checks in addition to configured defaults. CLI `--ignore-url` patterns are combined with `ignore_urls` from the configuration. The `--timeout` option overrides the configured timeout.

## 6. Fix permanent redirects after a GitHub rename

A GitHub username or repository rename can leave old links working through a permanent redirect. Linkguard reports permanent redirects so you can update the Markdown source to the destination.

First inspect redirects without modifying files:

```bash
linkguard docs/
```

Then apply the redirect destinations to the Markdown files:

```bash
linkguard docs/ --fix-redirects
```

Review the resulting diff before committing:

```bash
git diff -- docs/
```

Only links for which Linkguard identified a permanent redirect with a different final URL are rewritten. Review the changes before committing; the command edits files in place.

## 7. Consume JSON output in a script

Use `--json` when another tool needs structured results. The JSON document includes the number of scanned files, any empty-scan warning, the number of fixed redirects, and per-link result details.

Example script using Python's standard library (save it as `scripts/check_links.py`):

```python
import json
import subprocess
import sys

completed = subprocess.run(
    [
        "linkguard",
        "docs/",
        "--json",
        "--strict-redirects",
        "--fail-on-empty",
    ],
    capture_output=True,
    text=True,
    check=False,
)

report = json.loads(completed.stdout)

print(f"Scanned {report['files_scanned']} Markdown file(s)")
if report["warning"]:
    print(report["warning"])

for result in report["results"]:
    if result["status"] == "broken":
        print(f"{result['file']}:{result['line']}: {result['target']}")

if completed.stderr:
    print(completed.stderr, file=sys.stderr, end="")

# Preserve Linkguard's exit status for the calling script or CI job.
raise SystemExit(completed.returncode)
```

Run it after installing Linkguard:

```bash
python scripts/check_links.py
```

The script preserves Linkguard's exit code: `0` for a passing scan, `1` for broken links, strict-mode permanent redirects, or an empty scan, and `2` for usage or configuration errors.

---

For all available flags and exit-code details, see the [README](../README.md). For development setup and the full project checks, see [CONTRIBUTING.md](../CONTRIBUTING.md).
