# lumic

lumic checks TOML files for maxint findings problems and prints a short, stable report you can diff in CI.

lumic - maxint findings for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m lumic sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
lumic [repair] table #1: local date-times carry no offset and are easy to misread as 
lumic [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
lumic [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
lumic [repair] table #4: dotted keys and table headers can define the same table in c
lumic [note] table #5: a table cannot be defined twice, even with the same keys
lumic [repair] table #6: integers are 64-bit, so larger values must be strings
lumic [repair] table #7: local date-times carry no offset and are easy to misread as 
lumic [note] table #8: inline tables cannot span multiple lines in TOML 1.0
lumic [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lumic only handles maxint findings for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
