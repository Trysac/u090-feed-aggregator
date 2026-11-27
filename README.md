# feed-aggregator

[![PyPI version](https://img.shields.io/pypi/v/trysac-feed-aggregator)](https://pypi.org/project/trysac-feed-aggregator/)
[![License: MIT](https://img.shields.io/pypi/l/trysac-feed-aggregator)](LICENSE)
[![CI](https://github.com/Trysac/u090-feed-aggregator/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u090-feed-aggregator/actions/workflows/ci.yml)

Aggregate RSS 2.0, RSS 1.0, Atom and Hacker News items into normalized entries with DTD-free XML parsing, canonical URLs and deduplication

## Problem

Reading many news sources means dealing with RSS 2.0, RSS 1.0, Atom and the Hacker News API, each
with its own fields and date formats, and the same article shows up several times under URLs that
differ only in tracking parameters. Hand-rolled readers often parse XML with DTDs enabled, which
exposes them to entity-expansion attacks from a hostile feed. This package parses those formats
into one `Entry` type with DTD-free XML parsing, canonicalizes URLs (default ports, dot segments,
`utm_*` and other tracking parameters, arXiv links), merges duplicates and sorts the result newest
first. `Aggregator` reports a failing source in `errors` instead of aborting the run, and accepts an
injected `fetch` function for tests; it does not store state, schedule polling or render output.

## Install

```sh
pip install trysac-feed-aggregator
# or
uv add trysac-feed-aggregator
```

Requires Python 3.10 or newer. No runtime dependencies.

## Usage

```python
from feed_aggregator import Aggregator, Source, normalize_url

RSS = b"""<rss version="2.0"><channel><title>Blog</title>
<item><title>Release notes</title><link>https://example.com/posts/1?utm_source=rss</link>
<pubDate>Mon, 02 Nov 2026 09:00:00 GMT</pubDate></item>
</channel></rss>"""

ATOM = b"""<feed xmlns="http://www.w3.org/2005/Atom"><title>Mirror</title>
<entry><title>Release notes</title><id>urn:mirror:1</id>
<link href="https://EXAMPLE.com:443/posts/./1/"/><updated>2026-11-02T10:00:00Z</updated></entry>
</feed>"""

HOSTILE = b"""<?xml version="1.0"?><!DOCTYPE rss [<!ENTITY a "aaaa">]><rss><channel/></rss>"""

pages = {"https://a.test/rss": RSS, "https://b.test/atom": ATOM, "https://c.test/rss": HOSTILE}

aggregator = Aggregator(
    [
        Source("blog", "https://a.test/rss", "feed"),
        Source("mirror", "https://b.test/atom", "feed"),
        Source("bad", "https://c.test/rss", "feed"),
    ],
    fetch=pages.__getitem__,  # offline stand-in for the HTTP fetcher
)
result = aggregator.collect()

print(len(result.entries))  # 1
print(result.entries[0].url)  # https://example.com/posts/1
print(result.entries[0].source)  # blog
print(",".join(f"{e.source}:{e.code}" for e in result.errors))  # bad:doctype_forbidden
print(normalize_url("HTTP://Example.com:80/a/../b?gclid=x&id=7"))  # http://example.com/b?id=7
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and [decisions](docs/decisions/)
- [Testing](docs/TESTING.md) and [security](docs/SECURITY.md)
- [Project record](docs/PROJECT.md) and [stack](docs/STACK.md)
- [Changelog](CHANGELOG.md) and [contributing guide](CONTRIBUTING.md)

## License

[MIT](LICENSE) (c) 2026 Miguel Gomez
