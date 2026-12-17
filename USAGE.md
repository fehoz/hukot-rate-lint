# Using hukot-rate-lint

This usage guide shows how to run hukot-rate-lint on HTTP exchanges, from a one-off rate lint check to a step in a CI job.

```sh
python -m hukot-rate-lint input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |
