# Verdict — host contract (NOT owned by the standard)

The **verdict vocabulary** (result semantics: the enum and its fields) is a
**host contract owned by VimCrew**, defined in §10 of the TZ
([`../../docs/product/02-tz.md`](../../docs/product/02-tz.md)).

The standard **does not** define, list, or mirror the verdict enum/fields. It
only **references** the contract by version so that authors can pin against it:

> **Reference (non-normative):** `vimcrew.dev/host/verdict@M2.1` → VimCrew §10.

This is the value a Specialist/Connector puts in `spec.verdict_contract` (or that
a Specialist with `io.emits_verdict: true` implicitly targets). For the actual
enum, fields, and validation rules, consult VimCrew §10 — that is the single
source of truth. Local implementations (e.g. `1bclub/vimcrew-services-common`)
pin this version; they are not the owner either.
