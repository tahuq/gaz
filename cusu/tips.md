# potec

I wrote potec after the third time mount assay in Dockerfiles broke a release; it is one Python file.

potec - mount assay for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Running it

```sh
python -m potec sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
potec [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
potec [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
potec [repair] instruction #3: a .dockerignore file controls what reaches the build context
potec [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
potec [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
potec [repair] instruction #6: build arguments declared before FROM are only visible to FRO
potec [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
potec [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
potec [pass] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
