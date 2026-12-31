# fuwug

I wrote fuwug after the third time padding lineage in TLS certificates broke a release; it is one Python file.

fuwug - padding lineage for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m fuwug sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
fuwug [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
fuwug [repair] certificate #2: intermediate certificates must be sent by the server; client
fuwug [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
fuwug [note] certificate #4: public certificate lifetimes are capped and keep getting sho
fuwug [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
fuwug [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
fuwug [note] certificate #7: PEM bundles can hold certificates in any order, but servers 
fuwug [pass] certificate #8: intermediate certificates must be sent by the server; client
fuwug [note] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
