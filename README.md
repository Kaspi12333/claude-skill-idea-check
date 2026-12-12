# idea-check

A Claude Code skill that tests an idea before you spend time or money on it. First it grills you with questions until the idea is clear, then it scans the market for existing products, then a council of four AI judges with different roles reviews it and gives you a straight answer: **Go, Change, or Drop**, with the strongest argument against it and one small test you can run this week.

Author: Itamar Kaspi ([@Kaspi12333](https://github.com/Kaspi12333))

## Contents

- [What it does](#what-it-does)
- [How it helps](#how-it-helps)
- [When to use it](#when-to-use-it)
- [Requirements](#requirements)
- [Install](#install)
- [How to check an idea](#how-to-check-an-idea)
- [What I changed from plain claude-council and why](#what-i-changed-from-plain-claude-council-and-why)
- [Limitations](#limitations)
- [Credits](#credits)
- [License](#license)

## What it does

Five steps, one pipeline:

1. **Grill.** A grilling skill interviews you about the idea until nothing is left assumed.
2. **Market scan.** One web-search agent looks for existing products, competitors, free or cheaper alternatives, and real user complaints (up to 8 items).
3. **Neutral brief.** Claude writes a half-page proposal in neutral third person, including the scan results as "Existing alternatives". You approve it.
4. **Council.** A 4-member council of Claude agents judges the brief: Skeptic, Target User, Researcher, Pragmatist.
5. **Verdict.** You get Go, Change, or Drop, with scores, the strongest counter-argument, the closest existing alternative, kill criteria, and one small test for this week.

## How it helps

- **Grilling makes the idea clear first.** Most ideas fail on questions nobody asked. The grilling step asks them before anyone judges, so the council reviews what you actually mean, not a vague first draft.
- **Every judge knows the competition.** The market scan finds what already exists before anyone judges, so all four members argue with the competitors in front of them, not from the brief alone.
- **Honest judges, not cheerleaders.** One AI agreeing with you is flattery, not checking. The brief strips enthusiasm words, the judges get critical roles and different models, and you always see the best argument against your idea.
- **A next step, not just an opinion.** Every verdict ends with one small, cheap test that proves or kills the idea.

## When to use it

Use it when you have an idea for something you want to build or create, and you want to know if it is good before you put time or money into it:

- "I want to build a study site that quizzes students before their exams. Is it a good idea?"
- "I want to make an app that helps my team sort orders faster. Will people actually use it?"
- "I have an idea for a YouTube channel that explains school subjects in 5 minutes. Is it worth starting?"
- "I want to turn my side project into something I sell. Does it hold up?"

Skip it when there is nothing to judge:

- **A fact** ("When was the state founded?"): one right answer, no debate needed.
- **Making something** ("Write me a post"): that is a creation task, not a decision.
- **Processing** ("Summarize this article"): no judgment involved.

If you have already decided and only want someone to agree, the council will probably tell you things you do not want to hear. That is the point.

## Requirements

- Claude Code: the desktop app's Code tab, claude.ai/code, the terminal, or an IDE extension. Regular Claude chat cannot run it, because the council needs several agents working at once.
- The [claude-council](https://github.com/amgadelgamal/claude-council) skill installed (a separate project, not bundled here).
- A grilling skill (any skill that interviews you about a plan works).
- Uses Claude Code's Workflow tool if available; otherwise falls back to four parallel agents (no peer review).

## Install

Copy the `idea-check` folder into your skills folder.

- Windows: `%USERPROFILE%\.claude\skills\idea-check\` (PowerShell: `$env:USERPROFILE\.claude\skills\idea-check\`)
- Mac / Linux: `~/.claude/skills/idea-check/`

For one project only, copy it to `.claude/skills/idea-check/` inside that project. Install claude-council the same way, following its README. Restart Claude Code.

## How to check an idea

1. Say "idea check", "check my idea", or "is my idea any good", or type `/idea-check`, and describe your idea.
2. Answer the grilling questions until Claude asks if you are on the same page.
3. Wait for the short market scan, then read the brief and approve it, or say what to change.
4. Wait for the verdict.

Say "full council" to add anonymous peer review between the judges (uses more of your usage; Claude asks you first).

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
- **Market scan step.** Originally only the Researcher looked at the market, so the other three judges argued without knowing about competitors. Now one sub-agent scans first, the results go into the brief as an eighth heading ("Existing alternatives"), and every member sees them. The Researcher verifies the list and digs for what the scan missed. The verdict names the closest existing alternative. The scan adds roughly 10-20K tokens (about 60-120K total for a quick run). The scan also keeps personal names and private details out of its searches.

## Limitations

All council members are Claude, the same model family. Treat the result as a strong second opinion, not truth. The market scan and the Researcher use web search; check their sources yourself. A scan that finds nothing is a finding, not proof the idea is new.

## Credits

- [claude-council](https://github.com/amgadelgamal/claude-council) by amgadelgamal (MIT). idea-check runs on its workflow script. It is a dependency and is not copied here.
- Uses the "grilling" skill by Matt Pocock (https://github.com/mattpocock/skills, skills/productivity/grilling), MIT License, Copyright (c) 2026 Matt Pocock. idea-check calls it by name and does not copy its text; any grilling skill works.

## License

MIT, see [LICENSE](LICENSE).
