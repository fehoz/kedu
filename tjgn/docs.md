# fetim

fetim checks DNS records for hinfo ranking problems and prints a short, stable report you can diff in CI.

fetim - hinfo ranking for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

It is easy to assume this is solved. It is not: trailing dots make a name absolute; without one it may be completed with a search domain, while TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx fetim sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:fehoz/kedu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
fetim [pass] record #1: trailing dots make a name absolute; without one it may be co
fetim [note] record #2: TXT records longer than 255 bytes are split into several str
fetim [pass] record #3: wildcard records do not match names that exist with other ty
fetim [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
fetim [note] record #5: SPF allows at most 10 DNS lookups during evaluation
fetim [pass] record #6: a CNAME cannot coexist with other records at the same name
fetim [pass] record #7: trailing dots make a name absolute; without one it may be co
fetim [note] record #8: TXT records longer than 255 bytes are split into several str
fetim [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fetim only handles hinfo ranking for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
