# nupom

nupom checks geographic coordinates for multipoint sweep problems and prints a short, stable report you can diff in CI.

nupom - multipoint sweep for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nupom sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
nupom [note] point #1: ring winding order matters in GeoJSON RFC 7946
nupom [note] point #2: degrees-minutes-seconds strings use several symbol conventio
nupom [pass] point #3: polygons that cross the antimeridian need special handling
nupom [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nupom only handles multipoint sweep for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
