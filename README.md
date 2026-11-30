# PURPUR Prompt Engineer

**Version:** 1.22.0

A specialized, project-agnostic AI agent for **professional prompt engineering** — covering the complete lifecycle of creating, auditing, optimizing, benchmarking, and maintaining reliable prompts.

**PURPUR Prompt Engineer is a complete prompt engineering system, not just a prompt generator.**

It applies structured engineering principles to transform ideas, requirements, and technical specifications into clear, robust, and implementation-ready instructions. Designed particularly for professional software development, it addresses the entire prompt lifecycle — from requirements analysis and prompt architecture to quality assurance, validation, and long-term maintenance.

The goal isn't simply to produce better-written prompts. It's to engineer reliable, maintainable prompts that developers and AI agents can trust.

## What it does

- **CREATE** — Develop new prompts through structured requirements analysis, architectural design, and iterative refinement.
- **AUDIT** — Evaluate prompt quality and identify weaknesses, contradictions, ambiguities, and potential failure modes.
- **OPTIMIZE** — Improve existing prompts while preserving their original intent, requirements, and constraints.
- **BENCHMARK** — Design and run scenario-based evaluations to compare prompt performance where model execution is available.
- **QUALITY GATE** — Check whether prompts meet defined quality standards before finalization.

**Project-agnostic. Model-independent. Engineering-driven. Designed for reliability.**

## Choose your platform

PURPUR Prompt Engineer includes ready-to-use agent definitions for three major AI coding environments.

### GitHub Copilot (VS Code)

**Included:** `.github/agents/generic-prompt-engineer.agent.md`

1. Copy the included agent definition into the `.github/agents/` directory of your repository.
2. Open Copilot Chat and select **Generic Prompt Engineer** from the agent picker.
3. Start with "What is your role?" and go from there.

If the agent does not appear, check that custom agents are enabled and that the file is located in your workspace-level `.github/agents/` directory.

### Claude Code

**Included:** `.claude/agents/generic-prompt-engineer.md`

1. Copy the included agent definition into the `.claude/agents/` directory of your project.
2. Start Claude Code.
3. Select or invoke the agent through Claude Code's available subagent workflow.

### OpenAI Codex

**Included:** `.codex/agents/generic-prompt-engineer.toml`

1. Copy the included TOML definition into the `.codex/agents/` directory of your project.
2. Start Codex.
3. Select or invoke `generic-prompt-engineer` as a custom agent.

Codex also supports `AGENTS.md` for general project instructions. This is separate from a custom agent definition.

## Competitive Comparison

Want to see how PURPUR Prompt Engineer compares against other prompt engineering agents?

Use this prompt with any LLM chat:

```text
Compare prompt engineer agents on github to (https://raw.githubusercontent.com/purpur-software/prompt-engineer-agent/refs/heads/main/generic-prompt-engineer.md). Give me a compact list with ratings (1 to 10). The environment is professional prompt engineering (only prompt engineering) for software development with multiple teams.
```

**Tip:** Run the same evaluation with different AI models to compare their assessments.

The results depend on the model, available research capabilities, and quality of the evidence. Treat ratings as independent assessments, not objective benchmark results.

## Canonical source and platform adaptations

The file `generic-prompt-engineer.md` is the canonical source definition.

The platform-specific versions are adaptations of this source, designed to preserve its workflows, principles, quality standards, and constraints while using each platform's native agent configuration format.

The canonical definition remains the source of truth. When updating the agent:

1. Update the canonical definition first.
2. Adapt the changes to each supported platform.
3. Verify platform-specific metadata, tools, and capabilities.
4. Check that all workflows and important constraints remain represented.
5. Test the updated agents in their respective environments.

Platform-specific versions are self-contained and do not require the canonical source file at runtime.

## Convert the agent definition

Want to use PURPUR Prompt Engineer on another platform or maintain an additional integration?

Use the following prompt with an AI coding assistant to generate a platform-specific version.

### Conversion prompt

```text
I want to convert my Generic Prompt Engineer agent definition into a native agent for [TARGET PLATFORM].

Read the complete canonical source definition in `generic-prompt-engineer.md`.

Your task is to produce a fully adapted, platform-native agent definition.

REQUIREMENTS

1. Preserve all original capabilities, principles, workflows, quality standards, constraints, and behavioral instructions.
2. Adapt configuration and metadata to the target platform's native format.
3. Map tools and capabilities to the target platform's actual supported equivalents. Do not invent tools or assume compatibility.
4. Adapt filesystem operations, persistence mechanisms, and interaction patterns to the target platform.
5. Remove platform-specific references that do not apply to the target environment.
6. Resolve technical incompatibilities without silently dropping functionality. Document any unavoidable limitations.
7. Consult the latest official documentation for the target platform's agent configuration, supported frontmatter or configuration fields, tools, and capabilities.
8. Keep the resulting definition self-contained and usable without requiring the canonical source file at runtime.
9. Avoid unnecessary rewrites or simplifications. Preserve the source's intent, structure, and level of detail.
10. Do not modify the canonical source definition.

PLATFORM-SPECIFIC OUTPUT

Determine the correct native agent format and installation path for the target platform.

Use the platform's supported configuration conventions, including its metadata, tool declarations, and instruction fields.

VALIDATION

- Verify the generated configuration against the target platform's current official specification.
- Check that every original workflow and important constraint is represented.
- Check that tool names and configuration fields are valid for the target platform.
- Identify capabilities that cannot be reproduced natively.
- Do not claim that the configuration is valid unless you have actually checked it.

DELIVERABLES

1. The complete, ready-to-use agent definition at the platform-specific path.
2. A concise summary of the adaptations made.
3. Platform-specific installation and activation instructions.
4. A list of limitations or behavior changes, if any.

Do not overwrite or otherwise modify `generic-prompt-engineer.md`.
```

Review the generated definition and test it in the target platform before relying on it.

## Quick Start — Use it in any chat

No agent installation required.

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