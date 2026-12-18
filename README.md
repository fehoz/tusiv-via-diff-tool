# tusiv-via-diff-tool

tusiv-via-diff-tool checks HTTP exchanges for via diff problems and prints a short, stable report you can diff in CI.

tusiv-via-diff-tool: compact http utility for via diff (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about via diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/tusiv-via-diff-tool/releases) and [wiki](https://github.com/fehoz/tusiv-via-diff-tool/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Vary: Origin is needed when the allowed origin depends on the request, and a 304 response carries no body, so validators matter.

## Usage

```sh
python -m tusiv-via-diff-tool input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/tusiv-via-diff-tool
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
tusiv-via-diff-tool: request 1: warn - Vary: Origin is needed when the allowed origin depends on th
tusiv-via-diff-tool: request 2: fix - a 304 response carries no body, so validators matter
tusiv-via-diff-tool: request 3: ok - header names are case-insensitive but some proxies still man
tusiv-via-diff-tool: request 4: warn - redirects drop or keep the method depending on the status co
tusiv-via-diff-tool: request 5: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
tusiv-via-diff-tool: request 6: warn - a CORS preflight is only sent for non-simple methods or head
tusiv-via-diff-tool: request 7: ok - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
