# cupap

I wrote cupap after the third time meter sanity in measured quantities broke a release; it is one TypeScript file.

cupap - meter sanity for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cupap sample.units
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
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
cupap [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
cupap [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
cupap [repair] quantity #3: dimensionless ratios still need a stated base to compare
cupap [note] quantity #4: US customary and imperial gallons differ by about 20 percent
cupap [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
cupap [note] quantity #6: floating-point rounding makes repeated unit conversion drift
cupap [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
cupap [pass] quantity #8: the abbreviation m can mean metre or minute depending on con
cupap [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
