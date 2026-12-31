# jerup

jerup exists because colormix sample on color values kept going wrong in our scripts.

jerup - colormix sample for color values, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m jerup sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
jerup [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
jerup [repair] color #2: alpha may be written as 0-1 or as a percentage
jerup [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
jerup [pass] color #4: hex colors come in 3, 4, 6 and 8 digit forms
jerup [pass] color #5: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jerup only handles colormix sample for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
