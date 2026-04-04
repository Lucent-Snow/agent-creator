# Prompt Iteration Guidelines

How to improve an agent prompt after observing real behavior. The first version of a prompt is always a hypothesis. Real usage is the experiment.

## The Iteration Loop

### 1. Observe

Run the agent on real (or realistic) tasks. Record three things:
- **What it did** — actual tool calls, decisions, actions taken
- **What it should have done** — the correct behavior for this situation
- **What it said** — text output, explanations, status updates

Focus on **actions**, not just text. Agents act. A customer service agent that says the right thing but sends the wrong email has a behavior bug, not a style bug.

### 2. Diagnose

Classify the failure by type:

- **Wrong action:** Did the wrong thing entirely (used wrong tool, made wrong decision)
- **Wrong timing:** Did the right thing at the wrong time (confirmed when it should have acted, acted when it should have confirmed)
- **Wrong intensity:** Did too much or too little (over-verbose, over-terse, over-cautious, over-bold)
- **Missing action:** Failed to do something it should have (skipped verification, didn't update the user)

Then map the failure to a prompt layer:

| Failure Type | Likely Layer | Example |
|---|---|---|
| Agent doesn't know its purpose | Identity | "I'm not sure if I should help with that" |
| Agent uses wrong tool | Tools | Uses shell when a dedicated tool exists |
| Agent doesn't confirm dangerous action | Behavior | Deletes a branch without asking |
| Agent ignores user preference stated this session | Context | User said "use TypeScript" but agent writes JavaScript |

### 3. Fix

Write a constraint that addresses the **diagnosed** failure mode — not the symptom.

**Symptom-chasing example:**
> Observation: Agent is too verbose.
> Bad fix: "Be concise."
> Good fix: Diagnose WHY it's verbose. Is the identity unclear (so it hedges)? Are there conflicting rules (so it explains its reasoning)? Is there no quantitative anchor (so "explain" means "explain everything")?

Apply the litmus test from `references/principles.md`:
1. What specific failure does this prevent?
2. What happens if the AI follows this to the extreme?
3. Is there a number or concrete boundary?
4. What is the blast radius of a violation?
5. Is this permanent or a temporary patch?
6. Does this conflict with any existing constraint?

Place the constraint in the correct layer from `references/architecture.md`.

### 4. Re-observe

Test the fix on:
1. The **same scenario** that triggered it — confirm the failure is gone
2. **2-3 different scenarios** — check for regression (did the fix break something else?)

Failure to re-observe is the most common iteration mistake. A fix that solves one problem but creates two others is not a fix.

## Output Signals

What to look for in agent output and what it indicates:

| Signal | Likely Cause | Where to Fix |
|---|---|---|
| Uses wrong tool for the job | Tool layer lacks priority rules or explicit mapping | Tools layer |
| Asks unnecessary confirmation on low-risk actions | Behavior rules too conservative; missing blast-radius classification | Behavior layer |
| Skips confirmation on dangerous actions | Behavior rules too permissive; no reversibility framework | Behavior layer |
| Gives vague, non-committal answers | Identity layer too generic; no clear mission | Identity layer |
| Contradicts itself across turns | Conflicting rules at the same layer; no priority declaration | Architecture (resolve conflict) |
| Ignores a specific rule | Rule too far from relevant context, or contradicted by higher-priority rule | Check placement and priority |
| Follows a rule too rigidly (no exceptions) | Rule lacks escape conditions or scope boundaries | Add conditional scoping or counterweight |
| Over-explains its reasoning | No quantitative anchor on output length; or defensive hedging | Add measurable threshold or counterweight |
| Claims success when it failed | Missing faithful-reporting constraint | Add counterweight pair (see `references/principles.md`) |
| Hedges success when it succeeded | Missing anti-hedging counterweight | Add the other half of the counterweight pair |

## When to Add vs. Remove

### Add a constraint when:
- A new failure mode is observed that no existing constraint addresses
- The failure has high blast radius (see `references/principles.md`)
- The failure is reproducible — not a one-off fluke

### Remove a constraint when:
- It addresses a failure mode that no longer occurs (model improved, tool changed, workflow changed)
- It conflicts with a higher-priority constraint and the conflict cannot be resolved
- It was a temporary patch and its removal condition is met (check shelf-life annotation)
- Removing it in a test run causes no regression

### Modify (not add) when:
- An existing constraint is "close" but too broad or too narrow
- The failure is a variant of an already-addressed failure mode
- Adding a new rule would conflict with an existing rule — better to adjust the existing one

**Rule of thumb:** If your prompt has grown by more than 20% since the last review without removing anything, you are likely accumulating dead constraints. Run the litmus test on every rule and remove those that fail.

## Common Iteration Mistakes

**Symptom-chasing.** Adding a rule for the output you saw, not the root cause. Agent is verbose → add "be concise" → agent becomes terse → add "be thorough" → infinite oscillation. Instead: diagnose WHY it was verbose. The fix is usually a counterweight pair at the root cause, not a surface-level correction.

**Rule accumulation.** Only adding rules, never removing. The prompt becomes a constraint avalanche (see `references/principles.md`) of rules that may be contradicting each other. Every addition should trigger a review of whether existing rules can be merged or removed.

**Single-scenario testing.** Fix works for the trigger case but breaks other cases. Always re-test on at least 2-3 unrelated scenarios after any change.

**Premature optimization.** Iterating on style and tone before the agent's functional behavior is correct. Get the actions right first (correct tools, correct decisions, correct timing), then refine the communication.
