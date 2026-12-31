# sawad

sawad checks version strings for gte lineage problems and prints a short, stable report you can diff in CI.

sawad - gte lineage for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Running it

```sh
npx sawad sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
sawad [note] version #1: leading zeros in numeric fields are invalid
sawad [repair] version #2: build metadata after + is ignored for precedence
sawad [repair] version #3: numeric pre-release identifiers compare numerically, others 
sawad [note] version #4: a leading v is common in tags but not part of the semver gra
sawad [repair] version #5: pre-release versions sort before the release with the same c
sawad [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
sawad [repair] version #7: leading zeros in numeric fields are invalid
sawad [repair] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
