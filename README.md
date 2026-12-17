# hukot-rate-lint

hukot-rate-lint is a small Python tool for rate lint on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

hukot-rate-lint: compact http utility for rate lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rate lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/hukot-rate-lint/releases) and [wiki](https://github.com/fehoz/hukot-rate-lint/wiki)

## Why

The tool exists because a 304 response carries no body, so validators matter. A related trap is that Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/hukot-rate-lint
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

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

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
hukot-rate-lint: request 1: fix - a 304 response carries no body, so validators matter
hukot-rate-lint: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
hukot-rate-lint: request 3: fix - header names are case-insensitive but some proxies still man
hukot-rate-lint: request 4: ok - a CORS preflight is only sent for non-simple methods or head
hukot-rate-lint: request 5: ok - redirects drop or keep the method depending on the status co
hukot-rate-lint: request 6: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
hukot-rate-lint: request 7: ok - a 304 response carries no body, so validators matter
hukot-rate-lint: request 8: warn - Vary: Origin is needed when the allowed origin depends on th
hukot-rate-lint: request 9: fix - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
