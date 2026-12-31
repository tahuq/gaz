# rurun

rurun exists because furlong rating on measured quantities kept going wrong in our scripts.

rurun - furlong rating for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx rurun sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
rurun [note] quantity #1: US customary and imperial gallons differ by about 20 percent
rurun [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
rurun [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
rurun [pass] quantity #4: dimensionless ratios still need a stated base to compare
rurun [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
rurun [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
rurun [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rurun only handles furlong rating for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

rurun only handles furlong rating for measured quantities. Anything else is left to other tools.
