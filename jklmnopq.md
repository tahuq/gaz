# visic

visic checks YAML documents for nodes sanity problems and prints a short, stable report you can diff in CI.

visic - nodes sanity for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Running it

```sh
npx visic sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, while a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces.

## Sample output

```
visic [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
visic [repair] document #2: a document can hold several streams separated by ---
visic [pass] document #3: anchors and aliases can expand exponentially (the billion la
visic [note] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
visic [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
visic [pass] document #6: tabs are not allowed for indentation, only spaces
visic [repair] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
visic [repair] document #8: a document can hold several streams separated by ---
visic [pass] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
