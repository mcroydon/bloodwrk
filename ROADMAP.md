# Roadmap

## v0.1.0 (Released)
- Pure sans-I/O `pkg/stats` (HDR histogram), `pkg/h1client` (zero-alloc HTTP/1.1 + pipelining), `pkg/scenario`
- Multi-worker `std.sys.Poll` engine (`pkg/loadgen`) with TCP & Unix domain sockets, warmup, timeouts
- `oha`/`wrk`-compatible CLI, live `pkg/tui` dashboard, text/JSON/CSV reporters, and CI threshold gates

## v0.2.0 (Current)
- Open-loop constant-rate pacing (`-q <rps>`) with Coordinated Omission latency correction (`--latency-correction`)
- Weighted multi-endpoint TOML scenarios (`--scenario workload.toml`)
- JSON baseline regression diffing (`--baseline prev.json`, `--max-rps-drop-pct`, `--max-p99-reg-pct`)
- Exact per-status-code counts (`[200]`, `[201]`, ...) and TTFB HDR histogram (`ttfb_us`)
- Animated SVG TUI demo in `README.md`

## v0.3.0 (Planned)
- Connect-phase latency histogram & burst-rate shaping (`--burst-delay` / `--burst-rate`)
- Dynamic request templating (counter / random ID / CSV feed substitution in paths & bodies)
- Dogfooding integration in `bloodbal`'s benchmark suite
