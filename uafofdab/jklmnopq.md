# nages

nages exists because majorbump sample on version strings kept going wrong in our scripts.

nages - majorbump sample for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nages sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, pre-release versions sort before the release with the same core version.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence.

## Sample output

```
nages [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
nages [pass] version #2: pre-release versions sort before the release with the same c
nages [note] version #3: numeric pre-release identifiers compare numerically, others 
nages [repair] version #4: a leading v is common in tags but not part of the semver gra
nages [pass] version #5: leading zeros in numeric fields are invalid
nages [repair] version #6: build metadata after + is ignored for precedence
nages [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
nages [repair] version #8: pre-release versions sort before the release with the same c
nages [repair] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
