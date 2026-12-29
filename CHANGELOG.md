# alumna-redis Changelog

## 0.5.0 - 2026-12-29

### Added

* **MessagePack + threshold LZ4 session storage (`alumna_redis/store.av`):** added optional `compress_above: Int = 0` to `RedisStore.session_store(ttl:, compress_above:)` encoding session JSON payloads into `alumna.msgpack` binary envelopes (`0x00` raw MessagePack, `0x01` LZ4 when raw size `>= compress_above` and strictly smaller). Reads unconditionally decode both binary envelopes (`0x00`/`0x01`) and legacy plain JSON strings for zero-downtime rollouts and rollbacks.

### Changed

* Updated `alumna` dependency to `v0.5.0`.

## 0.4.0 - 2026-12-25

### Added

* **Complete Avant rewrite (`alumna_redis.av`, `alumna_redis/`):** thread-safe `const class RedisStore` providing `Cache`, `SessionStore`, atomic Lua `RateLimitStore` (`EVALSHA` with automatic `NOSCRIPT` fallback), and `GeoStore` backed by `avant-redis` (`Pool` and `ClusterClient`) for Alumna Backend in Avant (`>= v0.86.0`).
* **Zero-copy `Bytes` fast paths (`alumna_redis/store.av`):** wired `RedisStore.cache()` (`get`, `set`, `set_nx`) and `SessionStore.set` directly to `Pool` / `ClusterClient` `*_bytes` methods with precomputed key prefixes and zero `Bytes <-> String` copies, enabling end-to-end zero-copy binary `:msgpack` and adaptive LZ4 (`compress_above: 256`) caching.
* **Redis Cluster hash-tagging (`alumna_redis/keys.av`):** adopted `alumna.parse_cache_key` to hash-tag service keys (`{service_path}`) consistently across single-node and Redis Cluster deployments, falling back to the `k:` namespace if a service path contains `{` or `}` to guarantee strict key injectivity.
* **Input hardening (`alumna_redis/keys.av`, `alumna_redis/geo.av`):** validated bracketed IPv6 host characters, rejected `,`/`[`/`]` in hosts to prevent Cluster seed-node injection, and validated numeric coordinates and non-negative dimensions in `build_geosearch_cmd`.
* **Tests, benchmarks & CI:** offline unit suite (**100% lines, 100% statements, 100% branches, 100% functions** across all files including `Pool` and `ClusterClient`), live Redis 7 API suite (35 assertions, 72% standalone line coverage), `--mutate-min 90` CI mutation gate (115/124 = 92% killed), `bench/bench_alumna_redis.av`, `bench/bench_cache_formats.av`, and GitHub Actions CI.

### Performance

* **Core ops (`bench/bench_alumna_redis.av`, Avant v0.86.0 `--release --cpu=native`, 4.4 MiB peak RSS):** `10,942 ops/s` single-thread `Cache SET+GET` (+9.3%), `10,444 ops/s` `SessionStore SET+GET`, `9,524 ops/s` `RateLimitStore.hit` (`EVALSHA`, +4.1%), `38,341 ops/s` 8-thread concurrent `Cache SET+GET` (+5.3%).
* **Cache format comparison (`bench/bench_cache_formats.av`, 1,201 keys):** `:msgpack` + LZ4 (`compress_above: 256`) uses **76.2% less Redis RAM (4.20× reduction)** (`0.87 MiB` vs `3.65 MiB` for `:json`) and improves 50-record `:find` hit throughput by **+26.7%** (`2,512` vs `1,983 ops/s`).
