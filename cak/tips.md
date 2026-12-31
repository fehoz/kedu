# woxil

woxil is a Python utility that inspects color values for clipping glance issues and returns a precise exit code.

woxil - clipping glance for color values, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m woxil sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
woxil [repair] color #1: named CSS colors differ slightly from X11 names with the sam
woxil [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
woxil [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
woxil [note] color #4: alpha may be written as 0-1 or as a percentage
woxil [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
woxil [repair] color #6: sRGB values are gamma-encoded, so averaging them darkens the
woxil [note] color #7: named CSS colors differ slightly from X11 names with the sam
woxil [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
woxil [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

woxil only handles clipping glance for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
