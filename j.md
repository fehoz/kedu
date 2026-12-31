# pubur

pubur checks dates and durations for rfc2822 lineage problems and prints a short, stable report you can diff in CI.

pubur - rfc2822 lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pubur sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, leap seconds exist in UTC but most systems ignore them.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
pubur [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
pubur [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
pubur [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
pubur [pass] timestamp #4: the IANA time zone database changes several times a year
pubur [repair] timestamp #5: adding a month to January 31 has no single right answer
pubur [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
pubur [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
pubur [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
pubur [note] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
