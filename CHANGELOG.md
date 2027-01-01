# Changelog

All notable changes to `bloodwrk` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (`0.y.z` while Blood is pre-1.0).

## [Unreleased]

## [0.3.5] — 2027-01-01

Built and verified on **Blood `0.0.30`**.

### Changed
- **Blood toolchain `0.0.28` → `0.0.30`:** Functions that adopt raw socket descriptors via `std.os.from_raw` now declare `needs { std.os.Libc }` (required since Blood `0.0.29`), provided at the binary root; the TLS client passes the new `groups` argument to `tls.Tls.open_client` (`[]` = backend default). `pkg/loadgen` now declares `ffi` solely so its end-to-end tests can provide `std.os.Libc`; it adds no C sources. No behavior changes.

## [0.3.4] — 2026-12-30

Built and verified on **Blood `0.0.28`**.

### Added
- **Statically-Linked AWS-LC TLS 1.3 (`https://`, `--ca-cert`) & Multiplexed HTTP/2 (`--http2`, `--max-streams`) (`pkg/loadgen/h2_engine.blood`, `pkg/scenario`, `app/main.blood`):**
  - Added `https://` target parsing (`is_tls`, default port 443) and `--ca-cert <PATH>` custom CA PEM verification (defaults to system roots).
  - Added `--http2` / `--h2` and `--max-streams <M>` (1..256, default 16) supporting ALPN `h2` over AWS-LC TLS 1.3 (`tls.awslc.Live` wired strictly at binary root; `pkg/loadgen` stays FFI-free via `tls.Tls`) as well as cleartext `h2c` prior-knowledge and `https://` HTTP/1.1 keep-alive.
  - Zero dynamic `libssl` dependencies (`otool -L` links only `libSystem.B.dylib`).

## [0.3.2] — 2026-12-28

Built and verified on **Blood `0.0.26`**.

### Changed
- **Blood `0.0.26` toolchain & dependency upgrade**: Updated `workspace.blood`, all 7 locked dependencies in `package.lock`, and SHA-pinned `setup-blood` workflows (`ci.yml`, `release.yml`) to Blood `0.0.26` (`5e39bf1df33b6f948a10ad29dc8060682bf0233d`).
- **TUI API update (`app/live_tui.blood`)**: Updated `tui.Color` to `ui.tokens.PackedColor` for Blood `0.0.26` compatibility (`19/19` tests passing, `0` lint findings).

## [0.3.1] — 2026-12-27

Built and verified on **Blood `0.0.25`**.

### Changed
- **Blood `0.0.25` toolchain & dependency upgrade**: Updated `workspace.blood`, locked dependencies in `package.lock`, and SHA-pinned `setup-blood` workflows (`ci.yml`, `release.yml`) to Blood `0.0.25` (`427981f4d5a53da52eaa1f70b75170bd23c2de46`).

## [0.3.0] — 2026-12-26

Built and verified on **Blood `0.0.24`**.

### Changed
- **Blood `0.0.24` toolchain & dependency upgrade**: Updated `workspace.blood`, all 7 locked dependencies in `package.lock`, and SHA-pinned `setup-blood` workflows (`ci.yml`, `release.yml`) to Blood `0.0.24` (`41b020de0f8213cccfbd1d538d937ca0eb4b9c1a`).
- **API & lint refinements for `0.0.24` (`pkg/loadgen`, `pkg/h1client`, `app`)**: Removed unused `fails { std.sys.IoError }` from `loadgen.execute_run`, `execute_headless`, and `execute_with_tui`; derived `Copy` on `BaselineLatency` and `BaselineReport`; and added explicit assertion to `h1client.fuzz` to maintain zero workspace `blood lint` findings.

## [0.2.1] — 2026-12-25

Built and verified on **Blood `0.0.23`**.

### Fixed
- **Release workflow (`ci`)**: Pass `--repo` to `gh release create` in `.github/workflows/release.yml` so the `publish` job creates the GitHub Release without requiring a git checkout.

## [0.2.0] — 2026-12-25

Built and verified on **Blood `0.0.23`**.

### Added
- **Open-loop constant-rate pacing (`-q` / `--rate`) & Coordinated Omission correction (`--latency-correction`)**: Deterministic `stats.RatePacer` schedules virtual arrival times per worker (supporting `k` suffixes like `-q 20k`), transitions idle keep-alive sockets to `.Idle` without polling churn, resets anchor cleanly after `--warmup`, and optionally measures latency from scheduled arrival time to expose server stalls.
- **Exact per-status-code breakdown & TTFB HDR histogram (`pkg/loadgen`, `app`)**: Flat 600-entry O(1) status counter array (`[200]`, `[201]`, `[404]`, `[503]`, plus `"status_codes"` in JSON) and dedicated `ttfb_hist` HDR histogram (`TTFB (P50/99)` in text and `"ttfb_us"` in JSON).
- **Weighted multi-endpoint TOML scenarios (`-s` / `--scenario`)**: Pure sans-I/O `pkg/scenario` TOML loader (`examples/workload.toml`) supporting up to 64 weighted `[[requests]]` entries (different methods, paths, headers, and bodies) pre-compiled into zero-allocation wire buffers per worker, with CLI flags overriding scenario defaults.
- **JSON baseline regression diffing (`--baseline`)**: Compares current RPS/P50/P95/P99 against a saved `bloodwrk -o json` baseline (`Baseline comparison` table) and enforces `--max-rps-drop-pct` and `--max-p99-reg-pct` CI gates (exit code `2`).
- **Animated README TUI demo (`docs/demo.svg`)**: Lightweight pure-CSS vector animation of the live `pkg/tui` dashboard and final HDR latency report.

## [0.1.0] — 2026-12-25

Initial release built and verified on **Blood `0.0.23`**.

### Added
- **Pure sans-I/O HDR Histogram (`pkg/stats`, `caps: []`)**: Fixed `22.5 KiB` log-linear HDR histogram (`1 µs` exact to `255 µs`, `≤ 0.39%` relative error to `268.4 s`, `~2 ns/record`), exact min/max/mean/stddev, P10–P99.99 percentiles, lock-free merge, Unicode histogram bar & sparkline formatters, and 512-seed fuzz tests.
- **Zero-alloc HTTP/1.1 client codec (`pkg/h1client`, `caps: []`)**: Pre-serialized request & pipelined batch builder (rejecting CRLF injection), zero-alloc `Copy` RFC 9112 response head parser, zero-copy incremental `ChunkSkipper`, and 512-seed fuzz tests.
- **Scenario & CI threshold parser (`pkg/scenario`, `caps: []`)**: Cleartext `http://` URL (IPv4/IPv6/hostname), duration (`ms`/`s`/`m`/`h`), repeatable `-H` header, and CI pass/fail budget parsers (`--max-p99-ms`, `--min-rps`, `--max-error-rate`).
- **Multi-worker `std.sys.Poll` engine (`pkg/loadgen`, `caps: [.Clock, .Net]`)**: Zero-`kevent`-churn non-blocking worker pool supporting TCP & Unix domain sockets, `--pipeline K`, `--no-keepalive`, `--warmup`, `--timeout`, fixed duration (`-d`) or fixed count (`-n`), and lock-free atomic live snapshots.
- **CLI, reporters & live `pkg/tui` dashboard (`app`)**: `oha`/`wrk`-compatible flags, live TTY progress/RPS/latency sparklines with automatic plain-text fallback, `oha`-style text report, JSON/CSV export, CI exit code `2` on threshold violations, and headless `tui.TestApp` + `tui.lint_layout` verification.
