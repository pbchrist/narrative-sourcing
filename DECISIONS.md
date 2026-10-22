# Decisions

Newest first. Each one stays decided until Patrick changes it.

- **2026-09-05 — Profiles come in as the LinkedIn PDF export only, never a page scrape** (scrapes twice returned partial careers, once half of Patrick's own). Source: commit 6646703, former `CLAUDE.md`.
- **2026-09-05 — Every gate is counted before a new `docs/example.json` ships.** Source: commit 6646703.
- **2026-09-05 — The no-sendable-text guard is enforced in the shipped app** (`scanSendable`), not just the Python. Source: commit f9e695e.
- **2026-08-21 — Known-good state tagged `stable-2026-08-21`.** Source: `STABLE-STATE-2026-08-21.md`.
- **2026-08-19 — Five principles:** evidence or it doesn't ship; confidence is surfaced, not smoothed; no sendable text in v1; ambiguity is a valid output; small real test cases over synthetic breadth. Source: commit ddd9c5d, `docs/PRINCIPLES.md`.
