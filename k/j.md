# cuwot

I wrote cuwot after the third time micro sanity in measured quantities broke a release; it is one TypeScript file.

cuwot - micro sanity for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cuwot sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
cuwot [note] quantity #1: dimensionless ratios still need a stated base to compare
cuwot [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
cuwot [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
cuwot [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
cuwot [note] quantity #5: the abbreviation m can mean metre or minute depending on con
cuwot [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
cuwot [pass] quantity #7: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
