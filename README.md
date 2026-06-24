# VimCrew Open Standard (v0)

> **Canonical public repository.** This is the home of the VimCrew Open Standard
> (`github.com/vimcrew/vimcrew-open-standard`). It was bootstrapped inside the
> VimCrew repo and extracted here (with history) in US-D1a.4.2, after the standard
> was exercised by real consumers (Product Owner Specialist, dev-team Crew, a
> 1BClub manifest). The VimCrew repo now consumes it as a versioned **git
> submodule** at path `standard/`.

The **VimCrew Open Standard** is a portable, public contract that lets
third-party projects and teams author **Specialists**, **Crews** and
**Connectors** that import into VimCrew (VimCrew teams are branded "crews").

The decision record and manifest contracts live in the VimCrew repo:
[ADR-0008](https://github.com/vimcrew/vimcrew/blob/master/docs/product/adr/ADR-0008-specialist-team-authoring-standard.md).

## Folder structure

```
.                # repository root (mounted at standard/ inside the VimCrew repo)
  specialist/   # JSON Schema + spec of the Specialist manifest
  crew/         # JSON Schema + spec of the Crew (team) manifest
  connector/    # JSON Schema of the Connector manifest (MCP plugin to external services)
  common/       # transport conventions (mcp-conventions) + REFERENCE to the host verdict contract
  examples/     # reference Specialists / Crews / Connectors (must be schema-valid)
```

## What the standard owns (and what it does NOT)

Each contract has exactly one owner — this is how drift is avoided (ADR-0008):

- **Packaging** (Specialist/Crew/Connector manifests) and **MCP transport
  conventions** (idempotency, request/response envelope, error-envelope) — owned
  by **the standard** (`common/` + schemas).
- **Verdict vocabulary** (result semantics) — **host contract, owned by VimCrew
  (§10 of the TZ)**. The standard only **references** it by version
  (`vimcrew.dev/host/verdict@M2.1`); it does **not** redefine or mirror the
  verdict enum/fields. See [`common/verdict.md`](common/verdict.md).

## Versioning

The standard follows **SemVer**. `apiVersion` is pinned to `vimcrew.dev/v0`
during bootstrap. Breaking changes to a manifest contract or to a Specialist's
I/O bump the **major** version; the same manifest is the input for the
Marketplace (M2.4) without a format change.

## v0 scope (ladder step D1a)

v0 is **static only**:

1. Static JSON Schemas for `Specialist`, `Crew`, `Connector`.
2. A static validator (`scripts/validate-standard.py` in the VimCrew host repo).
3. A **file catalog** contract (see [`catalog.md`](catalog.md)).

Host import/register, `required_capabilities` coverage against a `RuntimeProfile`,
and live MCP smoke tests are **deferred to D2** (they need the host runtime).
