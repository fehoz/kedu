# mopos

mopos exists because iccprofile measure on color values kept going wrong in our scripts.

mopos - iccprofile measure for color values, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m mopos sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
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
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
mopos [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
mopos [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
mopos [repair] color #3: named CSS colors differ slightly from X11 names with the sam
mopos [pass] color #4: alpha may be written as 0-1 or as a percentage
mopos [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
mopos [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
mopos [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
mopos [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mopos only handles iccprofile measure for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

mopos only handles iccprofile measure for color values. Anything else is left to other tools.
