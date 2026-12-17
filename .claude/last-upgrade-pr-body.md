## Upgrade delivery

Auto-composed from `.claude/last-upgrade-delivery.json` at delivery time — this body describes exactly the merged content.

- Variant: co-abap
- Template: 0.32.2 → 0.34.0
- Delivered: 340 file(s) at 2026-12-17T03:03:08.571Z

### Delivery footprint

- scripts/ — 111 file(s)
- .claude/ — 32 file(s)
- .gemini/ — 32 file(s)
- .agents/ — 31 file(s)
- .codex/ — 31 file(s)
- skills/ — 31 file(s)
- .hermes/ — 30 file(s)
- (root) — 13 file(s)
- docs/ — 13 file(s)
- procedures/ — 7 file(s)
- schemas/ — 6 file(s)
- .github/ — 2 file(s)
- agents/ — 1 file(s)

### Decisions

- INFO: 319 / WARN: 152 / ERROR: 1

**Unresolved ERROR dispositions** (CONFLICT/TOMBSTONED: delivery skipped, project copy preserved; BEHAVIOR_REGRESSION: delivered, new sibling-test failure):
- `CLAUDE.md` (MERGE) — adapted skeleton section replace BLOCKED by the instruction-region census (4 line(s)) — delivery SKIPPED, project copy preserved (non-zero exit at completion) — proceed with --disposition adopt-template[=glob], or port the content template-side per the adjudicated-port procedure (sync-overwrite-policy design §6): land it inside a managed zone or skeleton-registry section with a version bump

_Full inventory: `.claude/last-upgrade-delivery.json` (dev-sync Step 3.9 auto-E5 diff attribution; ERROR dispositions block auto-E5 until resolved)._
