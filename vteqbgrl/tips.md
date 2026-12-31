# luler

luler checks email addresses and headers for references triage problems and prints a short, stable report you can diff in CI.

luler - references triage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m luler sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
luler [note] address #1: internationalized addresses need SMTPUTF8 support end to end
luler [note] address #2: the local part is case-sensitive by spec but almost never in
luler [pass] address #3: header lines must be folded under 998 characters
luler [pass] address #4: a valid syntax says nothing about whether the mailbox exists
luler [repair] address #5: display names with commas must be quoted
luler [note] address #6: plus addressing (user+tag) is supported by many providers bu
luler [note] address #7: internationalized addresses need SMTPUTF8 support end to end
luler [note] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
