<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chanx-dev/chanx.dev/main/assets/brand/chanx-wordmark-dark.svg">
    <img alt="chanx" src="https://raw.githubusercontent.com/chanx-dev/chanx.dev/main/assets/brand/chanx-wordmark.svg" height="56">
  </picture>
</p>

**Typed WebSockets that speak the same protocol in Python, TypeScript, Go
and Rust.** Declare
each message once and get routing, validation, broadcasts, AsyncAPI docs and typed
clients. Every implementation puts the same frames on the wire, so they talk to each
other. More at [chanx.dev](https://chanx.dev).

| Project | Language | Docs | Install |
| --- | --- | --- | --- |
| [chanx](https://github.com/chanx-dev/chanx) | Python (Django Channels, FastAPI, ASGI) | [python.chanx.dev](https://python.chanx.dev) | `pip install "chanx[fast_channels]"` |
| [chanx-js](https://github.com/chanx-dev/chanx-js) | TypeScript (Node, Bun, Deno, browsers) | [js.chanx.dev](https://js.chanx.dev) | `npm install @chanx-js/server` |
| [chanx-go](https://github.com/chanx-dev/chanx-go) | Go (net/http, chi, gin, echo, Fiber) | [go.chanx.dev](https://go.chanx.dev) | `go get go.chanx.dev/v2` |
| [chanx-rs](https://github.com/chanx-dev/chanx-rs) | Rust (axum, actix-web, warp, poem, salvo, Rocket, hyper) | [rs.chanx.dev](https://rs.chanx.dev) | `cargo add chanx chanx-axum` |
| [chanx-kit](https://github.com/chanx-dev/chanx-kit) | Ready-made components for chanx | [kit.chanx.dev](https://kit.chanx.dev) | `uvx copit add @chanx-kit/notification` |

Writing another implementation? Start with the
[protocol spec](https://python.chanx.dev/en/latest/protocol.html).
