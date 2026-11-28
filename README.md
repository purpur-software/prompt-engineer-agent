# Generic Prompt Engineer

**Version:** 1.20.0  
A project-agnostic AI agent for creating, auditing, optimizing, benchmarking, and maintaining reliable prompts.

## Choose how to use it

### GitHub Copilot (VS Code)

1. Copy `generic-prompt-engineer.md` into your repository at:

   `.github/agents/generic-prompt-engineer.agent.md`

2. Open Copilot Chat and select **Generic Prompt Engineer** from the agent picker.
3. Start with "What is your role?" and go from there.

If your Copilot version does not expose the agent, check that custom agents are enabled and that the file is in the workspace-level `.github/agents/` directory.

### Claude Code

Claude Code uses its own subagent tool names and frontmatter conventions. Create:

`.claude/agents/generic-prompt-engineer.md`

Use the prompt body from `generic-prompt-engineer.md`, but adapt the YAML frontmatter to Claude Code's subagent format. In particular, map the tools to Claude Code's native names (for example, `Read`, `Edit`, `Grep`, and `Glob`) and set an appropriate model/effort for your environment. Do not assume the Copilot frontmatter is a drop-in Claude Code configuration.

## Quick'n Dirty — use it in any chat

No agent setup required. Just:

1. Open ChatGPT, Claude, DeepSeek, or another LLM chat.
2. Paste the complete contents of `generic-prompt-engineer.md` as the first message.
3. In the next message, give it your prompt or describe what you want to create.

For example:

> Act as the Generic Prompt Engineer defined above. AUDIT this prompt: [paste prompt]

**Important:** In a normal chat, the model can follow the instructions but may not have filesystem access. Saving prompt history to `.ai/prompts/` and audit reports to `.ai/audits/` therefore requires a host with suitable file tools. Without them, ask the agent to return copy-ready Markdown instead.

## What it does

- **CREATE** — Develop a new prompt through iterative refinement.
- **AUDIT** — Evaluate prompt quality, reliability, and failure modes.
- **OPTIMIZE** — Improve an existing prompt without losing its intent.
- **BENCHMARK** — Design or run scenario-based prompt evaluations where execution is available.
- **QUALITY GATE** — Check readiness before finalization.

## Scope and limitations

- Prompt engineering only; it does not implement software or delegate work.
- Designed to work across projects and LLM providers.
- Filesystem persistence depends on the host's available tools and permissions.
- Actual model benchmarking requires access to the models being compared; theoretical review is not an execution benchmark.

---

**Need a specialist agent tailored to your project?**

PURPUR Software builds custom AI agents designed around your specific requirements, projects and workflows.

Get in touch to discuss your needs.

**With 💜 from สุริยันต์**