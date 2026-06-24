# File catalog contract (v0 / D1a)

v0 of the standard is **static**. Valid manifests are placed in a **file
catalog** — no host, no runtime, no registry yet.

## Layout

```
presets/
  index.yaml                 # catalog index (lists the entries below)
  <id>/
    specialist.yaml          # one Specialist manifest (kind: Specialist)
    crew.yaml                # one Crew manifest      (kind: Crew)
    connector.yaml           # one Connector manifest (kind: Connector)
```

- A valid manifest lives at `presets/<id>/<kind>.yaml`, where `<kind>` is the
  lowercase manifest kind (`specialist` / `crew` / `connector`).
- `presets/index.yaml` is the catalog index over those entries.
- The standard's own reference manifests additionally live under
  `standard/examples/` and must stay schema-valid.

## What v0 (D1a) checks — static only

- Schema validity per `kind` (`specialist` / `crew` / `connector`).
- Resolution of `skills` / `connectors` / `specialists` refs as **format**
  (`id@semver` or a path) — existence/registration is **not** required here.
- A `permissions` lint (`allowed` and `denied` are lists; they merge **under**
  the team policy as a denied-union, per §9).

Run the validator with:

```sh
python3 scripts/validate-standard.py
```

## Deferred to D2 (needs the host runtime)

- **Host import/register**: dependency resolution (skills, connectors,
  specialists inside a Crew), `id@version` conflicts, register into the host
  catalog.
- **`required_capabilities` coverage** against available `RuntimeProfile`s.
- **Live MCP smoke** of a Connector.

Later (Marketplace, M2.4/M3): package signing, eval-on-publish, public registry.

## Role tokens — convention (v0, open)

`role` в манифестах стандарта (Specialist `spec.role`, Crew `specialists[].role`,
catalog `role`) — это **role-токен**. Канонический токен берётся из Specialist'а
(напр. `product_owner`). Артефакт-идентификаторы (`id`, `path`, `ref`, имена файлов)
используют **kebab-case** (`product-owner`, `product-owner@^0.1`).

> **Open (D1c).** Сейчас в репозитории сосуществуют snake_case role-токены стандарта
> (`product_owner`) и kebab-роли legacy v1-preset dev-team (`tech-lead`, `pm-bot`).
> Смешение допустимо как bootstrap; стандарту нужно явное правило (snake_case vs
> kebab) или alias-map для role↔artifact-id. Решается отдельной standard-задачей
> (не блокер D1c).
