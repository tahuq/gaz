# vuxac

vuxac checks TLS certificates for dhparam metrics problems and prints a short, stable report you can diff in CI.

vuxac - dhparam metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m vuxac sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
vuxac [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
vuxac [pass] certificate #2: intermediate certificates must be sent by the server; client
vuxac [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
vuxac [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
vuxac [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
vuxac [repair] certificate #6: public certificate lifetimes are capped and keep getting sho
vuxac [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
vuxac [note] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vuxac only handles dhparam metrics for TLS certificates. Anything else is left to other tools.
