# MCP transport conventions (`vimcrew.dev/common/mcp-conventions@v0`)

These conventions are owned by the **VimCrew Open Standard**. They cover the
**transport layer only** — how a Connector and its caller exchange MCP messages.
They do **not** define result semantics.

> **Ownership boundary.** Mapping a tool result or an error onto a **Verdict** is
> **NOT** defined here. The verdict vocabulary is the **host contract, owned by
> VimCrew (§10 of the TZ)**. See [`verdict.md`](verdict.md). The standard only
> references it by version (`vimcrew.dev/host/verdict@M2.1`).

## 1. Idempotency by `request_id`

Every tool call carries a client-generated `request_id` (a stable string, e.g. a
UUID). The Connector **MUST** treat repeated calls with the same `request_id` as
the same logical request:

- A retried call with a previously seen `request_id` returns the **same**
  response that was produced for the first call (or the in-flight result), and
  must **not** repeat any side effect.
- `request_id` is unique per logical request, not per attempt.

## 2. Request / response envelope

All tool calls and responses share a stable envelope. Domain payloads live under
`params` (request) / `result` (response).

Request envelope:

```json
{
  "request_id": "0f9c…",
  "tool": "rank_ideas",
  "params": { "...": "tool-specific input" }
}
```

Success response envelope:

```json
{
  "request_id": "0f9c…",
  "ok": true,
  "result": { "...": "tool-specific output" }
}
```

The `request_id` in the response **MUST** echo the request's `request_id`.

## 3. Error envelope

On failure the response uses the **error envelope** (never a bare string, never a
transport-level exception leaking to the caller):

```json
{
  "request_id": "0f9c…",
  "ok": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "human-readable, non-secret summary",
    "retryable": false,
    "details": { "...": "optional, structured" }
  }
}
```

- `code` — stable, machine-grep-able string (SCREAMING_SNAKE_CASE).
- `message` — human-readable; must not leak secrets.
- `retryable` — whether the caller may retry (with the **same** `request_id`).
- `details` — optional structured context.

The error envelope is a **transport** artifact. **It is not a Verdict.** Turning
`ok: false` (or `ok: true` + `result`) into a host Verdict is the host's
responsibility (VimCrew §10) — see [`verdict.md`](verdict.md).
