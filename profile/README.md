# Cardea

**Secure sandboxes and a policy gateway for AI agents.**

Cardea runs each agent session in its own microVM — no access to your file
system, no API keys — and routes its network through a gateway that enforces
your rules, adds the credentials it needs, and records every call.

- **Sandbox** — one disposable microVM per session. The agent brings its own
  harness and tools; nothing outlives the session.
- **Gateway** — a drop-in LLM proxy: PII redaction, OPA policy rules, call
  tracing, and agent identification, with no client changes.
- **Platform** — sessions, policies and traces in one place.

## Start here

- [**cardeahq.com**](https://cardeahq.com) — what Cardea is, how it works, and a
  demo
- [**cardea-gateway**](https://github.com/cardeahq/cardea-gateway) — the
  open-source gateway, in Go, Apache-2.0
- [**Request a pilot**](https://cardeahq.com/#pilot) — Cardea is in early
  access

## Repositories

| Repository | What it is |
| --- | --- |
| [cardea-gateway](https://github.com/cardeahq/cardea-gateway) | LLM gateway in Go: PII filtering, OPA policies, tracing, agent identity |
| [website](https://github.com/cardeahq/website) | Source of [cardeahq.com](https://cardeahq.com) |

The sandbox and platform source are private for now. The Gateway is public and
open to contributions — see [CONTRIBUTING.md](https://github.com/cardeahq/cardea-gateway/blob/main/README.md#contributing)
and [Discussions](https://github.com/orgs/cardeahq/discussions).

Built in France, hosted in the EU. Open source.
