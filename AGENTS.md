# AGENTS.md — narrative-sourcing

The one rules file for any AI working here (Claude, Hermes, Grok Bot, ChatGPT). `CLAUDE.md` only points here.

## What this is

A recruiter pastes a résumé or LinkedIn profile and gets the connective tissue for a message worth sending: what the person left, what they are reaching for, what is unresolved. Every claim quotes the source word for word; anything the model cannot quote is deleted before the reader sees it.

Static site in `docs/`. Not hosted: the repo is private and GitHub Pages is off (last deploy 2026-09-08). Serve it locally with `python3 -m http.server -d docs`. The model is a Qwen box on Patrick's hardware behind a Tailscale funnel; `docs/endpoint.json` holds the URL. The worked example replays a saved run through the live gates, so the site works even when that machine sleeps.

## Run and test (all of them, before pushing anything)

```
./.venv/bin/python -m pytest tests -q     # use the venv (3.11); system python3 is 3.9 with no pytest
node tests/js/sendable_guard.test.js      # the no-sendable-text guard
node tests/js/linkedin_paste.test.js      # third-party voice in a pasted page
node tests/js/bench_lift.test.js          # the bench's string-sliced lift still resolves
node tests/js/endpoint_guard.test.js      # a stale endpoint.json cannot take the app down
```

## Where things live

`src/` (story, fit, brief, intake) · `docs/` (the site: `index.html`, `app.js`, `example.json`, `endpoint.json`) · `docs/PRINCIPLES.md` (five principles) · `docs/DESIGN.md` · `DECISIONS.md` · `DONE.md` · tag `stable-2026-08-21` (last known-good state). DECISIONS and DONE sit at the root so they never land on the Pages site.

## Hard rules

- **"Put a profile in" means the LinkedIn PDF export, never a page scrape.** Use the `linkedin-pdf` skill. Scrapes paginate and lazy-load and have twice returned a fraction of a career while looking complete.
- **Never call a profile thin, sparse or lacking material** unless that comes from a PDF extraction of reasonable length (8k–20k chars is normal).
- **A downloaded file that can't be read is not a failed download.** `~/Downloads` is unreadable to this process even though `ls` works; check Chrome's history DB before concluding anything.
- **Never push a new `docs/example.json` without counting the gates:** survival, invented quotes, unsupported claims, sendable-text trips. A run that deleted every claim looks healthy in JSON and renders as an empty page.
- **The tool never writes sendable text.** No salutations, sign-offs or second-person pitch (`scanSendable` in `docs/app.js`, `src/brief/guard.py`). Verbatim candidate quotes are exempt. If a change would let the tool write the message, the change is wrong.
- **Reporting:** say what was verified and how. "The tests pass" is not "I ran it on a real profile and watched the output." If something was skipped or blocked, say so in the same breath as the result.

## Workflow (every task)

1. **Ticket first.** 3–4 lines: what changes, and how we'll know it worked.
2. **Preflight.** Right branch, `git status` clean, venv present (`./.venv/bin/python`).
3. **One change = one branch = one PR.** Never push or merge to `main` without Patrick's yes.
4. **Builder doesn't grade its own work.** Proof = the checks in `DONE.md`, confirmed by someone else (QA bot or Patrick).
5. **Lasting decisions** go in `DECISIONS.md`, dated and sourced. A new rule replaces the old one; never stack.
6. **Stop when done.** No bonus refactors, no follow-on audits.
