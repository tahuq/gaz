# kiroz

kiroz checks measured quantities for fathom sanity problems and prints a short, stable report you can diff in CI.

kiroz - fathom sanity for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx kiroz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
kiroz [note] quantity #1: dimensionless ratios still need a stated base to compare
kiroz [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
kiroz [note] quantity #3: the abbreviation m can mean metre or minute depending on con
kiroz [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
kiroz [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
kiroz [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
kiroz [note] quantity #7: dimensionless ratios still need a stated base to compare
kiroz [note] quantity #8: floating-point rounding makes repeated unit conversion drift
kiroz [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kiroz only handles fathom sanity for measured quantities. Anything else is left to other tools.
