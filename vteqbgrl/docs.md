# pezim

pezim checks YAML documents for parent coverage problems and prints a short, stable report you can diff in CI.

pezim - parent coverage for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. A document can hold several streams separated by ---. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx pezim sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:tahuq/gaz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
pezim [pass] document #1: a document can hold several streams separated by ---
pezim [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pezim [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
pezim [repair] document #4: anchors and aliases can expand exponentially (the billion la
pezim [pass] document #5: tabs are not allowed for indentation, only spaces
pezim [note] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
pezim [note] document #7: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pezim only handles parent coverage for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
