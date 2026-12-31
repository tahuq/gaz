# bosol

I wrote bosol after the third time booking tally in dates and durations broke a release; it is one TypeScript file.

bosol - booking tally for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bosol sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, the IANA time zone database changes several times a year.

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
bosol [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
bosol [pass] timestamp #2: the IANA time zone database changes several times a year
bosol [repair] timestamp #3: adding a month to January 31 has no single right answer
bosol [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
bosol [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
bosol [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bosol only handles booking tally for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
