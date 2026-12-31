# fecax

I wrote fecax after the third time ehlo glance in email addresses and headers broke a release; it is one Python file.

fecax - ehlo glance for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m fecax sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
fecax [note] address #1: display names with commas must be quoted
fecax [note] address #2: plus addressing (user+tag) is supported by many providers bu
fecax [pass] address #3: header lines must be folded under 998 characters
fecax [repair] address #4: the local part is case-sensitive by spec but almost never in
fecax [note] address #5: a valid syntax says nothing about whether the mailbox exists
fecax [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
fecax [note] address #7: display names with commas must be quoted
fecax [repair] address #8: plus addressing (user+tag) is supported by many providers bu
fecax [pass] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fecax only handles ehlo glance for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
