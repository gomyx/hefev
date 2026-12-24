# hefev

A tiny Python checker: posix convert for locale identifiers, readable in one sitting.

Posix convert checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

BCP 47 tags use hyphens while POSIX locales use underscores. That alone justifies a check. Add the fact that fallback chains decide what a user sees when a translation is missing.

## Quick start

```sh
python -m hefev sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/gomyx/hefev
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] hefev locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] hefev locale=2 fallback chains decide what a user sees when a translation i
[WARN] hefev locale=3 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] hefev locale=4 sorting order depends on locale, not on code point order
[WARN] hefev locale=5 plural rules vary: some languages have six plural forms
[FIXABLE] hefev locale=6 number formatting swaps comma and period between locales
[WARN] hefev locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] hefev locale=8 fallback chains decide what a user sees when a translation i
[FIXABLE] hefev locale=9 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- No release yet.
