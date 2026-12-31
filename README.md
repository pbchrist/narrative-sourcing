# narrative-sourcing

**[Open the live Narrative Sourcing app](https://pbchrist.github.io/narrative-sourcing/)**. This is a public repository, with the browser application hosted on GitHub Pages from `main/docs`. You can also serve `docs/` locally with `python3 -m http.server -d docs` and open the printed address. Running an analysis requires a compatible model endpoint; the hosted page itself is accessible without installing the project.

AI outreach doesn't work anymore. Recruiters use AI to write
personalized messages at scale, candidates recognize them on sight and
ignore them, so recruiters use more AI to make the personalization more
convincing, and candidates get better at ignoring it. The loop is
broken.

But reading a profile deeply enough to write something real takes 20
minutes a candidate, and you have 50 candidates. So the choice is
between outreach that gets ignored and outreach you don't have time to
write.

This tool says: the reading is the part the machine can do. The writing
has to stay human because that's the part that can't be faked. Give the
recruiter a brief that's actually grounded in the person's history,
sourced so it can't be invented, and the message they write from it will
read like it came from someone who paid attention — because it did.

No install. A GitHub username or a pasted profile in, the career arc out — with
every claim quoting the source word for word, and a graph of the arc you can
turn. Runs in your browser against a model you choose.

**Does the rule actually do anything?** I ran the ablation and
[wrote up the result](docs/evidence.html),
including the part where the effect is smaller than I expected and not
statistically significant. The grading is done by the same deterministic check
the product ships. No model judges it, including me.


Every AI sourcing tool scores candidates against a job description like a
resume is a bag of keywords. It isn't. It's a plot with the connective
tissue removed.

This is a small, honest experiment: extract a candidate's actual career
arc (what they've been reaching for, what they left, what tension their
next move would resolve), score whether a given role genuinely continues
that story, and hand a recruiter a brief to write a real message from.

It does not send messages. It never will, on purpose. This tool's job is
insight, not sentences.

See `docs/DESIGN.md` for the full spec and `docs/PRINCIPLES.md` for the
rules that keep this from turning into another confident-sounding
bullshit generator.

## Status

v1 pipeline is implemented end to end: `intake -> story -> fit -> brief`.
Paste a candidate profile and a job description in, get one human-gated
brief out. No scraping, no batch mode, no auto-send.

    python -m src.cli --profile profile.pdf --role jd.txt \
        --title "Founding Engineer, Platform" --name "Riley"

`--profile` takes a `.txt` or a LinkedIn PDF export (detected by magic
bytes, so an export saved without an extension still works). Export
furniture — contact blocks, skill lists, page footers — is stripped
before extraction. Run with `--show-stripped` on your first real export
to see exactly what was removed; the strip rules are written against the
usual export shape and that is how you find out where they guess wrong.

The most important thing the stripper removes is **recommendations**. A
colleague's praise is verbatim text in the export, so it passes evidence
verification cleanly and would be attributed to the candidate's own
self-narrative — a *verifiable* false attribution, which nothing
downstream can flag. Principle 1 rests on the candidate's own words, so
third-party voice never reaches the model.

Known limitation: a very short headline ("Engineer") is lost along with
the skills block, because it is indistinguishable in shape from a skill
tag. A long narrative headline survives, which is the case that carries
signal.

Job history is the most important input. Departures and pursuits are
inferences about transitions, so they only exist in the sequence of
moves; paste the About section alone and you will get a throughline with
almost nothing under it, and a confidence score that says so.

The principles in `docs/PRINCIPLES.md` are enforced in code, not just
asserted:

- every cited quote is verified verbatim against the profile text, and
  beats that fail are dropped (rule 1)
- arc confidence is derived from what survived verification, never read
  from the model, and low confidence is injected into the brief's
  cautions with the number visible (rule 2)
- a guard rejects any brief field containing salutations, sign-offs or
  second-person pitch, so no sendable text can leak out (rule 3)
- a verdict is withheld when the arc is too thinly evidenced, even if
  the model offered one (rule 4)

Run the suite with `pytest`. It is fully offline; no test touches the
network.

## Stack

Python, local inference via llama.cpp / Qwen (see `src/common/llm.py`
for the swappable backend interface).

## Building this

Built with an agentic development workflow using the Superpowers
plugin: brainstorming, then planning, then test-driven implementation,
then review, per task. Start any session by pointing the agent at
`docs/DESIGN.md` and `docs/PRINCIPLES.md` and let it plan from there.

## License

Source available under the [PolyForm Noncommercial License 1.0.0](LICENSE).

Read it, run it, learn from it, use it for personal or nonprofit work. Using it
inside a commercial recruiting operation, reselling it, or white-labeling it
requires a separate commercial license. Ask me: patrick@iconic.onl
