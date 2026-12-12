---
name: idea-check
description: Vet a new idea end to end - grill the user, write a neutral proposal brief, run a custom 4-member Claude council, then give a Go / Change / Drop verdict. Use when the user says "idea check", "check my idea", "/idea-check", "is my idea any good", or explicitly asks for an idea to be vetted before building. Do NOT use for a plain grilling request ("grill me") - use grilling:grilling - or for a plain "consult the council" - use claude-council.
---

# Idea Check

Pipeline: **grill -> brief -> council -> verdict.** Goal: an honest second opinion on an idea before the user spends time or money on it.

Assume the user is not a coder. Plain English, terse. Reply in the language the user writes in.

Why this design: one model agreeing with the user is flattery, not checking. So the proposal brief is neutral, members get adversarial roles and different models, and the verdict always shows the strongest counter-argument.

## Cost (tell the user before step 3)

- quick (default): about 50-100K tokens.
- full (adds anonymous peer review): about 100-200K tokens. Run only if the user said "full council". If they did, state the cost and get a yes first.
- Figures exclude grilling (it may run its own fact-finding agents) and the final verdict. They are rough estimates.

## Step 1 - Grill

Invoke the Skill tool with the grilling skill (`grilling:grilling`, or `grilling` if that fails; any grilling skill works) on the idea. Let it run its course. Do not skip questions to save time; weak answers here become weak briefs.

When grilling reports an empty frontier, ask: "Are we on the same page about what this idea is? (yes / not yet)". Move on only after a clear yes.

## Step 2 - Brief

Write a half-page proposal brief (about 200-300 words) with these headings:

- Goal
- Who it is for
- Plan
- Constraints (time, money, skills)
- Risks named so far
- Open questions
- What success looks like

Rules, to cut flattery bias downstream:
- Neutral third person. Call it "a proposal" or "the proposal". Never "the user's idea", "my idea", "your idea".
- Strip enthusiasm and sales words ("great", "amazing", "revolutionary", "exciting").
- State only what the user said in the grilling. Do not add your own opinion or fix gaps; list gaps under Open questions.

Show the proposal brief. Ask: "Approve this brief, or tell me what to change? Approving runs the council: 4 agents, about 50-100K tokens." Edit and re-show until approved. Do not run the council before approval.

## Step 3 - Council

Use the `claude-council` skill's workflow. Resolve the script path: `~/.claude/skills/claude-council/council-workflow.js` (Windows: `%USERPROFILE%\.claude\skills\claude-council\council-workflow.js`), resolved to an absolute path (user-level install), or `.claude/skills/claude-council/council-workflow.js` inside the project, resolved to an absolute path (project-level install). Use whichever exists. If neither exists, tell the user claude-council is not installed (https://github.com/amgadelgamal/claude-council) and use the fallback below.

```
Workflow({
  scriptPath: "<absolute path to council-workflow.js, see above>",
  args: {
    question: "Should this proposal be pursued as described, changed, or dropped? Judge it critically.",
    mode: "quick",
    context: "<the approved proposal brief, verbatim>",
    members: [ ...the four below... ]
  }
})
```

Append this to the context, after the proposal brief: "General question. Do not explore the filesystem. Judge only from this brief."

`mode` is "quick" unless the user said "full council" (see Cost).

Members (a custom list replaces the default council; mixed models reduce shared blind spots and cost):

1. persona "The Skeptic", model "opus", brief: "Pre-mortem. Assume the proposal was tried and failed 6 months later. Give the most likely reasons, ranked. Question the premise itself: is this the right problem?"
2. persona "The Target User", model "sonnet", brief: "You are the exact person the proposal brief says this is for. Would you actually use it or care? What would make you stop using it? What do you do today instead?"
3. persona "The Researcher", model "sonnet", brief: "Does this already exist? Find prior art, cheaper or free alternatives, and real data. Use web search. Cite sources with URLs. Do not put personal names or private details in search queries."
4. persona "The Pragmatist", model "haiku", brief: "Design the smallest test that proves or kills the proposal within one week. Give the cost in time and money."

Append this sentence to EVERY member's brief: "Give a 1-5 score for value, feasibility, cost, and risk. Name the single strongest reason to drop it, even if you support it. State a kill criterion (what result would mean stop). Do not soften your view to be polite. Put them in the answer as one line: `SCORES v=_ f=_ c=_ r=_ | KILL: ...`"

Fallback if Workflow is unavailable: four parallel Agent calls (one per member, same briefs, models as above, each prompt = the question + the approved proposal brief + that member's brief + the appended score sentence), all in one message. Skip peer review.

If a member fails, continue with the rest and say which seat was empty (compare returned personas to the four). If the workflow throws, tell the user and offer a single-perspective verdict.

## Step 4 - Verdict (you are the chairman)

Do not just average. Weigh the arguments, and say so if you overrule a member. Output in this order:

1. **Verdict: Go / Change / Drop** - one line, on top.
2. **Score table** - one row per member: value, feasibility, cost, risk (1-5), stance. If a member gave no scores, show "-".
3. **Strongest counter-argument** - always shown, even on Go. Name who raised it.
4. **What to change** - concrete edits to the proposal (skip on a clean Go; say "nothing").
5. **Kill criteria** - what result means stop. Merge the members' criteria into 1-3.
6. **First small test step** - one action, doable this week, with its cost.
7. **Caveat** - one line: all members are Claude (same model family), so this is a strong second opinion, not truth.

Keep it terse. No filler, no recap of the proposal brief.
