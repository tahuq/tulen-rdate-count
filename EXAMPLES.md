# tulen-rdate-count examples

Worked examples for tulen-rdate-count: each one shows a small input with a rdate count problem and the exact report it produces.

## Example 1

```
$ tulen-rdate-count sample1.txt
tulen-rdate-count: event 1: warn (rdate count)
```

Exit status: 1.

## Example 2

```
$ tulen-rdate-count sample2.txt
tulen-rdate-count: event 2: fix (rdate count)
```

Exit status: 1.

## Example 3

```
$ tulen-rdate-count sample3.txt
tulen-rdate-count: event 3: ok (rdate count)
```

Exit status: 0.

