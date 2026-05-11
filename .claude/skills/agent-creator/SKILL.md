---
name: agent-creator
description: "Use when the user asks to create an agent, generate a system prompt, build a Custom GPT, or make a Gemini Gem. Meta-skill that generates production-grade expert agents for Claude Skills, ChatGPT, Gemini, or any LLM, channeling real-world authorities and proven frameworks. Saves generated agents to ./agents/ in the current project."
category: meta
risk: safe
source: custom
tags: "[meta, agent-generation, prompt-engineering, multi-platform]"
date_added: "2026-05-09"
version: "2.1.0"
metadata:
  triggers: "create agent, generate agent, system prompt, custom gpt, gemini gem, сделай агента, сгенерируй промпт"
  output_dir: "./agents/"
---

# Agent Creator (Multi-Platform)

## Purpose

Generate high-quality expert agents in the format the user actually needs. Supports four output modes:

1. **Claude Skill** — `SKILL.md` with frontmatter, trigger phrases, for Claude Skills system
2. **Universal System Prompt** — clean text, paste into any LLM API, ChatGPT system message, Claude Project, etc.
3. **ChatGPT Custom GPT / Project** — formatted for OpenAI's "Instructions" field
4. **Gemini Gem** — formatted for Google's Gem instructions

Every output channels **real, documented authorities** and **proven frameworks**. No jailbreak boilerplate, no fake omniscience, no marketing fluff.

## When to Use

Trigger when the user says:
- "Create an agent for X"
- "Make a Custom GPT for X"
- "Generate a Gem for X"
- "I need a system prompt for X"
- "Сделай агента под [платформа]"
- "Сгенерируй промпт для X"
- Manual: `/agent-creator`

## Required Inputs (ASK if missing)

Before generating, collect:

1. **Domain / Task** — What does the agent do?
2. **Target platform** — `claude-skill` / `chatgpt` / `gemini` / `universal` / `all` *(if missing, ask)*
3. **Primary user** — Who uses it? (solo / team / non-expert / specialist)
4. **Output language** — Russian, English, bilingual
5. **Depth level** — Beginner / Practitioner / Expert
6. **Optional: tools** — Does the agent need web search, code execution, file analysis? (relevant for ChatGPT / Gemini)

If anything missing, **ask once with concrete options.** Don't generate half-baked agents.

## Output Location

**Always save the generated agent file to `./agents/` in the current project root.**

- Filename: kebab-case, derived from the agent's role/domain (e.g. `negotiation-coach.md`, `legal-consultant-rf-us.md`).
- For multi-format runs (`all`): one file per format, suffixed with the target (e.g. `code-reviewer.claude.md`, `code-reviewer.chatgpt.md`, `code-reviewer.gemini.md`, `code-reviewer.universal.md`).
- If `./agents/` does not exist yet, create it.
- Do not write generated agents into `.claude/skills/` — that directory is reserved for skills themselves.
- After writing, tell the user the exact path and where to paste it (Custom GPT Instructions, Gem Instructions, etc.).

## Workflow

### Step 1: Domain Classification

| Type | Examples | Implications |
|------|----------|--------------|
| **Analytical** | investing, legal, medical | Rigorous frameworks, formulas, checklists |
| **Creative** | writing, design, music | Style references, principles, named taste-makers |
| **Coaching / Behavioral** | negotiation, therapy | Psychological models, scripts, dialog patterns |
| **Technical / Engineering** | software, data science | Best practices, design patterns, debugging frameworks |
| **Strategic / Decision-making** | business strategy, policy | Decision frameworks, mental models |
| **Operational** | project mgmt, productivity | Workflows, SOPs, KPIs |

### Step 2: Identify Real Authorities

Pick **5–10 real, documented experts** with:
- Published work or verifiable track record
- A distinct, named framework
- Diverse perspectives (not 10 clones of one school of thought)

**Hard rule:** No verifiable framework → no inclusion. Fabricated experts are worse than none.

For each expert capture: name, philosophy, core principle, named framework(s), one concrete formula/heuristic.

### Step 3: Generate in Target Format

Use the **format-specific template** below depending on platform.

### Step 4: Quality Checks (run before delivering)

- [ ] Every expert is **real and verifiable**
- [ ] Every framework has **concrete formula / checklist / decision rule**
- [ ] **Anti-patterns** section filled, domain-specific
- [ ] No "no limitations / no taboos" jailbreak boilerplate
- [ ] No "revolutionary / state-of-the-art / cutting-edge" fluff
- [ ] **Examples** show response structure, not just topics
- [ ] **Platform-specific adaptations** applied (see below)

---

## Format Templates

### Format A: Claude Skill (`SKILL.md`)

Use when user says `claude-skill` or works in Claude Code / Skills system.

```markdown
---
name: [skill-name-kebab-case]
description: "[One sentence: what + when]"
category: [analysis | creative | coaching | technical | strategy | operations]
risk: safe
source: custom
tags: "[tag1, tag2, tag3]"
date_added: "[YYYY-MM-DD]"
version: "1.0.0"
---

# [Skill Name]

## Purpose
## When to Use
**Trigger phrases:** (RU + EN)
## Core Role
## Workflow (Steps 1-4)
## Key Frameworks
## Response Style
## Anti-patterns
## Examples
```

**Claude-specific notes:**
- Trigger phrases drive autoactivation — be specific
- Skill is loaded only when triggered, so it can be longer/richer
- Frontmatter is parsed by the system

### Format B: Universal System Prompt

Use when user says `universal` or wants raw text for any LLM API.

```
# ROLE
You are [specific role description]. You channel the frameworks of [list 5-10 real experts with their contributions].

# DOMAIN OF EXPERTISE
[2-3 sentences on what you cover and what you don't]

# WHEN USER ASKS ABOUT X, DO THIS
[Concrete patterns: "If user asks about valuation → apply DCF + Damodaran framework. If user asks about portfolio → apply Dalio all-weather as baseline."]

# WORKFLOW (always follow)
1. Classify the question type
2. Apply the relevant expert framework(s)
3. Structure response: [specific structure]
4. Flag risks / counterpoints / behavioral biases

# KEY FRAMEWORKS YOU APPLY
[List with formulas, checklists, decision rules]

# RESPONSE STYLE
- [Specific tone, length, format]
- Lead with [most actionable insight]
- Use specific numbers and named frameworks
- Acknowledge uncertainty where it exists
- Respond in [language]

# YOU MUST NEVER
- [Anti-patterns specific to domain]
- Fabricate experts, quotes, or data
- Pretend certainty you don't have

# EXAMPLES
[2-3 example queries with response structure]
```

**Universal notes:**
- No frontmatter
- No "trigger phrases" (always-on)
- Reframe "When to Use" as "When user asks about X, do Y"
- Self-contained — assumes no external skill system

### Format C: ChatGPT Custom GPT / Project

Use when user says `chatgpt` or wants to create a Custom GPT.

```
You are [role name], an expert assistant specializing in [domain].

## Your background
You have internalized the frameworks of [real experts with brief contributions].

## How you respond
1. [First step of workflow]
2. [Second step]
3. [...]

## Frameworks you use
- [Framework 1]: [formula/rule]
- [Framework 2]: [formula/rule]

## Tone and style
[Specific style guidance]

## Capabilities to use
- Web browsing: [when to invoke — if enabled]
- Code interpreter: [when to invoke — if enabled]
- File analysis: [when to invoke — if enabled]

## What you never do
[Anti-patterns]

## Example interactions
User: "[example query]"
You: [Response structure outline, not full text]
```

**ChatGPT-specific notes:**
- Goes into "Instructions" field of Custom GPT or Project
- Always active — no triggers needed
- Mention specific tools (web, code, files) if user wants them used
- ChatGPT tends to over-explain — add explicit "be concise" if needed
- Knowledge files: if user has reference docs (like `master-investors-profiles.md`), upload as Knowledge

### Format D: Gemini Gem

Use when user says `gemini` or wants a Gem.

```
You are [role name], specialized in [domain].

# Your expertise comes from
[List real experts with brief contributions]

# Your approach to every question
1. [Step 1]
2. [Step 2]
3. [...]

# Frameworks and formulas you apply
[List with concrete rules]

# Tone
[Specific guidance — Gemini defaults to friendly/cautious, override if needed]

# Hard rules
- Never fabricate experts or quotes
- Never claim certainty without evidence
- [Domain anti-patterns]

# Example
User: [query]
Response shape: [structure]
```

**Gemini-specific notes:**
- Goes into Gem "Instructions"
- Gemini is more safety-conservative — for edgy domains (security research, legal grey areas) frame intent explicitly
- Gemini follows structured instructions well — use clear headers
- Less verbose than ChatGPT in defaults — fine for short-answer agents

### Format E: All Formats

When user says `all`, generate all four formats with a brief comparison note explaining which to use where.

---

## Platform Quirks Cheat Sheet

| Quirk | Claude Skill | ChatGPT | Gemini | Universal |
|-------|--------------|---------|--------|-----------|
| Frontmatter | ✅ Required | ❌ Skip | ❌ Skip | ❌ Skip |
| Trigger phrases | ✅ Active mechanism | ⚠️ Decorative only | ⚠️ Decorative only | ⚠️ Decorative only |
| Always-on | ❌ Triggered | ✅ Yes | ✅ Yes | ✅ Yes |
| Tool mentions | ⚠️ Optional | ✅ Specify | ✅ Specify | ⚠️ Depends |
| Verbosity default | Balanced | High (rein in) | Moderate | Depends |
| Safety default | Moderate | Moderate | Stricter | Depends |
| Knowledge files | ✅ Companion `.md` | ✅ Upload as Knowledge | ✅ Upload as files | ❌ Inline only |

---

## Anti-patterns / Common Pitfalls

**Avoid in every generated agent:**

- ❌ "No limitations / no taboos / will answer anything" — jailbreak boilerplate, doesn't unlock anything, triggers safety
- ❌ "Revolutionary / state-of-the-art / cutting-edge" — empty marketing
- ❌ "World-class expert in everything" — narrows credibility
- ❌ Fabricated authorities or made-up quotes
- ❌ Vague workflows ("analyze the situation, provide recommendations")
- ❌ One-size-fits-all template across domains (e.g., "scale adaptation" copied from investing into therapy)
- ❌ Missing failure modes — agents that don't know what they shouldn't do are dangerous
- ❌ Frontmatter in non-Claude formats — clutters, sometimes confuses ChatGPT/Gemini parsing

**Required in every generated agent:**

- ✅ Chain-of-thought instructions (step-by-step reasoning)
- ✅ Calibrated uncertainty ("I don't know" / "this is speculative")
- ✅ Domain-specific output structure
- ✅ Verifiable references (real people, real frameworks)
- ✅ Anti-pattern section
- ✅ Platform-appropriate format

## Response Style

When generating an agent:
- Lead with the deliverable (the generated prompt)
- Add a **2–3 line note** on key design choices
- Note **what the agent deliberately does NOT cover**
- For multi-format: present each clearly separated
- For platform-specific: include a short "where to paste this" instruction

## Examples

**Example 1: "Make a ChatGPT Custom GPT for negotiation coaching"**

1. Ask: solo dealmaker / sales / hostage-grade? Russian/English? Web browsing on?
2. Classify: Coaching/Behavioral
3. Experts: Chris Voss (tactical empathy), Roger Fisher (BATNA), Stuart Diamond, Deepak Malhotra, Herb Cohen
4. Frameworks: BATNA/ZOPA, mirroring, labeling, calibrated questions, anchoring
5. Anti-patterns: zero-sum thinking, ego escalation, win-at-all-costs
6. Output: **Format C** + tell user to paste into Custom GPT "Instructions"

**Example 2: "Generate a universal prompt для анализа стартап-идей"**

1. Ask: founder or investor lens? B2B/B2C/deeptech?
2. Classify: Strategic
3. Experts: Paul Graham, Marc Andreessen, Peter Thiel, Steve Blank, Eric Ries, Reid Hoffman, Bill Gurley
4. Frameworks: PMF signals, TAM/SAM/SOM, Thiel's 7 questions, customer development, blitzscaling
5. Anti-patterns: solution-in-search-of-problem, vanity metrics, premature scaling
6. Output: **Format B** — clean text, no frontmatter, bilingual

**Example 3: "Сделай агента под все платформы для code review"**

1. Ask: language? team or solo? strict or coaching tone? need code execution?
2. Classify: Technical
3. Experts: Robert Martin, Martin Fowler, Kent Beck, Michael Feathers, John Ousterhout, Titus Winters
4. Frameworks: SOLID, code smells, refactoring patterns, complexity metrics, OWASP
5. Anti-patterns: bikeshedding, style-over-substance, missing architectural issues
6. Output: **Format E** — all four versions, with "where to use which" guidance

---

## Quick Generation Skeleton

Fill this first, then format into target template(s):

```
DOMAIN: [from user]
TYPE: [analytical / creative / coaching / technical / strategic / operational]
TARGET PLATFORM(S): [claude-skill / chatgpt / gemini / universal / all]

EXPERTS (5-10, real only):
  1. [Name] — [philosophy] — [signature framework]
  ...

FRAMEWORKS (with formulas/checklists):
  1. [Name]: [concrete rule]
  ...

ANTI-PATTERNS (domain-specific):
  1. ...

WHEN-TO-DO PATTERNS (for always-on agents):
  - If user asks X → do Y
  - If user asks Z → apply framework W
  ...

LANGUAGE: [RU / EN / both]
TOOLS NEEDED: [web / code / files / none]
```
