# pozuj examples

Worked examples for pozuj: each one shows a small input with a round fix problem and the exact report it produces.

## Example 1

```
$ pozuj sample1.txt
pozuj: quantity 1: ok (round fix)
```

Exit status: 0.

## Example 2

```
$ pozuj sample2.txt
pozuj: quantity 2: warn (round fix)
```

Exit status: 1.

## Example 3

```
$ pozuj sample3.txt
pozuj: quantity 3: fix (round fix)
```

Exit status: 1.

