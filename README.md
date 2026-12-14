# X Opinion Writer V2

An Agent Skill for writing original X posts in your own voice. It drafts only; no X login or paid API is required. V2 is the name of this expanded edition; the research corpus from the earlier release is preserved.

## Install

```sh
npx skills add catalystberry842-alt/x-opinion-writer -a codex
```

Omit `-a codex` to choose another supported agent. For a manual install, keep `SKILL.md`, the `guide-*.md` references, `validation.md`, and the research documents together inside an `x-opinion-writer` directory in the agent’s skills directory. Copying just `SKILL.md` omits the supplementary instructions.

Try: “Use $x-opinion-writer. Make this announcement an Extended X post. The company tested short clips; my take is that offline work matters more than its demo polish. Preserve that distinction.”

## What changed

- Fifteen writing modes, including breaking news, sponsored drafts, satire, technical analysis, and extended commentary.
- Four lengths: Micro (1–2 sentences), Standard (60–120 words), Extended (120–220 words), Essay (220–450 words).
- Adjustable voice without imitation. Sentence case is the default in every mode, including casual replies.
- Dedicated news, long-form, language and editorial checks that load when needed.

## Research and validation

- [Original comparative study](comparative-study.md) and [original evidence index](evidence-index.csv): 329 indexed posts; not a measure of engagement or a guarantee of complete account histories.
- [V2 corpus audit](guide-research.md): adds analysis and describes which data is unavailable.
- [Matched tests and human-readable outputs](validation.md): baseline and V2 drafts on the same seven synthetic briefs, with limitations.
- [Original writing instructions](original-skill.md): preserved for comparison; V2’s casing rules take precedence.
- [Changelog](CHANGELOG.md)
