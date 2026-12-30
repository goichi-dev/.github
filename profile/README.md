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
rate limits, cached responses and idempotency keys shared through Redis. It
also sends Web Push notifications, straight to the push service of each browser,
and keeps a record of every request in MongoDB, with secrets masked.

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

## On Cloudflare Workers

The same routes and middleware run as a Cloudflare Worker, in Go and in Rust, with
what an app needs around them:

| | |
|---|---|
| D1 | queries into your own types; the text of a query is a constant, so no input becomes SQL |
| R2 | store files and send them, with uploaded HTML kept from running on your site |
| Queues and cron | work after the answer and on a schedule, each message tried again on its own |
| Durable Objects | WebSockets that sleep between messages, sent to by user or by role |
| Web Push | notifications while no page is open |
| Rate limits, static files, calls to other servers | with the bindings of Cloudflare, and only the hosts you name |

For a new Worker look at [goichi-rs](https://github.com/goichi-dev/goichi-rs) first: a small
JSON API with two D1 queries took 2 ms of CPU for the median request there, and the free
plan allows 10. A Go program takes more than that to start. The
[shop example](https://github.com/goichi-dev/goichi-examples#shop-goichi-rs-on-cloudflare)
puts them together and runs on your machine without an account.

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
