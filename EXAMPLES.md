# kakum-hex-case-tool examples

Worked examples for kakum-hex-case-tool: each one shows a small input with a hex case problem and the exact report it produces.

## Example 1

```
$ kakum-hex-case-tool sample1.txt
kakum-hex-case-tool: digest 1: fix (hex case)
```

Exit status: 1.

## Example 2

```
$ kakum-hex-case-tool sample2.txt
kakum-hex-case-tool: digest 2: warn (hex case)
```

Exit status: 1.

## Example 3

```
$ kakum-hex-case-tool sample3.txt
kakum-hex-case-tool: digest 3: ok (hex case)
```

Exit status: 0.

