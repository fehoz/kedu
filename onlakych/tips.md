# nuxoj

I wrote nuxoj after the third time tzname lineage in dates and durations broke a release; it is one TypeScript file.

nuxoj - tzname lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, the IANA time zone database changes several times a year.

## Running it

```sh
npx nuxoj sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
nuxoj [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
nuxoj [repair] timestamp #2: the IANA time zone database changes several times a year
nuxoj [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
nuxoj [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
nuxoj [pass] timestamp #5: adding a month to January 31 has no single right answer
nuxoj [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
nuxoj [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nuxoj only handles tzname lineage for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
