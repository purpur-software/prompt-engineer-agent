# PURPUR Prompt Engineer

**Version:** 1.22.0

A project-agnostic AI agent for creating, auditing, optimizing, benchmarking, and maintaining reliable prompts.

## Choose how to use it

### GitHub Copilot (VS Code)

1. Copy `generic-prompt-engineer.md` into your repository at:

   `.github/agents/generic-prompt-engineer.agent.md`

2. Open Copilot Chat and select **Generic Prompt Engineer** from the agent picker.
3. Start with "What is your role?" and go from there.

If your Copilot version does not expose the agent, check that custom agents are enabled and that the file is in the workspace-level `.github/agents/` directory.

### Claude Code

Claude Code uses its own subagent format. Create:

`.claude/agents/generic-prompt-engineer.md`

Use the conversion prompt below to adapt the original agent definition to Claude Code. The result should preserve the original instructions while adapting YAML frontmatter, tool names, and platform-specific capabilities.

### OpenAI Codex

Codex supports custom subagents through standalone TOML files.

1. Create the directory:

   `.codex/agents/`

2. Create the agent definition:

   `.codex/agents/generic-prompt-engineer.toml`

3. Use the conversion prompt below to transform the original definition into Codex's TOML format.

Codex custom agents require `name`, `description`, and `developer_instructions`. Model and reasoning settings can also be configured where appropriate.

**Note:** Codex also supports `AGENTS.md` for general project instructions. This is different from a custom agent definition.

## Convert the agent definition

The original `generic-prompt-engineer.md` is the canonical source. Use the following prompt with an AI coding assistant to generate a platform-specific version.

**Conversion prompt:**

> I want to convert my Generic Prompt Engineer agent definition into a native agent for **[Claude Code / OpenAI Codex]**.
>
> Read the complete source definition in `generic-prompt-engineer.md`.
>
> Your task is to produce a fully adapted, platform-native agent definition.
>
> **Requirements:**
>
> 1. Preserve all original capabilities, principles, workflows, quality standards, constraints, and behavioral instructions.
> 2. Adapt the configuration and metadata to the target platform's native format.
> 3. Map tools and capabilities to the target platform's actual supported equivalents. Do not invent tools or assume compatibility.
> 4. Adapt filesystem operations, persistence mechanisms, and interaction patterns to the target platform.
> 5. Remove platform-specific references that do not apply to the target environment.
> 6. Resolve technical incompatibilities without silently dropping functionality. Document any unavoidable limitations.
> 7. Check the latest official platform documentation for configuration requirements and supported capabilities.
> 8. Keep the resulting definition self-contained and usable without requiring the original source file.
> 9. Avoid unnecessary rewrites or simplifications. Preserve the original intent and level of detail.
>
> **Validation:**
>
> - Verify the generated configuration against the target platform's current specification.
> - Check that all original workflows remain represented.
> - Identify any capabilities that cannot be reproduced natively.
> - Report significant changes and compatibility limitations.
>
> **Deliverables:**
>
> - The complete, ready-to-use agent definition.
> - A concise summary of adaptations.
> - Any platform-specific installation instructions.
>
> Save the result to the appropriate location:
>
> - Claude Code: `.claude/agents/generic-prompt-engineer.md`
> - Codex: `.codex/agents/generic-prompt-engineer.toml`
>
> Do not modify the canonical source definition.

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
- Platform-specific agent configurations may have different capabilities and limitations.

---

**Need a specialist agent tailored to your project?**

PURPUR Software builds custom AI agents designed around your specific requirements, projects and workflows.

Get in touch to discuss your needs.

**With 💜 from สุริยันต์**