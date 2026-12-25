# Changelog

All notable changes to `bloodwrk` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (`0.y.z` while Blood is pre-1.0).

## [Unreleased]

## [0.1.0] — 2026-12-25

Initial release built and verified on **Blood `0.0.23`**.

### Added
- **Pure sans-I/O HDR Histogram (`pkg/stats`, `caps: []`)**: Fixed `22.5 KiB` log-linear HDR histogram (`1 µs` exact to `255 µs`, `≤ 0.39%` relative error to `268.4 s`, `~2 ns/record`), exact min/max/mean/stddev, P10–P99.99 percentiles, lock-free merge, Unicode histogram bar & sparkline formatters, and 512-seed fuzz tests.
- **Zero-alloc HTTP/1.1 client codec (`pkg/h1client`, `caps: []`)**: Pre-serialized request & pipelined batch builder (rejecting CRLF injection), zero-alloc `Copy` RFC 9112 response head parser, zero-copy incremental `ChunkSkipper`, and 512-seed fuzz tests.
- **Scenario & CI threshold parser (`pkg/scenario`, `caps: []`)**: Cleartext `http://` URL (IPv4/IPv6/hostname), duration (`ms`/`s`/`m`/`h`), repeatable `-H` header, and CI pass/fail budget parsers (`--max-p99-ms`, `--min-rps`, `--max-error-rate`).
- **Multi-worker `std.sys.Poll` engine (`pkg/loadgen`, `caps: [.Clock, .Net]`)**: Zero-`kevent`-churn non-blocking worker pool supporting TCP & Unix domain sockets, `--pipeline K`, `--no-keepalive`, `--warmup`, `--timeout`, fixed duration (`-d`) or fixed count (`-n`), and lock-free atomic live snapshots.
- **CLI, reporters & live `pkg/tui` dashboard (`app`)**: `oha`/`wrk`-compatible flags, live TTY progress/RPS/latency sparklines with automatic plain-text fallback, `oha`-style text report, JSON/CSV export, CI exit code `2` on threshold violations, and headless `tui.TestApp` + `tui.lint_layout` verification.
