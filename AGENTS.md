# ExKit

Elixir client for the [Kit](https://kit.com) (formerly ConvertKit) **v4** API —
the pieces a website needs to funnel signups into a Kit audience: upserting
subscribers, adding them to a form, tagging and untagging, reading subscriber
state, unsubscribing, and reacting to events via webhooks.

Same style as the sibling clients: Req + Jason, a small client struct,
`{:ok, _}` / `{:error, _}`, `Req.Test`-backed tests.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

