# Roadmap

## v0.1.0 (Current)
- Pure sans-I/O `pkg/stats` (HDR histogram), `pkg/h1client` (zero-alloc HTTP/1.1 + pipelining), `pkg/scenario`
- Multi-worker `std.sys.Poll` engine (`pkg/loadgen`) with TCP & Unix domain sockets, warmup, timeouts
- `oha`/`wrk`-compatible CLI, live `pkg/tui` dashboard, text/JSON/CSV reporters, and CI threshold gates

## v0.2.0 (Planned)
- **Open-loop constant-rate pacing (`-q <rps>`)** with **coordinated-omission latency correction** (`--latency-correction`) and deterministic virtual-clock unit tests
- **Weighted multi-endpoint TOML scenarios (`--scenario workload.toml`)** (mixed GET/POST paths, per-route headers/bodies, weights)
- **JSON baseline regression diffing (`--baseline prev.json`)** for automated CI performance regression gates
- **Phase-split latency breakdown** (connect vs TTFB vs body read) and per-status-code exact map (`[200]`, `[404]`, `[503]`)
- **Dogfooding integration:** Replace the inline C load generator in `bloodbal/bench/bench_proxy.py` with native `bloodwrk`
