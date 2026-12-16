# kakum-hex-case-tool design notes

These design notes explain why kakum-hex-case-tool keeps its hex case report sorted, small and free of runtime dependencies.

Scope: hex case for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Line-ending conversion changes the hash of a text file, so the parser treats that case explicitly.
