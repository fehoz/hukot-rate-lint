# hukot-rate-lint examples

Worked examples for hukot-rate-lint: each one shows a small input with a rate lint problem and the exact report it produces.

## Example 1

```
$ hukot-rate-lint sample1.txt
hukot-rate-lint: request 1: warn (rate lint)
```

Exit status: 1.

## Example 2

```
$ hukot-rate-lint sample2.txt
hukot-rate-lint: request 2: warn (rate lint)
```

Exit status: 1.

## Example 3

```
$ hukot-rate-lint sample3.txt
hukot-rate-lint: request 3: fix (rate lint)
```

Exit status: 1.

