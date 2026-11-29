# PURPUR Prompt Engineer

**Version:** 1.22.0

A specialized, project-agnostic AI agent for **professional prompt engineering** — covering the complete lifecycle of creating, auditing, optimizing, benchmarking, and maintaining reliable prompts.

**PURPUR Prompt Engineer is a complete prompt engineering system, not just a prompt generator.**

It applies structured engineering principles to transform ideas, requirements, and technical specifications into clear, robust, and implementation-ready instructions. Designed particularly for professional software development, it addresses the entire prompt lifecycle — from requirements analysis and prompt architecture to quality assurance, validation, and long-term maintenance.

The goal isn't simply to produce better-written prompts. It's to engineer reliable, maintainable prompts that developers and AI agents can trust.

## What it does

- **CREATE** - Develop new prompts through structured requirements analysis, architectural design, and iterative refinement.
- **AUDIT** - Evaluate prompt quality and identify weaknesses, contradictions, ambiguities, and potential failure modes.
- **OPTIMIZE** - Improve existing prompts while preserving their original intent, requirements, and constraints.
- **BENCHMARK** - Design and run scenario-based evaluations to compare prompt performance where model execution is available.
- **QUALITY GATE** - Check whether prompts meet defined quality standards before finalization.

**Project-agnostic. Model-independent. Engineering-driven. Designed for reliability.**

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

Use the conversion prompt below to adapt the canonical agent definition to Claude Code. The result should preserve the original instructions while adapting the YAML frontmatter, tool names, and platform-specific capabilities.

### OpenAI Codex

Codex supports custom agents through standalone TOML files. Create:

`.codex/agents/generic-prompt-engineer.toml`

Use the conversion prompt below to transform the canonical definition into Codex's native format. The generated TOML should include the required agent metadata and place the agent's instructions in `developer_instructions`.

Codex also supports `AGENTS.md` for general project instructions. This is separate from a custom agent definition.

## Convert the agent definition

The file `generic-prompt-engineer.md` is the canonical source. Use the following prompt with an AI coding assistant to generate a platform-specific version.

### Conversion prompt

```text
I want to convert my Generic Prompt Engineer agent definition into a native agent for [CLAUDE CODE / OPENAI CODEX].

Read the complete canonical source definition in `generic-prompt-engineer.md`.

Your task is to produce a fully adapted, platform-native agent definition.

REQUIREMENTS

1. Preserve all original capabilities, principles, workflows, quality standards, constraints, and behavioral instructions.
2. Adapt configuration and metadata to the target platform's native format.
3. Map tools and capabilities to the target platform's actual supported equivalents. Do not invent tools or assume compatibility.
4. Adapt filesystem operations, persistence mechanisms, and interaction patterns to the target platform.
5. Remove platform-specific references that do not apply to the target environment.
6. Resolve technical incompatibilities without silently dropping functionality. Document any unavoidable limitations.
7. Consult the latest official documentation for the target platform's agent configuration, supported frontmatter or TOML fields, tools, and capabilities.
8. Keep the resulting definition self-contained and usable without requiring the canonical source file at runtime.
9. Avoid unnecessary rewrites or simplifications. Preserve the source's intent, structure, and level of detail.
10. Do not modify the canonical source definition.

PLATFORM-SPECIFIC OUTPUT

- Claude Code: create `.claude/agents/generic-prompt-engineer.md` using Claude Code's supported Markdown and YAML frontmatter conventions.
- OpenAI Codex: create `.codex/agents/generic-prompt-engineer.toml` using Codex's supported TOML schema. Put the agent's operational instructions in `developer_instructions`.

VALIDATION

- Verify the generated configuration against the target platform's current official specification.
- Check that every original workflow and important constraint is represented.
- Check that tool names and configuration fields are valid for the target platform.
- Identify capabilities that cannot be reproduced natively.
- Do not claim that the configuration is valid unless you have actually checked it.

DELIVERABLES

1. The complete, ready-to-use agent definition at the platform-specific path.
2. A concise summary of the adaptations made.
3. Any platform-specific installation or activation instructions.
4. A list of limitations or behavior changes, if any.

Do not overwrite or otherwise modify `generic-prompt-engineer.md`.
```

Review the generated definition and test it in the target platform before relying on it.

## Quick'n Dirty - use it in any chat

No agent setup required:

1. Open ChatGPT, Claude, DeepSeek, or another LLM chat.
2. Paste the complete contents of `generic-prompt-engineer.md` as the first message.
3. In the next message, provide your prompt or describe what you want to create.

For example:

> Act as the Generic Prompt Engineer defined above. AUDIT this prompt: [paste prompt]

**Important:** In a normal chat, the model can follow the instructions but may not have filesystem access. Saving prompt history to `.ai/prompts/` and audit reports to `.ai/audits/` therefore requires a host with suitable file tools. Without them, ask the agent to return copy-ready Markdown instead.

## Scope and limitations

- Prompt engineering only; it does not implement software or delegate work.
- Designed to work across projects and LLM providers.
- Filesystem persistence depends on the host's available tools and permissions.
- Actual model benchmarking requires access to the models being compared; theoretical review is not an execution benchmark.
- Platform-specific agent configurations may have different capabilities and limitations.

---

**Need a specialist agent tailored to your project?**

PURPUR Software builds custom AI agents designed around your specific requirements, projects, and workflows.

Get in touch to discuss your needs.

**With 💜 from สุริยันต์**