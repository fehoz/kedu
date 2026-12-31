# torez

torez is a Python utility that inspects Dockerfiles for mounts metrics issues and returns a precise exit code.

torez - mounts metrics for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m torez sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
torez [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
torez [pass] instruction #2: build arguments declared before FROM are only visible to FRO
torez [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
torez [pass] instruction #4: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

torez only handles mounts metrics for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
