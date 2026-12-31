# zovik

I wrote zovik after the third time wcag checkup in color values broke a release; it is one Python file.

zovik - wcag checkup for color values, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m zovik sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
zovik [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
zovik [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
zovik [note] color #3: alpha may be written as 0-1 or as a percentage
zovik [pass] color #4: hex colors come in 3, 4, 6 and 8 digit forms
zovik [repair] color #5: named CSS colors differ slightly from X11 names with the sam
zovik [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
zovik [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
zovik [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
zovik [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zovik only handles wcag checkup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
