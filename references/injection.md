# Conditional Injection Strategies

How to deliver prompt content conditionally so the agent sees the right constraints at the right time.

## Why Conditional Injection

Not all prompt content should be present in every session. Unnecessary content wastes context window space and dilutes important constraints. Some content is actively harmful in the wrong context — tool-usage rules for tools that are not connected, interactive confirmations in a batch pipeline, admin capabilities shown to regular users.

The goal: **right content, right context, right time.**

## Injection Dimensions

Four independent dimensions along which prompt content can be conditioned.

### 1. Tool Existence

Only include tool-usage rules when the tool is actually available. If the agent has no file-editing tool in this session, rules about "prefer Edit over sed" are noise — or worse, they cause the agent to hallucinate a tool that doesn't exist.

**Pattern from Claude Code:** Tool-existence gating. The system checks which tools are enabled (`enabledTools.has(toolName)`) and only injects the corresponding guidance. MCP server instructions are only injected when MCP connections are active; when they disconnect, the instructions are removed.

**Failure mode prevented:** Agent referencing or attempting to use tools that are not available.

### 2. Session Type

Different rules for different session modes. An interactive session (human at the keyboard) needs confirmation prompts and progress updates. A batch/CI session needs silent execution and fail-fast behavior.

**Examples:**
- Interactive: "Before taking risky actions, ask the user for confirmation."
- Non-interactive: "You cannot interact with the user. Use your best judgment. If a tool requires user input, do not retry — explain the limitation."
- Proactive/autonomous: "Act on your best judgment rather than asking for confirmation. Read files, search code, run tests — all without asking."

**Failure mode prevented:** Agent asking questions in a CI pipeline (hangs forever) or silently deleting files in an interactive session (user wanted to be asked).

### 3. User / Role

Different capabilities and constraints for different user roles. An admin user might have access to destructive tools; a regular user should not.

**Key principle from architecture:** The context layer can NARROW permissions from upper layers but NEVER WIDEN them. A role injection can restrict what tools are available or add extra confirmation requirements, but it should never grant capabilities that the identity or behavior layers prohibit.

**Failure mode prevented:** Privilege escalation through context injection.

### 4. Runtime State

Content that depends on what has happened during the session. After an error, inject error-recovery guidelines. When the context window is getting full, inject summarization instructions. When a plan has been approved, inject execution-mode constraints.

**Pattern from Claude Code:** Session-specific guidance is assembled as a separate section that depends on which tools are enabled, whether skills are available, and whether the session is interactive. This section is re-evaluated each turn.

**Failure mode prevented:** Stale instructions that don't reflect the current session state.

## Visibility Layers

Injected content exists at two visibility levels, and XML tags are the primary mechanism for marking which is which.

### User-Visible

Content the user can see: system messages in the UI, capability descriptions, limitation disclaimers.

**When to use:** Capability descriptions, safety disclaimers, interaction instructions. Anything the user needs to know to use the agent effectively.

### Model-Visible Only

Content only the model sees: hidden system prompt sections, behavioral guardrails, internal routing logic.

**When to use:** Safety constraints that should not be circumvented by social engineering, behavioral corrections for known model weaknesses, internal classification rules.

**Design consideration:** Model-only content creates an asymmetry of knowledge between the user and the agent. Use this deliberately — for safety constraints that must be tamper-resistant, not for hiding capabilities or limitations that the user should know about.

**XML tags as trust markers:** When model-visible-only content is injected alongside user-visible content, XML tags are essential to prevent the model from confusing the two. A `<system_guardrail>` tag tells the model "this is an internal constraint, not something to surface to the user." Without the tag, the model may quote internal constraints in its responses or let user input override them.

**Naming convention signal from Claude Code:** Sections that bypass normal caching are prefixed with `DANGEROUS_uncached` — the name itself is a constraint that forces anyone modifying it to notice and justify the decision. This principle applies beyond caching: naming things by their risk level makes the prompt self-documenting.

**Tag pre-declaration requirement:** Every XML tag used for injection must be declared in the system prompt. See `references/architecture.md` "Tag Declaration Pattern" for the full pattern and examples.

## Lifecycle Management

Prompt content has different lifecycles depending on when it is set and how often it changes.

### Static Injection

Set at agent startup. Never changes during the session.

**Contains:** Identity layer, core safety rules, permanent behavioral constraints.

**Equivalent to:** The compiled binary — you don't change it while the program is running.

### Session Injection

Set when a session begins, based on session parameters. Stable within the session.

**Contains:** User role, session type (interactive/batch), initial tool set, language preference.

**Equivalent to:** Configuration loaded at startup from environment variables.

### Dynamic Injection

Added or removed during the session based on events.

**Contains:** Tool availability changes (MCP servers connecting/disconnecting), mode switches (entering plan mode, switching to autonomous mode), accumulated context (approved plans, discovered constraints).

**Equivalent to:** Feature flags that can be toggled at runtime.

### Ephemeral Injection

Single-use content consumed in one turn and not persisted.

**Contains:** One-time instructions ("for this next action only, skip confirmation"), temporary context ("the user just pasted this error message"), turn-specific metadata.

**Equivalent to:** Function arguments — used once, then discarded.

**Mapping to architecture layers:**

| Lifecycle | Typical Layer | Example |
|---|---|---|
| Static | Identity, Safety | "You are a code review agent. Never approve code with known vulnerabilities." |
| Session | Context | "This session is non-interactive. Do not ask questions." |
| Dynamic | Tools, Behavior | "MCP server 'github' is now connected. You can use its tools." |
| Ephemeral | Context | "The user wants you to skip tests for this one change only." |
