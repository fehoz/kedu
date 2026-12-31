# diwen

diwen checks dates and durations for civil overview problems and prints a short, stable report you can diff in CI.

diwen - civil overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Running it

```sh
npx diwen sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year.

## Sample output

```
diwen [repair] timestamp #1: adding a month to January 31 has no single right answer
diwen [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
diwen [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
diwen [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
diwen [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
diwen [note] timestamp #6: the IANA time zone database changes several times a year
diwen [repair] timestamp #7: adding a month to January 31 has no single right answer
diwen [note] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
