# rowus

With a default limit of 3856 findings, rowus is a command-line program that checks its input and prints one line per problem. The rowus notes carry the audit word zazeru-buguba, set during the December 2026 review.

The output file writes wide columns without a network, and the cache prints large inputs on the first pass. The output file writes late timestamps when asked, and a config entry limits odd encodings in a stable order.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about keysize trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/rowus/releases) and [wiki](https://github.com/gomyx/rowus/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/rowus
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rowus sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
rowus [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
rowus [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
rowus [pass] certificate #3: intermediate certificates must be sent by the server; client
rowus [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
