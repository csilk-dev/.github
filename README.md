# csilk-dev

**Industrial-grade C/C23 server infrastructure and AI-native extensions for low-latency network services.**

csilk-dev is a C-language open-source organization dedicated to building high-performance, AI-enabled server-side systems in modern C (ISO C23). Our flagship project, [csilk](https://github.com/csilk-dev/csilk), is a lightweight (~150KB static binary, < 2 MB RSS per 10K keep-alive connections) modular HTTP framework that delivers P99 latency ≤ 5ms under 10K QPS on commodity hardware — inspired by Go's Gin, built on [libuv](https://libuv.org/) (with Linux `io_uring` support), [llhttp](https://github.com/nodejs/llhttp), and [nghttp2](https://github.com/nghttp2/nghttp2).

## Repositories

| Repository | Description | License |
|---|---|---|
| [csilk](https://github.com/csilk-dev/csilk) | High-performance, modular C23 server runtime and HTTP framework for low-latency network services, HTTP applications, AI-enabled services, and long-running server-side workloads. | MIT |
| [csilk-ai](https://github.com/csilk-dev/csilk-ai) | Standalone extension suite for csilk: SIMD vector index (HNSW), Raft consensus, AI engine, autonomous agent workflow, and MCP protocol client pools — packaged as independently buildable CMake packages in topological order. | MIT |
| [cmod](https://github.com/csilk-dev/cmod) | General-purpose C23 multi-model LLM adapter SDK: unified sync/streaming chat, embedding, and rerank clients for OpenAI-, Anthropic-, Gemini-, DashScope-, and Ollama-compatible endpoints. Public headers conform to a C11/C++11-compatible subset. | TBA |
| [.github](https://github.com/csilk-dev/.github) | Organization profile. | — |

## What We Build

- **Zero-copy HTTP core** — string-view-based request parsing that references TCP/SSL receive buffers directly, plus `sendfile`-based static file serving.
- **SIMD-accelerated routing** — AVX2 (~50 ns/route on x86_64) and NEON (~80 ns/route on aarch64) segment-trie lookups; lock-free per-worker connection pools scaling linearly across cores.
- **Full protocol stack** — HTTP/2 (ALPN, multiplexing, HPACK), TLS 1.3 via OpenSSL, WebSocket (RFC 6455), and a zero-copy HTTP/JSON ↔ gRPC transcoding gateway.
- **Production middleware** — WAF with dynamic rule filtering, circuit breaker, sliding-window rate limiter, CORS/CSRF, JWT auth, and native Prometheus metrics.
- **Observability** — OpenTelemetry W3C tracing with an OTLP JSON batch exporter, plus a unified web admin dashboard including real-time CPU flame graphs.
- **Data layer** — pluggable drivers for SQLite, MySQL, PostgreSQL, MongoDB, and Redis with native prepared statements, nested transaction savepoint guards, and a Flyway-style migration engine with tamper checks and distributed lease locks.
- **AI-native by design** — autonomous ReAct agent loop with tool registry and budget controls, end-to-end AI tracing (tokens, latency, tokens/sec, nested tool spans), an embedded SIMD vector index with multi-layer HNSW ($O(\log N)$ ANN search), Raft consensus, and MCP stdio process pools.
- **Ecosystem-friendly** — Python CFFI/ctypes bindings, `find_package` CMake targets, verified vcpkg ports, Conan 2.0+ recipes, Homebrew formula, and trusted PyPI publishing via GitHub OIDC.

## Engineering Standards

- **ABI stability** — opaque public API with `SOVERSION`-tagged shared libraries, symbol whitelist maps (`libcsilk.map`), and automated bidirectional ABI checks.
- **Memory safety & fuzzing** — unit, integration, concurrency, and libFuzzer suites; ASan/UBSan/TSan build options.
- **Benchmarks** — 100K keep-alive connections at ~3.8 MB RSS, P99 < 2ms, up to 228K QPS (see `benchmarks/` in [csilk](https://github.com/csilk-dev/csilk)).
- **Documentation** — bilingual (English / 中文) READMEs across all projects.

## Getting Started

```bash
# Build and install csilk (stable profile)
cmake -B build -S csilk -DCSILK_BUILD_STABLE=ON
cmake --build build -j
cmake --install build --prefix /usr/local

# Consume csilk-ai packages from a CMake project
find_package(csilk 2.0.0 REQUIRED)
find_package(csilk_ai 2.0.0 REQUIRED)
target_link_libraries(my_app PRIVATE csilk::app csilk_ai::ai csilk_workflow::workflow)
```

More details: [csilk](https://github.com/csilk-dev/csilk) · [csilk-ai](https://github.com/csilk-dev/csilk-ai) · [cmod](https://github.com/csilk-dev/cmod)
