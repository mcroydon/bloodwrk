# bloodwrk

A fast, pure-Blood HTTP/1.1 load generator and benchmarking CLI in the spirit of **`oha`** and **`wrk`**.

![bloodwrk live TUI and HDR report demo](docs/demo.svg)

- **Fast & evented:** Multi-worker non-blocking `std.sys.Poll` reactor (`-t` workers multiplexing `-c` connections) with zero-`kevent`-churn keep-alive reuse, pre-serialized request buffers, and **zero allocations on the hot path**.
- **Closed-loop (`wrk`) & open-loop (`wrk2` / `oha -q`):** Saturate connections for max throughput or pace a constant request rate (`-q 20k`) with optional **Coordinated Omission latency correction** (`--latency-correction`).
- **Accurate latency & TTFB distributions:** Built-in pure-Blood fixed-memory log-linear **HDR Histogram** (`1 µs` exact up to `255 µs`, `≤ 0.39%` relative error up to `268 s`, `22.5 KiB` per worker, `~2 ns/record`) for both total latency and **TTFB**, exact per-status-code breakdown (`[200]`, `[201]`, `[404]`, `[503]`), and Unicode latency histogram bars.
- **Weighted multi-endpoint TOML scenarios & CI regression gates:** Run mixed GET/POST workloads via `--scenario workload.toml`, compare against saved JSON baselines (`--baseline prev.json`), and fail CI automatically on RPS drops or P99 regressions (`--max-rps-drop-pct`, `--max-p99-reg-pct`, `--max-p99-ms`, `--min-rps`, `--max-error-rate`).
- **Interactive live TUI + zero crypto & zero `unsafe`:** Live `pkg/tui` dashboard on TTYs with automatic plain-text fallback on pipes; intentionally cleartext HTTP/1.1 over TCP (IPv4/IPv6) and **Unix domain sockets** (`--unix-socket`).

## Workspace Layout

- [`pkg/stats`](pkg/stats/) (`caps: []`) — Fixed-memory log-linear HDR Histogram, open-loop `RatePacer` with Coordinated Omission correction, percentile/mean/stddev math, Unicode bar & sparkline formatters.
- [`pkg/h1client`](pkg/h1client/) (`caps: []`) — Zero-allocation HTTP/1.1 client request serializer, incremental response head parser, and zero-copy `ChunkSkipper` (with HTTP/1.1 pipelining support).
- [`pkg/scenario`](pkg/scenario/) (`caps: []`) — Cleartext URL, duration, rate, repeatable header, weighted multi-endpoint TOML scenario (`--scenario`), and CI pass/fail threshold parsers.
- [`pkg/loadgen`](pkg/loadgen/) (`caps: [.Clock, .Net]`) — Multi-worker `std.sys.Poll` non-blocking load engine with lock-free atomic live snapshots, open-loop pacing, TTFB & exact status-code accounting, warmup, timeouts, TCP & Unix domain sockets, and `--pipeline K`.
- [`app`](app/) — `bloodwrk` standalone CLI binary (`~1.2 MiB` with `--opt 3 --lto thin`), text/JSON/CSV reporters, `--baseline` diffing, and interactive `pkg/tui` live dashboard.

## Quickstart

Fetch locked dependencies and build the standalone binary:

```sh
blood pkg fetch
blood build bloodwrk.main --opt 3 --lto thin -o target/bloodwrk
```

### Usage Examples

```sh
# 10s keep-alive benchmark (32 connections across 4 Poll workers, live pkg/tui on TTY)
./target/bloodwrk -c 32 -t 4 -d 10s --warmup 1s http://127.0.0.1:8080/ok

# Constant-rate open-loop with Coordinated Omission latency correction
./target/bloodwrk -c 32 -t 4 -d 10s -q 20k --latency-correction http://127.0.0.1:8080/ok

# Weighted multi-endpoint TOML scenario (see examples/workload.toml)
./target/bloodwrk --scenario examples/workload.toml

# Save JSON baseline, then gate a subsequent run against regressions (exits 2 on fail)
./target/bloodwrk -c 32 -t 4 -d 5s -o json http://127.0.0.1:8080/ok > baseline.json
./target/bloodwrk -c 32 -t 4 -d 5s --baseline baseline.json --max-rps-drop-pct 5 --max-p99-reg-pct 10 http://127.0.0.1:8080/ok

# HTTP/1.1 pipelining (8 requests in flight per connection)
./target/bloodwrk -c 16 -t 4 -d 10s --pipeline 8 http://127.0.0.1:8080/ok

# Benchmark a Unix domain socket directly
./target/bloodwrk -c 32 -t 4 -d 10s --unix-socket /tmp/app.sock http://localhost/healthz
```

## Benchmarks (Apple M2, Blood `0.0.23`, `--opt 3 --lto thin`)

Reproduce microbenchmarks with `blood bench`:

| Benchmark | Median / Throughput | Latency / Peak RSS |
|---|---|---|
| `stats.bench_hdr_record` | **`1.95 ns/iter`** (~513M ops/s) | `2.03 ns` p95 / `1.5 MiB` RSS |
| `h1client.bench_chunk_skip` | **`14.99 ns/iter`** (~66.7M chunks/s) | `19.37 ns` p95 / `1.5 MiB` RSS |
| `h1client.bench_parse_response_head` | **`179.0 ns/iter`** (~5.59M resp/s) | `185.3 ns` p95 / `1.5 MiB` RSS |
| Live `bloodwrk` → C `poll()` server (`c=32, t=4`) | **`295,356 req/s`** | `93 µs` P50 / `230 µs` P99 (0 err) |
| Live `bloodwrk --pipeline 8` → C `poll()` server (`c=16, t=4`) | **`569,710 req/s`** | `203 µs` P50 / `437 µs` P99 (0 err) |
| Live `bloodwrk` → `bloodbal v0.2.2` (`c=32, t=4`) | **`115,946 req/s`** | `261 µs` P50 / `527 µs` P99 (0 err) |
| Open-loop `-q 20000 --latency-correction` (3:1 TOML) | **`19,998.9 req/s`** (99.995% pacing) | `47 µs` P50 / `72 µs` P99 (exact 15k/5k split) |

## Testing & Verification

```sh
blood pkg fetch
blood check
blood test --seeds 512
blood test
blood lint
blood bench
blood build bloodwrk.main --opt 3 --lto thin -o target/bloodwrk
```

## License

[MIT](LICENSE)
