# qepag

A tiny TypeScript checker: cdata scan for XML documents, readable in one sitting.

Cdata scan checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cdata scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qepag/releases) and [wiki](https://github.com/tahuq/qepag/wiki)

## Setup

```sh
npm install github:tahuq/qepag
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qepag sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |

## The problem

Edge cases drive this project. Example one: an XML declaration's encoding must match the actual bytes. Example two: namespace prefixes are arbitrary; only the URI identifies the namespace.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] qepag element=1 an XML declaration's encoding must match the actual bytes
[WARN] qepag element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] qepag element=3 external entities can read local files if the parser resolve
[FIXABLE] qepag element=4 CDATA sections and escaped text are equivalent after parsing
[OK] qepag element=5 whitespace between elements may or may not be significant
[OK] qepag element=6 attribute order is not significant, so canonical form needs 
[FIXABLE] qepag element=7 an XML declaration's encoding must match the actual bytes
[OK] qepag element=8 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
