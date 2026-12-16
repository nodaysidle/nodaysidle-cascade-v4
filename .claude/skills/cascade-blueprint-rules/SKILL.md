---
name: cascade-blueprint-rules
description: Use when changing how Cascade V4 validates, settles or schemas a provider blueprint (src/compiler.ts, src/schema.ts, settleBlueprint, providerSchemaFor, platform needs, feature links, Waybar bar-only keys).
---

# Blueprint validation rules

- The provider supplies product meaning only. IDs, files, owners, contracts, phases, tasks and Markdown are local deterministic code.
- Declared fields, not prose, link features to data, services, platform needs and surfaces.
- `filesystem` is never a provider platform need; file access comes from `userFileAccess` and document data objects.
- Reject duplicate names, unused platform needs, unsupported capabilities and unrequested features. Never silently drop or dedupe provider content. The only exceptions are the two cases `settleBlueprint` (`src/compiler.ts`) settles before the checks run, because the compiler can decide them without reading prose: identical Waybar label or threshold copies stay on the one feature that shows the reading, and a `scheduledNotification` with no schedule is cleared when no feature uses notifications. Copies that differ are still rejected.
- Bar-only feature keys (`systemSource`, `thresholds`, `labelTemplate`, `unit`, `valueDecimals`) are offered to the provider only for the Waybar preset (`providerSchemaFor` in `src/schema.ts`).
