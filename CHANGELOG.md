# alumna-redis Changelog

## 0.4.0 - 2026-12-22

### Added

* **Complete Avant rewrite (`alumna_redis.av`, `alumna_redis/`):** thread-safe `const class RedisStore` providing `Cache`, `SessionStore`, atomic Lua `RateLimitStore`, and `GeoStore` backed by `avant-redis` (`Pool` and `ClusterClient`) for Alumna Backend in Avant (`>= v0.86.0`).
* **Zero-copy `Bytes` cache fast paths (`alumna_redis/store.av`):** wired `RedisStore.cache()` (`get`, `set`, `set_nx`) directly to `Pool` / `ClusterClient` `*_bytes` methods with zero `Bytes <-> String` copies, enabling end-to-end zero-copy binary `:msgpack` and adaptive LZ4 (`compress_above: 256`) caching.
* **Redis Cluster hash-tagging (`alumna_redis/keys.av`):** adopted `alumna.parse_cache_key` to hash-tag service keys (`{service_path}`) consistently across single-node and Redis Cluster deployments.
* **Tests, benchmarks & CI:** 96 offline unit assertions, 23 live Redis 7 API assertions, `bench/bench_alumna_redis.av`, `bench/bench_cache_formats.av`, and GitHub Actions CI.

### Performance

* **Core ops (`bench/bench_alumna_redis.av`):** `10,691 ops/s` single-thread `Cache SET+GET` (`0.99×` of raw C `libvalkey`), `37,130 ops/s` 8-thread concurrent `Cache SET+GET` (`0.98×` of C).
* **Cache format comparison (`bench/bench_cache_formats.av`, 1,201 keys):** `:msgpack` + LZ4 (`compress_above: 256`) uses **76.2% less Redis RAM (4.20× reduction)** (`0.87 MiB` vs `3.65 MiB` for `:json`) and improves 50-record `:find` hit throughput by **+26.7%** (`2,512` vs `1,983 ops/s`).
