# ququt

ququt checks network identifiers for mtu fix problems and prints a short, stable report you can diff in CI.

ququt: compact net utility for mtu fix (python)


## Links

- [Releases](https://github.com/fehoz/ququt/releases) and [wiki](https://github.com/fehoz/ququt/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: IPv6 addresses have several valid textual forms for the same value, and zone identifiers such as %eth0 are part of link-local IPv6 text.

## Usage

```sh
python -m ququt input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/ququt
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
ququt: record 1: ok - IPv6 addresses have several valid textual forms for the same
ququt: record 2: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
ququt: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
ququt: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
ququt: record 5: ok - private and reserved ranges change slowly but do change (RFC
ququt: record 6: ok - 4-byte ASNs can be written as plain integers or in asdot not
ququt: record 7: fix - IPv6 addresses have several valid textual forms for the same
ququt: record 8: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
ququt: record 9: fix - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
