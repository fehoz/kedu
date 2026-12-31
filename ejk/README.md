# zabaj

zabaj checks geographic coordinates for lambert roster problems and prints a short, stable report you can diff in CI.

zabaj - lambert roster for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/kedu/releases) and [wiki](https://github.com/fehoz/kedu/wiki)

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m zabaj sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/fehoz/kedu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
zabaj [repair] point #1: ring winding order matters in GeoJSON RFC 7946
zabaj [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
zabaj [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
zabaj [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
zabaj [note] point #5: polygons that cross the antimeridian need special handling
zabaj [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
zabaj [repair] point #7: ring winding order matters in GeoJSON RFC 7946
zabaj [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
zabaj [repair] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zabaj only handles lambert roster for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
