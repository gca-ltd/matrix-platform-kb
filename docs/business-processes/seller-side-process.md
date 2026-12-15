# Seller-side process (Matrix MLS)

Canonical process, intake gates and Create with AI behaviour live in the Matrix MLS
repo: [`gca-ltd/matrix-atlas-mls` `docs/business-processes/seller-side-process.md`](https://github.com/gca-ltd/matrix-atlas-mls/blob/main/docs/business-processes/seller-side-process.md).

Platform decisions that amend it:

- [ADR-064](../architecture/decisions/ADR-064.md) — opportunity vs record ownership
- [ADR-069](../architecture/decisions/ADR-069.md) — five-stage board, Artifacts → Draft checklist, one-screen Create with AI
- [ADR-070](../architecture/decisions/ADR-070.md) — inventory feed workspace

**Create with AI (2 Dec 2026):** on New record (Property / Owner wants to sell/let) the
whole AI read runs on that screen (save, upload, import links, read, fill Draft, file
documents) with a step list; the finished Draft then opens at `?step=intake`. Update with
AI on a saved opportunity uses the same `readOpportunity` path. Draft attributes are
`DraftChecklist` (SIR workbook), not `IntakePropertyFields`.
