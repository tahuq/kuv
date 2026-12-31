# kuv

kuv is a Python utility that inspects geographic coordinates for tin layout issues and returns a precise exit code.

kuv - tin layout for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/kuv/releases) and [wiki](https://github.com/tahuq/kuv/wiki)

## Running it

```sh
python -m kuv sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/tahuq/kuv
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
kuv [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
kuv [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
kuv [pass] point #3: WGS84 and web mercator coordinates look alike but are not in
kuv [pass] point #4: polygons that cross the antimeridian need special handling
kuv [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
kuv [pass] point #6: ring winding order matters in GeoJSON RFC 7946
kuv [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
kuv [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
