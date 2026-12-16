# kakum-hex-case-tool

kakum-hex-case-tool checks checksums and digests for hex case problems and prints a short, stable report you can diff in CI.

kakum-hex-case-tool: compact hash utility for hex case (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hex case
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/kakum-hex-case-tool/releases) and [wiki](https://github.com/fehoz/kakum-hex-case-tool/wiki)

## Install

```sh
npm install github:fehoz/kakum-hex-case-tool
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kakum-hex-case-tool input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file.

## Example report

```
kakum-hex-case-tool: digest 1: ok - hex digests may be upper or lower case for the same value
kakum-hex-case-tool: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
kakum-hex-case-tool: digest 3: warn - truncated digests are common in UIs but weaker
kakum-hex-case-tool: digest 4: warn - the same file hashed in text mode on Windows can differ
kakum-hex-case-tool: digest 5: fix - base64 and base64url encodings differ in two characters and 
kakum-hex-case-tool: digest 6: warn - line-ending conversion changes the hash of a text file
kakum-hex-case-tool: digest 7: ok - hex digests may be upper or lower case for the same value
kakum-hex-case-tool: digest 8: ok - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
