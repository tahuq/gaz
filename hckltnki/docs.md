# botur

I wrote botur after the third time platform baseline in Dockerfiles broke a release; it is one Python file.

botur - platform baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m botur sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
botur [pass] instruction #1: a .dockerignore file controls what reaches the build context
botur [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
botur [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
botur [note] instruction #4: build arguments declared before FROM are only visible to FRO
botur [note] instruction #5: the latest tag is mutable and breaks reproducible builds
botur [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
botur [repair] instruction #7: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

botur only handles platform baseline for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
