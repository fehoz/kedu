# bajap

bajap is a Python utility that inspects color values for tint roster issues and returns a precise exit code.

bajap - tint roster for color values, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bajap sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
bajap [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
bajap [note] color #2: named CSS colors differ slightly from X11 names with the sam
bajap [repair] color #3: alpha may be written as 0-1 or as a percentage
bajap [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
bajap [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
bajap [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
bajap [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
bajap [pass] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bajap only handles tint roster for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
