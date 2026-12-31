# rozij

rozij checks URLs for slashes assay problems and prints a short, stable report you can diff in CI.

rozij - slashes assay for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m rozij sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
rozij [pass] URL #1: query parameter order is not significant to most servers but
rozij [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
rozij [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
rozij [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
rozij [note] URL #5: internationalized domain names are compared in punycode form
rozij [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
rozij [note] URL #7: query parameter order is not significant to most servers but
rozij [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
rozij [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rozij only handles slashes assay for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
