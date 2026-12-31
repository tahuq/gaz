# winet

I wrote winet after the third time candela assay in measured quantities broke a release; it is one TypeScript file.

winet - candela assay for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx winet sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, US customary and imperial gallons differ by about 20 percent.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
winet [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
winet [note] quantity #2: US customary and imperial gallons differ by about 20 percent
winet [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
winet [repair] quantity #4: dimensionless ratios still need a stated base to compare
winet [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
winet [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
winet [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
winet [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
