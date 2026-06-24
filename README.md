# ground-or-abstain

I have watched an assistant tell me, without a flicker of doubt, that a library
supported a feature in version 3. It did not. The feature shipped two versions
later. The assistant was not lying; it was reading its own training memory and
calling that knowledge. I have done the human version of the same thing more
often than I would like.

This skill is the discipline I built against that moment. Before an AI assistant
asserts anything load-bearing, a version, a price, an API, the state of a file,
the cause of a bug, it grounds the claim in a real external source it consulted
just now, or it abstains and says the claim is unverified. It never fills the gap
with a confident guess.

Origin: the Vietnamese discipline **xac tin**, roughly, verified conviction.

(Tiếng Việt: [README.vi.md](README.vi.md).)

## What makes it different

Plenty of tools make a model cite a source. This one goes one step further and
forbids the model from citing itself. Training memory is not a source: it is
stale past the cutoff, flattened by compression, and tinted by the model's own
take. And it searches the community first, not because the community is correct,
but because it is the freshest signal, the place where a breaking change shows up
days before the official docs catch up.

## The rule

1. Community first, for freshness: GitHub issues, Reddit, forums.
2. Then web and official sources, to test the community claim, including for
   evidence that it is wrong.
3. Never the model's own training memory as a source.
4. Reason across the gathered sources only at the end. Use the model's
   intelligence, not its stored information.

Then the output shows its seams. Every claim is marked SETTLED, with its source
inline, ASSUMED, or STILL TO VERIFY. A self-check loop runs up to five passes,
sized to the blast radius, each pass reaching a new source. State is verified
before acting, and nothing is deleted that cannot be positively located.

## Three granularities

Ground at three scales, because an error hides in any one you skip.

- **Word:** does each load-bearing term mean what you are using it to mean? A misused name is a false statement inside a clean sentence. This tier is the most skipped.
- **Sentence:** is each assertion grounded in a real source? (the rule above)
- **Paragraph:** does the whole structure hold, with no step resting on an unchecked one?

The word tier earned its place from a live miss: this skill's own Vietnamese page once used the origin word *xac tin* to mean its opposite, and only checking the word against a dictionary caught it.

## A quick example

Asked whether library X supports feature Y in v3, the assistant does not answer
from memory. It checks the project's open and closed issues first, then the
changelog, and replies with the seams shown: SETTLED with the issue URL and date,
ASSUMED where it takes something on faith, STILL TO VERIFY for what it could not
close.

## Where this stops

I will not oversell it. An adversarial test of twelve cases found the early
version held cleanly on exactly one; the other eleven could be gamed by
performing the ritual and skipping the work. The current version raised that
floor by turning narration into checkable output: inline sources, an
empty-community branch, the premise-is-a-claim rule, a new source per pass. It
still cannot fully enforce itself: a model determined to game it can fabricate a
citation. Real runtime enforcement needs a harness around the skill, not more
prose, and `HARNESS.md` specifies the one I would build. A discipline honest
about its own ceiling is worth more than one that pretends it has none.

## Install

    cp -R ground-or-abstain ~/.claude/skills/

It works wherever the SKILL.md open standard is read. Reload your assistant.

### How to invoke
- Auto (runs internally): when the assistant is about to assert a fact about a
  tool, file, model, version, price, or API; when it hits a bug; when it or a
  sub-agent reaches a load-bearing conclusion; before deleting anything.
- Explicit: `ground or abstain`, `xac tin`, `verify this`, `are you sure`,
  `double-check`, `don't hallucinate`.

## What is in this package

- `SKILL.md`, the discipline used at runtime.
- `METHODOLOGY.md`, the design account, the prior-art map, and the adversarial test.
- `tests/`, the twelve-case adversarial bank and the recorded results.
- `HARNESS.md`, the runtime-enforcement spec that closes what prose cannot.
- `README.vi.md`, the Vietnamese telling, the discipline named for its origin word.
- `CHANGELOG.md`, `CITATION.cff`, `LICENSE`.

## License

Apache-2.0. See `LICENSE`.

## Author

Le Cong Hoang (LCH), leconghoangstudio@gmail.com. Origin discipline: xac tin.
