# Alumna Redis

Redis stores for the [Alumna Backend](https://github.com/avant-lang/backend) framework in Avant, backed by the thread-safe `redis.Pool` from [avant-lang/redis](https://github.com/avant-lang/redis).

`RedisStore` is a single process-wide `const class` that plugs directly into Alumna's ports:

- `store.cache()` — `alumna.Cache` (byte cache with `PX` millisecond TTLs and Cluster-compatible `{service_path}` hash-tags)
- `store.session_store(ttl:)` — `alumna.SessionStore` (session payloads with absolute `PX` TTLs)
- `store.rate_limit_store()` — `alumna.RateLimitStore` (atomic single-RTT Lua fixed-window counter)
- `store.geo()` — `GeoStore` (`GEOADD`, `GEOPOS`, `GEODIST`, `GEOHASH`, `GEOSEARCH`, `ZREM`)

## Contents

- [Quick Start](#quick-start)
- [Installation](#installation)
- [Connection & Key Prefixes](#connection--key-prefixes)
- [Cache, Sessions & Rate Limiting](#cache-sessions--rate-limiting)
- [Geospatial Index (`GeoStore`)](#geospatial-index-geostore)
- [Safety & Concurrency](#safety--concurrency)
- [Benchmarks](#benchmarks)
- [Testing and CI](#testing-and-ci)
- [License](#license)

## Quick Start

```avant
import alumna { App, Schema, ServiceConfig, Session }
import alumna_redis
import std.time

fn main {
  store = alumna_redis.connect("redis://127.0.0.1:6379/0", prefix: "shop:") else e {
    panic(e.message())
  }
  defer store.close()

  sessions = Session.new(store: store.session_store(ttl: time.Duration.hours(24)))
  post_schema = Schema.new().str("title", min_length: 1)

  app = App.new()
    .session(sessions, required: false)
    .rate_limit(100, window: time.Duration.seconds(60), store: store.rate_limit_store())
    .memory("/posts", schema: post_schema, setup: (s: ServiceConfig) {
      _ = s.cache(store.cache(), ttl: time.Duration.seconds(30))
    })

  app.listen(3000)
}
```

## Installation

Add `alumna_redis` to your `avant.toml` and opt into linking `redis`'s vendored `libvalkey`:

```toml
[dependencies]
alumna = { git = "https://github.com/avant-lang/backend.git", rev = "master" }
alumna_redis = { git = "https://github.com/alumna/redis.git", rev = "master" }

[link]
redis = "source"
```

Then run `avant fetch`. Requires Avant `>= v0.85.0`.

## Connection & Key Prefixes

Connect by URL or environment variable (`REDIS_URL` by default):

```avant
store = alumna_redis.connect(
  "redis://alice:secret@127.0.0.1:6379/0",
  prefix: "shop:",
  pool_size: 16,
  timeout_ms: 5000
)
# or:
store = alumna_redis.from_env("REDIS_URL", prefix: "shop:")
```

| Port | Default prefix | Service cache hash-tag |
| --- | --- | --- |
| Cache | `alumna:cache:` | `alumna:get:6:/posts:12` → `s:{/posts}:get:12`, `alumna:fgen:/posts` → `s:{/posts}:fgen`, `alumna:find:3:6:/posts:h` → `s:{/posts}:find:3:h`; direct keys use `k:<key>` |
| Session | `alumna:sid:` | none (single key per session id) |
| Rate limit | `alumna:rl:` | none (single key per limiter key) |
| Geo | global `prefix` only | none |

Passing `cluster: true` to `connect(...)` uses `avant-redis`'s thread-safe `const class ClusterClient`, and Alumna service cache keys are parsed via `alumna.parse_cache_key` and hash-tagged (`{service_path}`) so single-node and Cluster deployments behave identically.

## Cache, Sessions & Rate Limiting

- **`store.cache()`** implements `alumna.Cache` (`get`, `set`, `set_nx`, `delete`, `incr`). Positive sub-millisecond TTLs round up to `1 ms`; TTLs `<= 0` return `StoreError`; TTLs above 100 years clamp safely. `get`, `set`, `set_nx`, `delete`, and `incr` use `redis.Pool` / `redis.ClusterClient` zero-copy `Bytes` fast paths with no intermediate string conversion, so binary `format: :msgpack` and adaptive LZ4 (`compress_above: 256`) cache payloads stay zero-copy end-to-end.
- **`store.session_store(ttl:)`** implements `alumna.SessionStore` with absolute `PX` expiry per `set`.
- **`store.rate_limit_store()`** executes an atomic Lua `INCR` + `PEXPIRE` / `PTTL` script in a single round-trip, returning `RateHit { count, reset_in_sec }`.

## Geospatial Index (`GeoStore`)

```avant
import alumna_redis.geo { GeoMember }

geo = store.geo()
_ = geo.add("cities", [
  GeoMember { longitude: "-46.6333", latitude: "-23.5505", member: "sp" },
  GeoMember { longitude: "-43.1729", latitude: "-22.9068", member: "rj" }
])
hits = geo.search("cities", from_member: "sp", radius: "500", unit: :km, sort: :asc, with_dist: true)
```

Supported methods: `add(name, entries, nx:, xx:, ch:)`, `pos(name, members)`, `dist(name, m1, m2, unit:)`, `hash(name, members)`, `search(...)`, and `remove(name, members)`.

## Safety & Concurrency

- **Thread-safe `const class`:** Share one `RedisStore` across all Alumna HTTP/WebSocket worker threads via `redis.Pool`.
- **Credential sanitization:** URLs in error messages have `user:pass@` stripped to `***@`.
- **Input validation:** URLs reject control characters, whitespace, invalid ports, and unsupported schemes before touching the network.

## Benchmarks

Measured against local Docker `redis:7-alpine` (`--save "" --appendonly no`) with Avant `--release --cpu=native`, median of 3 rounds (`bench/bench_alumna_redis.av`):

| Workload | Throughput (ops/s) | vs. raw C `libvalkey` |
| --- | ---: | ---: |
| Single-thread `Cache` `SET+GET` (with `{path}` hash-tag) | 10,691 | **0.99×** |
| Single-thread `RateLimitStore.hit` (atomic Lua) | 8,986 | — |
| 8-thread concurrent `Cache` `SET+GET` (`pool_size: 16`) | 37,130 | **0.98×** |

**Cache format comparison (`:json` vs `:msgpack` vs `:msgpack` + adaptive LZ4)** — measured with `bench/bench_cache_formats.av` (1,000 cached `:get` records + 200 cached 50-record `:find` pages = 1,201 keys, median of 3 rounds against live Docker `redis:7-alpine`):

| Cache Format | `:get` Hit (ops/s) | `:find` 50-Rec Hit (ops/s) | `:find` Key Size (`STRLEN`) | Redis Dataset Delta (1,201 keys) | Client Peak RSS |
| --- | ---: | ---: | ---: | ---: | ---: |
| `:json` (default) | 9,289 | 1,983 | 15,981 B | 3.65 MiB (1.00×) | 9.95 MiB |
| `:msgpack` (`compress_above: 0`) | 9,205 | **2,456 (+23.9%)** | 14,123 B (-11.6%) | 3.21 MiB (-12.0%) | 9.77 MiB |
| `:msgpack` + LZ4 (`compress_above: 256`) | 8,537 | **2,512 (+26.7%)** | **1,885 B (-88.2%)** | **0.87 MiB (-76.2%, 4.20× less RAM)** | 10.36 MiB |

## Testing and CI

- **Offline unit suite (no Redis required):** `avant test --coverage tests/unit/` (96% lines, 98% branches, 100% functions; `geo.av` 100%, `keys.av` 99%).
- **Live Redis 7 top-down API suite:** `REDIS_URL=redis://127.0.0.1:6379/0 avant test tests/api/test_live_redis_api.av` (combined Unit ∪ API coverage: **99% lines, 98% branches, 100% functions**).
- **Mutation testing:** `avant test --mutate --jobs 8 tests/unit/test_keys.av tests/unit/test_geo.av`.

## License

MIT — see [LICENSE](LICENSE).
