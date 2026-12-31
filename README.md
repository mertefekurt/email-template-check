# email-template-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check email-template-check`. This repository is archived.

Lint transactional email templates for unsafe links and missing unsubscribe language.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `insecure-link` | high | Insecure link detected | Use HTTPS links |
| `missing-unsubscribe` | medium | Unsubscribe language missing | Add unsubscribe where required |
| `missing-support` | low | Support contact missing | Add support contact |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/email-template-check.git
cd email-template-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
reset password link http://example.com unsubscribe missing support none
```

```bash
email-template-check examples/sample.txt
```

```text
# email-template-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `insecure-link` in `line:1`: insecure link detected
  - recommendation: use HTTPS links
- **medium** `missing-unsubscribe` in `line:1`: unsubscribe language missing
  - recommendation: add unsubscribe where required
- **low** `missing-support` in `line:1`: support contact missing
  - recommendation: add support contact
```

A record that passes every check looks like this:

```text
reset password link https://example.com unsubscribe included support help@example.com
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/email_template_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
