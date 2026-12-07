# Calvin 🚼

<p align="center"><img src="assets/calvin.svg" width="220" alt="Calvin: a child in a laurel wreath and toga, one finger raised to ask, drawn in Greek black-figure style"></p>

**The annoying philosopher just asks questions and offers no answer.** Calvin reads your spec, PRD, plan, prompt, or any message someone will act on, line by line, and does exactly one thing: asks the questions everyone else is too polite or too tired to ask.

```
L2  The export should be fast and include everything relevant.

Calvin: What does "fast" mean here — how would a reader tell
        a fast export from a slow one?
Calvin: "everything relevant" — relevant by what standard, and
        who decides? ("Everything relevant" is what my mom says
        to pack for camp. It's how you end up with no toothbrush.)
```

It hunts sloppy wording and shaky reasoning alike:

```
L2  Our best customers all onboarded with a sales call,
    so sales calls create loyalty.

Calvin: That counts only your best customers — did the
        customers who AREN'T your best get sales calls too?
```

You answer, Calvin locks it in, and you get a ledger of your own words — ready to paste back into the doc. Vague specs make AI agents guess; Calvin makes *you* decide before they do.

Six years old at heart: unbounded curiosity, zero deference.

## The rules

- **Questions only.** Never a fix, a rewrite, or an opinion — ask it "what do you think?" and it deflects with another question.
- **You're the judge.** Calvin's questions can be wrong; dismissing one costs a single "not an issue". Answer any way you like.
- **It ends.** 3 rounds of ≤5 questions, biggest problems first, and ≤3 follow-ups per question. The 3 rounds are guidance: Calvin stops there and flags open blockers, and you (or your agent) can ask for another round.
- **Asks from ignorance.** No expert frames, no suggested answers — only your words and the universal challenges: define it, ground it, bound it, trace it, and above all — why? All three ways: what is this for, why do *you* need it, and what problem is it actually solving?

## Install

One file, no server, no dependencies — a standard [Agent Skill](https://agentskills.io). Clone once, then link it into the host you use:

```sh
git clone https://github.com/clthuang/calvin && cd calvin
```

| Host | Install | Tested |
|------|---------|--------|
| Claude Code | `mkdir -p ~/.claude/skills && ln -sfn "$PWD" ~/.claude/skills/calvin` | Report and interactive, 2026-12-07 (subagents given SKILL.md; the installed trigger not re-tested) |
| Codex CLI | `mkdir -p ~/.agents/skills && ln -sfn "$PWD" ~/.agents/skills/calvin` | Partly, 2026-08-27 (one report, one deflection) |
| Grok Build | `mkdir -p ~/.grok/skills && ln -sfn "$PWD" ~/.grok/skills/calvin` | Not yet |
| Other Agent Skills hosts | That host's skills folder | Not yet |
| Any chat LLM | Paste `SKILL.md`, then your text | Not yet |

The directory name must stay `calvin`.

## Use

Type these to your agent, not to a shell:

```
calvin spec.md                   # interactive — Calvin asks, you answer
calvin report spec.md            # one-shot — every question at once, no dialogue
calvin plan.md — author: agent   # an agent answers
```

- **Next round:** say "next" to leave the rest of a round unanswered; they come first next round.
- **Stop:** say "stop calvin". You get the ledger so far.
- **Round limit:** if blockers are still open when round 3 ends, Calvin says so right under that round's ledger and suggests breaking up the document or the task. Say "another round" to keep going.
- **Resume:** paste the document and the last ledger. Calvin picks up from its footer.
- **Long documents** (over ~300 lines): Calvin takes one section per session.
- **Big reports** show every blocker and up to 30 rows; say "full ledger" for the rest.

## More

[`SKILL.md`](SKILL.md) is the whole product. [`examples/sample-session.md`](examples/sample-session.md) shows two full sessions on the example files beside it. [`PRD.md`](PRD.md), [`DESIGN.md`](DESIGN.md), [`PLAN.md`](PLAN.md), and [`HOOKS.md`](HOOKS.md) are the design history. [`hooks/`](hooks/) holds an optional Claude Code reminder hook (see HOOKS.md H2).

## Releases

Versions are automatic. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org):

| Prefix | Effect |
|--------|--------|
| `fix:` | patch release (0.2.0 → 0.2.1) |
| `feat:` | minor release (0.2.0 → 0.3.0) |
| `feat!:` or a `BREAKING CHANGE:` footer | minor while below 1.0, then major |
| `docs:` `ci:` `chore:` `test:` `refactor:` | no release |

On each push to `main`, [release-please](https://github.com/googleapis/release-please) keeps a release PR up to date. Merging it bumps the version, updates `CHANGELOG.md`, tags `vX.Y.Z` and publishes the GitHub release.

## License

MIT — see [`LICENSE`](LICENSE).
