# Sliding-window API rate limiter

**Maintainer:** Santosh Teknur

AI-assisted reserve lab, prepared in advance and published automatically after live generation was unavailable. This is an evergreen engineering example, not breaking release news.

## Design and limitations

A per-client deque bounds API traffic using a half-open time window. Input events must be chronological. No distributed synchronization.

**Reference:** https://docs.python.org/3/library/collections.html

## Test

    python -m unittest -v

Synthetic data only; not production-ready.

## Architecture

This self-contained learning project separates the example implementation, its test suite and source metadata.

```mermaid
flowchart LR
  A[Synthetic inputs] --> B[lab.py engineering pattern]
  B --> C[Results]
  D[test_lab.py] --> B
  E[meta.json source provenance] --> F[README]
```

## Quick start

Clone this repository and run `python -m unittest -v` using Python 3.12 or newer. No third-party packages required. The complete runnable educational implementation is in lab.py.

## Contribute

Public issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). AI-assisted examples are not production software.

Part of the [TechBeyond Engineering Hub](https://github.com/santoshteknur/techbeyond-engineering-hub).
