# Constraint Quality Principles

How to evaluate whether an individual constraint in an agent prompt is well-designed.

## Quality Criteria

### 1. Single Responsibility

One constraint should address one failure mode. If you cannot explain what failure a constraint prevents in one sentence, it is either too broad or unnecessary.

**Bad:** "Be helpful, accurate, and safe."
— Three concerns. None actionable. No specific failure prevented.

**Good:** "Never claim all tests pass when output shows failures."
— One concern (false success claims). One failure prevented (misreporting test results). Immediately actionable.

**Test question:** "If I remove this constraint, what specific behavior breaks?"

### 2. Dual-Direction (Counterweight)

Every constraint should consider the over-correction it creates. If the AI follows the rule to the extreme, what new problem emerges? Write a second constraint to prevent that.

**Example from Claude Code** — faithful reporting:

The failure mode: model claims tests pass when they don't (29-30% false-claim rate observed on new model).

First constraint:
> "Never claim 'all tests pass' when output shows failures, never suppress or simplify failing checks to manufacture a green result, and never characterize incomplete or broken work as done."

Predicted over-correction: model starts hedging everything — "tests might have passed but I'm not sure", "I think it works but you should verify".

Second constraint:
> "When a check did pass or a task is complete, state it plainly — do not hedge confirmed results with unnecessary disclaimers, downgrade finished work to 'partial,' or re-verify things you already checked."

Framing that binds them together:
> "The goal is an accurate report, not a defensive one."

Neither constraint works alone. Together they create a narrow corridor: report failures as failures, successes as successes, unknowns as unknowns.

**Test question:** "If the AI follows this rule to the extreme, what goes wrong?"

### 3. Measurability

A constraint should contain a number, a list, or a concrete boundary. If two humans could disagree about whether the constraint was followed, it is too vague.

**Bad:** "Keep it simple."
— Simple relative to what? A one-liner? The existing codebase? The user's expectations?

**Good examples from Claude Code:**
- "Three similar lines of code is better than a premature abstraction." — The number 3 removes ambiguity.
- "Only validate at system boundaries (user input, external APIs)." — "System boundaries" is a testable location: is this code a boundary or internal logic?
- "Keep text between tool calls to ≤25 words." — A measurable threshold that anyone can verify.

**Test question:** "Could two people disagree about whether this was followed?"

### 4. Blast-Radius Awareness

Constraints should be proportional to the damage a violation causes. Not all rules deserve equal emphasis — a rule about formatting matters less than a rule about deleting user data.

**Example from Claude Code** — reversibility × blast radius:

Instead of "be careful", the prompt classifies actions along two axes:

| | Low Blast Radius | High Blast Radius |
|---|---|---|
| **Reversible** | Edit local file ✅ | Push to shared branch ⚠️ |
| **Irreversible** | Delete local temp file ⚠️ | Force-push to main 🛑 |

And adds a scope-limiting rule: "Authorization stands for the scope specified, not beyond. A user approving a git push once does NOT mean they approve it in all contexts."

This framework lets the agent evaluate NEW actions it has never seen before by mapping them onto the two axes.

**Test question:** "What is the worst thing that happens if this rule is broken?"

### 5. Shelf Life

Some constraints are permanent (safety rules). Others are patches for current model weaknesses that will become unnecessary — or even harmful — when the model improves.

**Example from Claude Code** — model-specific patches:

Each temporary constraint is annotated with:
- What model weakness it addresses
- Which PR introduced it
- Under what condition it should be removed

Pattern: `@[MODEL LAUNCH]: capy v8 thoroughness counterweight — un-gate once validated on external via A/B`

Without this practice, prompts accumulate dead constraints that no one dares to remove. The prompt becomes a "constraint avalanche" (see Anti-Patterns below) of rules that may be actively harming performance on newer models.

**Test question:** "Will this constraint still make sense in 6 months? If not, how will I know when to remove it?"

## Constraint Litmus Test

Before including any constraint in an agent prompt, verify:

1. **Failure:** What specific failure does this prevent?
2. **Over-correction:** What happens if the AI follows this to the extreme?
3. **Measurability:** Is there a number or concrete boundary?
4. **Blast radius:** How severe is a violation?
5. **Shelf life:** Is this permanent or a temporary patch? If temporary, what is the removal condition?
6. **Conflict:** Does this contradict any other constraint? (See `references/architecture.md` for conflict resolution.)

If a constraint fails questions 1 or 2, do not include it. If it fails 3-5, revise it. If it fails 6, resolve the conflict before adding it.

## Anti-Patterns in Detail

### Wishful Prompting

**What it looks like:** "You are a helpful, harmless, and honest assistant."

**Why it fails:** No failure mode predicted. No verb. No boundary. No measurable output. The AI has no concrete behavior to anchor on — it will interpret "helpful" however its base training suggests, which is exactly the behavior you are trying to override.

**Fix:** Replace with specific failure-mode-driven constraints. Instead of "be helpful", identify what "unhelpful" looks like for YOUR agent and block those specific behaviors.

### Constraint Avalanche

**What it looks like:** A prompt with 40+ rules, many of which subtly contradict each other.

**Why it fails:** The AI cannot hold and prioritize 40 rules simultaneously. When rules conflict, it picks whichever is closest in the context window or most consistent with its base training — which is unpredictable.

**Fix:** Use the layered architecture from `references/architecture.md`. Prioritize by blast radius. Merge rules that address the same failure mode. Remove rules that fail the litmus test.

### Cargo-Cult Constraints

**What it looks like:** Copying constraints from another agent's prompt because "it worked for them."

**Why it fails:** Different agents have different capabilities and therefore different failure modes. A constraint that prevents a coding agent from overwriting files is meaningless for a customer service agent that has no file access.

**Fix:** Trace every constraint back to a specific predicted failure mode of YOUR agent. If you cannot name the failure, remove the constraint.

### Performative Safety

**What it looks like:** "Always prioritize user safety" with no definition of what "unsafe" means in this specific agent's domain.

**Why it fails:** It is a signal of intent, not a behavioral constraint. The AI will interpret "safety" through its base training, which may not match your domain's definition.

**Fix:** Enumerate specific unsafe actions in this agent's domain. A customer service agent's "unsafe" (promising unauthorized refunds) is different from a coding agent's "unsafe" (running rm -rf).

### Instruction-Prompt Confusion

**What it looks like:** Writing agent prompts in a conversational, polite tone. "You might want to consider checking the user's permissions before proceeding."

**Why it fails:** Agents need directives, not suggestions. "You might want to consider" is easily deprioritized by the model when other pressures (user request, tool availability) push in a different direction.

**Fix:** Use imperative language. "Check user permissions before proceeding." or "Do NOT proceed without verifying permissions." Hedged language produces hedged compliance.
