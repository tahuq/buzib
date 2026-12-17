# buzib

buzib exists because xxe diff on XML documents kept going wrong in our scripts.

Xxe diff checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/buzib/releases) and [wiki](https://github.com/tahuq/buzib/wiki)

## Quick start

```sh
npx buzib sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: CDATA sections and escaped text are equivalent after parsing. Example two: an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:tahuq/buzib
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- External entities can read local files if the parser resolves them (XXE).

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] buzib element=1 CDATA sections and escaped text are equivalent after parsing
[OK] buzib element=2 an XML declaration's encoding must match the actual bytes
[WARN] buzib element=3 whitespace between elements may or may not be significant
[OK] buzib element=4 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] buzib element=5 external entities can read local files if the parser resolve
[OK] buzib element=6 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
