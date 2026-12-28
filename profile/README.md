# goichi-dev

Open-source Go libraries, built around **Goichi**: a multi-protocol web API
framework. An experimental Rust counterpart, goichi-rs, is on crates.io.

## What we hold to

**Fast and safe, and never one at the silent expense of the other.**

- **Safe by default.** The zero value of every option is the safe one. Turning a
  protection off is possible, and has to be written down in your code.
- **When speed and safety conflict, safety is the default and we publish what it
  costs.** Goichi spends about 1 µs more CPU than fiber on the simplest route,
  for server timeouts and security headers. They stay on until you say otherwise.
- **Speed is measured, not claimed.** Benchmarks are public and reproducible, and
  show where we lose.
- **We attack our own code.** [goichi-probes](https://github.com/goichi-dev/goichi-probes)
  tries request smuggling, path traversal, forged headers and fuzzed input
  against Goichi every night.
- **Holes are disclosed.** A vulnerability in a released version gets a fix and an
  entry under Security in the changelog, with the versions it affects.

## Goichi

One Goichi application serves REST, WebSocket, GraphQL, gRPC/ConnectRPC, MQTT
and MCP, all sharing one router, one middleware chain and one authentication
model. It also includes a reverse proxy with load balancing, health checks,
WebSocket passthrough and a layer-4 TCP proxy, HTTPS certificates from Let's
Encrypt, and what an app needs to run as several instances: pub/sub, sessions,
rate limits, cached responses and idempotency keys shared through Redis. The
routes of a REST app can also run as a Cloudflare Worker; for a new Worker, look at
[goichi-rs](https://github.com/goichi-dev/goichi-rs) first, which needs far less CPU there.

```sh
go get github.com/goichi-dev/goichi@latest
```

```go
package main

import "github.com/goichi-dev/goichi"

func main() {
	app := goichi.New(goichi.Config{})
	app.GET("/hello/:name", func(c goichi.Context) error {
		return c.JSON(map[string]string{"hello": c.Param("name")})
	})
	app.Listen(":3000")
}
```

## Repositories

| repository | what it is |
|---|---|
| [goichi](https://github.com/goichi-dev/goichi) | The framework |
| [goichi-orm](https://github.com/goichi-dev/goichi-orm) | SQL for Postgres, MySQL, MariaDB, SQLite and Cloudflare D1: typed queries with `db.From[T]()`, SQL text that has to be a constant, no dependencies |
| [goichi-examples](https://github.com/goichi-dev/goichi-examples) | Runnable examples, one per protocol, plus every protocol on one port |
| [skills](https://github.com/goichi-dev/skills) | Agent skills for writing Goichi apps with Claude Code or Codex, every example compiled in CI |
| [goichi-bench](https://github.com/goichi-dev/goichi-bench) | REST benchmark against fiber, atreugo, gin and Laravel for Go, goichi-rs against axum and actix-web, and the regression gate for Goichi |
| [goichi-probes](https://github.com/goichi-dev/goichi-probes) | Attacks on Goichi from the outside: request smuggling, path traversal, forged headers, races and fuzzing, run every night against `master` |
| [thai-lunar](https://github.com/goichi-dev/thai-lunar) | Thai lunar calendar (ปฏิทินจันทรคติไทย) for Go: Gregorian to ข้างขึ้น/ข้างแรม and back, Buddhist holy days, no dependencies |
| [goichi-rs](https://github.com/goichi-dev/goichi-rs) | Experimental: Goichi's ideas in Rust, on hyper and tokio or as a Cloudflare Worker |

## Performance

On the latest [goichi-bench](https://github.com/goichi-dev/goichi-bench) run,
Goichi served the most requests per second of atreugo, fiber, Goichi, gin and
Laravel for Go on all six scenarios: level with fiber on two, about 5–14% ahead on the
rest, and 58–73% ahead of gin. Measured as server CPU per request it still costs
about 1 µs more than fiber on the simplest route, the price of its safe defaults
(server timeouts and security headers), not of its router. Later releases are
checked against those tables and leave them standing. goichi-rs is close to
axum, ahead in some rounds and behind in others, and behind actix-web. The
benchmark explains how it measures, how much of the result is noise, and how to
reproduce it.

Everything here is MIT licensed. Goichi is at `v0.x`, so its API may still
change between minor versions.
