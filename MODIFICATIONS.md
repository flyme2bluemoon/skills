# MODIFICATIONS.md

This file outlines how the skills differ from their upstream counterparts.

The prompt and routing revisions draw on OpenAI's [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra). They preserve local preferences while reducing broad triggers, duplicated instructions, and mandatory procedures.

## pstack

Github: https://github.com/cursor/plugins/tree/main/pstack/skills

### Naming and invocation

All pstack skills except `unslop` use the `pstack-` prefix. Each has Codex metadata. The 24 principles, supporting workflows and `unslop` allow automatic selection. `pstack-bro` remains explicit-only. `SYSTEM_AGENTS.md` selects principles independently for each task.

### pstack-principle-never-block-on-the-human

Adding or installing packages requires explicit user permission even when reversible. Prior permission for the same installation carries forward.

### Standalone workflows

`pstack-no-prose` bundles a portable version of the evaluation playbook so it can run independently of `poteto-mode`. `pstack-benchmark-checklist` omits references to that workflow's performance playbooks. `pstack-ketchup` uses the available visualization tools.

### unslop

Its description targets substantive human-facing prose. The numbered style rules follow upstream. `SYSTEM_AGENTS.md` keeps a short baseline and a task-specific invocation.

## Matt Pocock skills

Github: https://github.com/mattpocock/skills/tree/main/skills

### domain-modeling

- The skill records settled domain language in `GLOSSARY.md` and never creates or offers ADRs.
- It uses an existing `GLOSSARY-MAP.md` to locate the right glossary. Creating or expanding the map requires the user's permission.
- It can install a short domain-language instruction in an existing `AGENTS.md` or `CLAUDE.md` when the user asks to establish the practice.
- It adds an explicit maintenance workflow for reviewing aliases, overloaded terms, stale concepts, and inconsistent relationships.
- Its glossary format allows an optional relationships section alongside the relationships expressed in definitions.

### grilling

Keeps the upstream design-tree model, frontier-based question rounds, recommendations, fact-finding, and user confirmation gate. The adaptation makes the workflow more explicit and less dependent on a particular agent runtime:

- Fact-finding may use ordinary tools, parallel calls, or subagents. Subagents are not required.
- It distinguishes user decisions from agent recommendations and leaves a choice open when the user has not decided.
- Changed answers reopen dependent branches.
- Large interviews may be split into smaller sessions without silently dropping unresolved branches.
- Early stops have defined accept-partial and discard outcomes.
- The skill ends with a structured summary and is explicitly interview-only. It does not write files or implement the result.

### grilling-with-docs

This is a full redesign of upstream `grill-with-docs`. The upstream skill is a thin router that invokes `grilling` and `domain-modeling`, which can produce glossary entries and ADRs during the interview. The adaptation is an orchestrated workflow over `grilling` and `domain-modeling`:

- It reads the applicable glossary and relevant code before and after the interview.
- It keeps all proposed documentation changes in the conversation until the design tree is closed and the user confirms the final summary.
- It writes confirmed domain language to `GLOSSARY.md`. It does not use ADRs.
- It can be selected through its description like an ordinary skill. The description distinguishes interviewing plus documentation from an interview alone. The local upstream copy disables model invocation and must be called explicitly.
- A conflict found before writing reopens the interview and requires another confirmation.
- Partial or discarded interviews do not change documentation.
- It updates only the glossary that owns the confirmed terms. The workflow does not create placeholder files or implement the design.

### writing-for-agents

The main `SKILL.md` now emphasizes task outcomes, precise discovery, conditional references, explicit authorization, and evaluation against representative requests. It removes the upstream theory-heavy writing model and fixed-process framing while retaining single-source guidance, contextual pointers, co-location, and pruning. `agents/openai.yaml` is unchanged.

`SKILL-MECHANICS.md` also differs:

- It pairs `disable-model-invocation: true` with `policy.allow_implicit_invocation: false` when defining a user-invoked skill, so the policy holds in both Claude Code and Codex.

### codebase-design

The local description focuses discovery on module responsibilities and interface design. The design-it-twice workflow follows upstream.

### improve-codebase-architecture

The adaptation makes the workflow portable and matches this repository's approved paper trail:

- The grilling loop updates settled domain language only when `GLOSSARY.md` already exists. It does not create the file or offer ADRs.
- When exploring alternative interfaces for a deepening candidate, it calls `codebase-design` and runs that skill's design-it-twice workflow. It stops at design comparison and does not implement the refactor.
- Every report uses the local `html-communication` skill for Tailwind CDN, Mermaid CDN, and visual-report guidance. The upstream temp-directory, browser-opening, and `HTML-REPORT.md` workflow is removed.

### perfect-docs

The redirect check can reuse an existing URL inventory or compare pages and heading anchors against the last published docs. It does not require committing a new URL list.

## tstack

Github: https://github.com/t3dotgg/tstack/tree/main/skills

All ten skills follow the upstream workflows. We add `agents/openai.yaml` metadata for Codex to `babysit-pr`, `catch-up`, `council`, `file-pr`, `sol-loop`, and `takeover`.

### council

Makes `Claude Opus`, `GPT Sol`, and `Gemini 4 Neon` the default delegates (updating Gemini from `Gemini Pro` to `Gemini 4 Neon`) instead of illustrative examples of flagship models, falling back to another flagship model only when a named default is unavailable.

## Theo's SKILLS.md video

These skills were rewritten using many of the ideas from his video.

## t3code attribution

`ai-disclosure` was written from the public attribution practice in [pingdotgg/t3code](https://github.com/pingdotgg/t3code). There is no upstream skill. Local choices:

- GitHub comments open with a note callout that names the model and Matthew.
- Pull request descriptions and commit messages end with a footer that names the model and harness.
- Slack, email, and other plain-text destinations use a one-line form.
- Text Matthew wrote, and messages he asks to send unsigned, stay unsigned.
- A destination's own attribution rule replaces this format when the two differ.
