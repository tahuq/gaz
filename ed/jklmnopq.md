# koqik

I wrote koqik after the third time hsv rating in color values broke a release; it is one Python file.

koqik - hsv rating for color values, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m koqik sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
koqik [note] color #1: named CSS colors differ slightly from X11 names with the sam
koqik [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
koqik [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
koqik [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
koqik [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
koqik [repair] color #6: alpha may be written as 0-1 or as a percentage
koqik [note] color #7: named CSS colors differ slightly from X11 names with the sam
koqik [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
koqik [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

koqik only handles hsv rating for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
