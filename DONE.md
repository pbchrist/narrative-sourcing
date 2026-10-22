# Done means

A change is done only when all of these are true, and someone other than the builder checked them:

1. `./.venv/bin/python -m pytest tests -q` passes.
2. All four `node tests/js/*.test.js` checks pass (sendable_guard, linkedin_paste, bench_lift, endpoint_guard).
3. If the change affects output: it was run on a real profile (LinkedIn PDF export) and someone read the brief. Every claim quotes the source and there is no sendable text.
4. If `docs/example.json` changed: the gate counts (survival, invented quotes, unsupported claims, sendable trips) are in the PR.
5. It is one PR, Patrick said yes, and the PR says what was verified and how, and what was skipped.
