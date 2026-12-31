# pitew

pitew exists because gmt roster on dates and durations kept going wrong in our scripts.

pitew - gmt roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx pitew sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
pitew [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
pitew [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
pitew [repair] timestamp #3: adding a month to January 31 has no single right answer
pitew [note] timestamp #4: the IANA time zone database changes several times a year
pitew [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
pitew [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
pitew [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
pitew [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pitew only handles gmt roster for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
