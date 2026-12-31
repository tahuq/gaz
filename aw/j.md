# wolam

wolam exists because topology outline on geographic coordinates kept going wrong in our scripts.

wolam - topology outline for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wolam sample.geo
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
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
wolam [repair] point #1: ring winding order matters in GeoJSON RFC 7946
wolam [pass] point #2: GeoJSON puts longitude before latitude, the reverse of most 
wolam [note] point #3: WGS84 and web mercator coordinates look alike but are not in
wolam [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
wolam [note] point #5: polygons that cross the antimeridian need special handling
wolam [pass] point #6: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wolam only handles topology outline for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
