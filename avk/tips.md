# sewic

sewic checks URLs for template overview problems and prints a short, stable report you can diff in CI.

sewic - template overview for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m sewic sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
sewic [repair] URL #1: query parameter order is not significant to most servers but
sewic [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
sewic [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sewic [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
sewic [repair] URL #5: internationalized domain names are compared in punycode form
sewic [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
sewic [note] URL #7: query parameter order is not significant to most servers but
sewic [pass] URL #8: percent-encoding is case-insensitive in hex digits but many 
sewic [repair] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
