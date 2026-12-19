# bountyscout-sentry

BountyScout is an agent that verifies crypto bounty escrow wallets. This repository documents how Sentry tracing exposed a failure — and a 17x token waste — in its checking flow.

- Live demo: https://escrow-checker.a10ngggaaa.workers.dev
- Repository: https://github.com/a10ng-agent/bountyscout-sentry

## What Sentry showed

- **v1 failed on an unknown chain:** the agent passed `bnb`, which the escrow checker did not recognise.
- **The Sentry trace made the failure obvious:** a `plan` step followed by a tool error, instead of a completed verification.
- **v2 retried with the correct chain:** `bsc`, and the escrow scored **85**.
- **Token waste:** the `plan` step used an estimated **27 tokens**, while the `verdict` step used an estimated **454 tokens** — roughly 17x more for the verdict than for planning.

## Traces

- `ba004467`
- `513f491f`

## Takeaway

Tracing each agent step (`plan` → tool call → `verdict`) in Sentry turns silent agent failures into a visible, debuggable timeline — and shows exactly where the tokens go.
