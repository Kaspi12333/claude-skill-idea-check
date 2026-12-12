# idea-check

A Claude Code skill that vets an idea before you spend time or money on it.

Author: Itamar Kaspi ([@Kaspi12333](https://github.com/Kaspi12333))

## What it does

Four steps, one pipeline:

1. **Grill.** A grilling skill interviews you about the idea until nothing is left assumed.
2. **Neutral brief.** Claude writes a half-page proposal in neutral third person. You approve it.
3. **Council.** A 4-member council of Claude agents judges the brief: Skeptic, Target User, Researcher, Pragmatist.
4. **Verdict.** You get Go, Change, or Drop, with scores, the strongest counter-argument, kill criteria, and one small test for this week.

## Why

One model agreeing with you is flattery, not checking. This skill strips enthusiasm words from the brief, gives the judges adversarial roles and different models, and always shows you the best argument against your idea.

## Requirements

- Claude Code.
- The [claude-council](https://github.com/amgadelgamal/claude-council) skill installed (a separate project, not bundled here).
- A grilling skill (any skill that interviews you about a plan works).
- Uses Claude Code's Workflow tool if available; otherwise falls back to four parallel agents (no peer review).

Tested with claude-council as of December 2026.

## Install

Copy the `idea-check` folder into your skills folder.

- Windows: `%USERPROFILE%\.claude\skills\idea-check\` (PowerShell: `$env:USERPROFILE\.claude\skills\idea-check\`)
- Mac / Linux: `~/.claude/skills/idea-check/`

For one project only, copy it to `.claude/skills/idea-check/` inside that project. Install claude-council the same way, following its README. Restart Claude Code.

## Usage

Say "idea check", "check my idea", "is my idea any good", or type `/idea-check`. Answer the grilling questions, approve the brief, and wait for the verdict. Say "full council" to add anonymous peer review (more tokens; Claude asks you first).

## Cost

Rough estimates, not guarantees:

- Quick (default): about 50-100K tokens.
- Full (adds peer review): about 100-200K tokens.
- Grilling and the final verdict are extra.

## What I changed from plain claude-council and why

- **Neutral third-person brief.** The council sees "a proposal", never "my idea". This aims to reduce flattery bias.
- **Adversarial roles.** Skeptic (pre-mortem), Target User (new), Researcher and Pragmatist re-scoped to the proposal.
- **Mixed models** (opus, sonnet, haiku) instead of the default 4x opus. It costs less and members share fewer blind spots.
- **Forced honesty.** Every member must name the strongest reason to drop the idea, give 1-5 scores (value, feasibility, cost, risk), and state a kill criterion.
- **Verdict always shows the counter-argument**, even on Go.
- **No filesystem exploration.** Members judge only from the brief.
- **Cost gate.** The skill states the cost and waits for your approval before running the council.
- **Researcher privacy.** Researcher is told to keep personal names and private details out of web searches.
- **Pre-council gates.** A grilling step and a brief-approval gate run before the council.

## Limitations

All council members are Claude, the same model family. Treat the result as a strong second opinion, not truth. The Researcher uses web search; check its sources yourself.

## Credits

- [claude-council](https://github.com/amgadelgamal/claude-council) by amgadelgamal (MIT). idea-check runs on its workflow script. It is a dependency and is not copied here.
- Uses the "grilling" skill by Matt Pocock (https://github.com/mattpocock/skills, skills/productivity/grilling), MIT License, Copyright (c) 2026 Matt Pocock. idea-check calls it by name and does not copy its text; any grilling skill works.

## License

MIT, see [LICENSE](LICENSE).