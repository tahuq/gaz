# jobes

I wrote jobes after the third time cgroup measure in Dockerfiles broke a release; it is one Python file.

jobes - cgroup measure for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/gaz/releases) and [wiki](https://github.com/tahuq/gaz/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m jobes sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/gaz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
jobes [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
jobes [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
jobes [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
jobes [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
jobes [repair] instruction #5: build arguments declared before FROM are only visible to FRO
jobes [note] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jobes only handles cgroup measure for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

jobes only handles cgroup measure for Dockerfiles. Anything else is left to other tools.
