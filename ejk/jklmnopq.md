# wuqep

I wrote wuqep after the third time tolerance rollup in geographic coordinates broke a release; it is one Python file.

wuqep - tolerance rollup for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Running it

```sh
python -m wuqep sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
wuqep [note] point #1: polygons that cross the antimeridian need special handling
wuqep [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
wuqep [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
wuqep [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
wuqep [note] point #5: degrees-minutes-seconds strings use several symbol conventio
wuqep [pass] point #6: ring winding order matters in GeoJSON RFC 7946
wuqep [repair] point #7: polygons that cross the antimeridian need special handling
wuqep [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
wuqep [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
