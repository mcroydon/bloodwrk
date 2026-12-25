# bloodwrk

A fast, pure-Blood HTTP/1.1 load generator and benchmarking CLI in the spirit of **`oha`** and **`wrk`**.

- **Fast & evented:** Multi-worker non-blocking `std.sys.Poll` reactor (`-t` workers multiplexing `-c` connections) with zero-`kevent`-churn keep-alive reuse, pre-serialized request buffers, and **zero allocations on the hot path**.
- **Accurate latency distributions:** Built-in pure-Blood fixed-memory log-linear **HDR Histogram** (`1 µs` exact up to `255 µs`, `≤ 0.39%` relative error up to `268 s`, `22.5 KiB` per worker, `~2 ns/record`) with P10–P99.99 percentiles and Unicode latency histogram bars.
- **Interactive live TUI + CI-ready outputs:** Live `pkg/tui` dashboard on TTYs (progress bar, real-time RPS & latency sparklines, status counters, `q`/`Ctrl-C` clean early stop) with automatic plain-text fallback on pipes, plus `--output json|csv` and built-in CI gates (`--max-p99-ms`, `--min-rps`, `--max-error-rate`).
- **Zero crypto & zero `unsafe`:** Intentionally cleartext HTTP/1.1 over TCP (IPv4/IPv6) and **Unix domain sockets** (`--unix-socket`), ideal for benchmarking local services, sidecars, and reverse proxies (`bloodbal`, Nginx, Envoy, `pkg/http`) without unaudited pre-alpha TLS libraries.

## Workspace Layout

- [`pkg/stats`](pkg/stats/) (`caps: []`) — Fixed-memory log-linear HDR Histogram, percentile/mean/stddev math, Unicode bar & sparkline formatters.
- [`pkg/h1client`](pkg/h1client/) (`caps: []`) — Zero-allocation HTTP/1.1 client request serializer, incremental response head parser, and zero-copy `ChunkSkipper` (with HTTP/1.1 pipelining support).
- [`pkg/scenario`](pkg/scenario/) (`caps: []`) — Cleartext URL, duration, repeatable header, and CI pass/fail threshold parsers.
- [`pkg/loadgen`](pkg/loadgen/) (`caps: [.Clock, .Net]`) — Multi-worker `std.sys.Poll` non-blocking load engine with lock-free atomic live snapshots, warmup, per-request timeouts, TCP & Unix domain sockets, and `--pipeline K`.
- [`app`](app/) — `bloodwrk` standalone CLI binary (`~1.2 MiB` with `--opt 3 --lto thin`), text/JSON/CSV reporters, and interactive `pkg/tui` live dashboard.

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

# Fixed request count with custom method, repeatable headers, inline JSON body, & CI gate
./target/bloodwrk -n 100000 -c 64 -t 4 -m POST \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -b '{"ok":true}' -o json --max-p99-ms 5.0 --min-rps 50000 \
  http://127.0.0.1:8080/ingest

# HTTP/1.1 pipelining (8 requests in flight per connection)
./target/bloodwrk -c 16 -t 4 -d 10s --pipeline 8 http://127.0.0.1:8080/ok

# Benchmark a Unix domain socket directly
./target/bloodwrk -c 32 -t 4 -d 10s --unix-socket /tmp/app.sock http://localhost/healthz
```

## Benchmarks (Apple M2, Blood `0.0.23`, `--opt 3 --lto thin`)

Reproduce microbenchmarks with `blood bench`:

| Benchmark | Median | P95 / Peak RSS |
|---|---|---|
| `stats.bench_hdr_record` | **`1.95 ns/iter`** (~513M ops/s) | `2.03 ns` p95 / `1.5 MiB` RSS |
| `h1client.bench_chunk_skip` | **`14.99 ns/iter`** (~66.7M chunks/s) | `19.37 ns` p95 / `1.5 MiB` RSS |
| `h1client.bench_parse_response_head` | **`179.0 ns/iter`** (~5.59M resp/s) | `185.3 ns` p95 / `1.5 MiB` RSS |
| Live `bloodwrk` → C `poll()` server (`c=32, t=4`) | **`295,356 req/s`** | `93 µs` P50 / `230 µs` P99 (0 err) |
| Live `bloodwrk --pipeline 8` → C `poll()` server (`c=16, t=4`) | **`569,710 req/s`** | `203 µs` P50 / `437 µs` P99 (0 err) |
| Live `bloodwrk` → `bloodbal v0.2.2` (`c=32, t=4`) | **`115,946 req/s`** | `261 µs` P50 / `527 µs` P99 (0 err) |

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
