# qefum-hsl-convert examples

Worked examples for qefum-hsl-convert: each one shows a small input with a hsl convert problem and the exact report it produces.

## Example 1

```
$ qefum-hsl-convert sample1.txt
qefum-hsl-convert: color 1: ok (hsl convert)
```

Exit status: 0.

## Example 2

```
$ qefum-hsl-convert sample2.txt
qefum-hsl-convert: color 2: fix (hsl convert)
```

Exit status: 1.

## Example 3

```
$ qefum-hsl-convert sample3.txt
qefum-hsl-convert: color 3: warn (hsl convert)
```

Exit status: 1.

