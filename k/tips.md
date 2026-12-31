# zehod

zehod exists because driver sample on Dockerfiles kept going wrong in our scripts.

zehod - driver sample for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m zehod sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
zehod [note] instruction #1: a .dockerignore file controls what reaches the build context
zehod [note] instruction #2: the latest tag is mutable and breaks reproducible builds
zehod [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
zehod [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
zehod [repair] instruction #5: build arguments declared before FROM are only visible to FRO
zehod [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
zehod [repair] instruction #7: a .dockerignore file controls what reaches the build context
zehod [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zehod only handles driver sample for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
