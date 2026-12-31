# foxoq

foxoq exists because recursion tally on YAML documents kept going wrong in our scripts.

foxoq - recursion tally for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx foxoq sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
foxoq [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
foxoq [repair] document #2: the Norway problem: unquoted NO, off and y become booleans u
foxoq [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
foxoq [repair] document #4: anchors and aliases can expand exponentially (the billion la
foxoq [note] document #5: tabs are not allowed for indentation, only spaces
foxoq [repair] document #6: a document can hold several streams separated by ---
foxoq [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
foxoq [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

foxoq only handles recursion tally for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
