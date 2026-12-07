# PURPUR Prompt Engineer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: Stable](https://img.shields.io/badge/Status-Stable-green)](https://github.com/purpur-software/prompt-engineer-agent)

**Professional prompt engineering for reliable AI agent workflows.**

PURPUR Prompt Engineer is a specialized agent for creating, evaluating, auditing, and optimizing prompts and agent definitions. It is designed for professional software development environments where quality, consistency, and traceability matter.

## The Problem It Solves

A request such as “build a simple Todo app” can produce working code while leaving important decisions unstated: validation, edge cases, accessibility, testing, and maintainability. Writing a complete implementation specification for every task takes time and still leaves room for ambiguity.

PURPUR turns high-level intent into structured, actionable prompts with explicit requirements, constraints, assumptions, and verifiable acceptance criteria.

**Spend less time writing instructions. Spend more time building software.**

## Why PURPUR?

PURPUR focuses on the quality of instructions that AI agents execute—not just on polishing wording.

- **Dedicated focus:** Prompt engineering only; it does not implement code or execute development workflows.
- **Critical by design:** Challenges assumptions and distinguishes important gaps from unnecessary additions.
- **Systematic review:** AUDIT evaluates prompt quality, execution feasibility, and verification reliability.
- **Model-aware:** Accounts for target model and environment capabilities without assuming unsupported features.
- **Traceable work:** Supports versioned prompt history and documented audit results.
- **Team-ready:** Encourages consistent practices across projects, agents, and development teams.

The goal is not to produce longer prompts, but clearer instructions that make reliable execution more likely.

## Quick Start

Run one of these in your project's root folder (macOS, Linux, or Git Bash). It creates the directory and downloads the agent definition.

```bash
BASE=https://raw.githubusercontent.com/purpur-software/prompt-engineer-agent/main

# Claude Code
mkdir -p .claude/agents && curl -fsSL $BASE/.claude/agents/generic-prompt-engineer.md -o .claude/agents/generic-prompt-engineer.md

# OpenAI Codex
mkdir -p .codex/agents && curl -fsSL $BASE/.codex/agents/generic-prompt-engineer.toml -o .codex/agents/generic-prompt-engineer.toml

# GitHub Copilot (VS Code)
mkdir -p .github/agents && curl -fsSL $BASE/.github/agents/generic-prompt-engineer.agent.md -o .github/agents/generic-prompt-engineer.agent.md
```

*(On Windows without Git Bash, manually download the file and place it in the corresponding directory.)*

Then, invoke it in your AI chat:

- **Claude Code**: "Use the generic-prompt-engineer agent to audit `prompts/review.md`."
- **OpenAI Codex**: "Spawn the generic-prompt-engineer agent to optimize this prompt."
- **VS Code**: Select **Generic Prompt Engineer** in the Copilot Chat agent picker.

## What It Does

| Mode | Use it to | Try asking |
| --- | --- | --- |
| **CREATE** | Build a new prompt from a high-level idea | "Create a prompt for adding CSV export to our reports page." |
| **AUDIT** | Rate a prompt on multiple dimensions with findings by severity | "Audit this prompt for edge cases and model-agnostic execution." |
| **OPTIMIZE** | Improve a prompt while strictly preserving its original intent | "Optimize this prompt without changing its core behavior." |
| **BENCHMARK** | Design test scenarios to validate prompt reliability | "Design a benchmark protocol for this prompt." |
| **QUALITY CHECK** | Run a structured pre-finalization check | "Quality check this draft before I commit it." |

## In Practice: From Vague to Executable

<details>

<summary><strong>👀 See a Practical Prompt Optimization Example (Click to expand)</strong></summary>

The following is an actual example of the kind of implementation specification produced by PURPUR Prompt Engineer, starting from a short request:

**Original request:**

> "Build me a todo app in React. It should let me add tasks, mark them complete, and delete them. Make it look nice and save the tasks so they don't disappear when I refresh."

**PURPUR Prompt Engineer output:**

<details>

<summary><strong>View the full optimized prompt (100+ lines)</strong></summary>

> The following output was generated unedited by [NVIDIA Nemotron 3 Ultra] using the PURPUR agent definition.

```markdown
# Project: Build a React Todo Application

Create a complete, responsive Todo application using React and TypeScript.

## Objective

Implement a clean, maintainable app that lets a single user create, complete, and remove tasks. The app should work entirely on the client and provide clear feedback for every supported interaction.

## Required Features

- Add a task from a text input.
- Prevent empty or whitespace-only task names.
- Display a visible validation message when submission is empty.
- Mark each task as complete or incomplete.
- Delete individual tasks.
- Display the number of remaining incomplete tasks.
- Preserve task state while the app is running.
- Persist tasks in local storage so they survive a page reload.

## Todo Data

Represent each task with:

- A stable unique ID.
- A text value.
- A completion state.
- A creation timestamp.

Trim task text before saving it. Reject tasks that contain only whitespace.

## Responsive UI

- Use a modern, uncluttered visual style.
- Keep the app usable from 320 px mobile width through desktop widths.
- Use semantic HTML for the page structure, form, list, and controls.
- Provide visible focus states and keyboard-operable controls.
- Give icon-only buttons accessible labels.
- Communicate completion visually and through semantic state, not by color alone.
- Prevent layout overflow and make touch targets comfortably usable on mobile.

## Engineering Requirements

- Use reusable, strongly typed React components.
- Follow the conventions already present in the repository.
- Use no external state-management library.
- Use stable keys for list rendering.
- Generate unique task IDs with a supported browser API or an established library.
- Prevent duplicate submissions caused by rapid repeated interaction.
- Keep state updates immutable.
- Handle unavailable or malformed local-storage data safely.
- Do not add unnecessary dependencies.

## Error and Empty States

- Show a clear empty state when no tasks exist.
- Show validation feedback for empty submissions.
- Handle local-storage read and write failures without crashing.
- Do not expose technical details or raw error objects to users.

## Testing

Add automated tests covering:

- Adding a task.
- Rejecting empty or whitespace-only tasks.
- Marking a task complete and incomplete.
- Deleting a task.
- Updating the remaining-task count.
- Rendering the empty state.
- Keyboard and accessible form behavior where supported.
- Persistence and recovery of malformed local-storage data, if persistence is implemented.

Use the existing test infrastructure. If none exists, select a minimal React testing stack and document how to run it.

## Quality and Acceptance Criteria

The implementation is complete only when:

- Every required interaction works end to end.
- Empty submissions are rejected.
- Completion and deletion state updates are correct.
- Task actions are usable by keyboard and expose accessible labels.
- The layout is usable at 320 px and standard desktop widths.
- Relevant automated tests pass.
- The production build succeeds.
- No unrelated functional changes are introduced.

Before completion, report:

- Files changed.
- Task-state and persistence behavior.
- Test command and exact result.
- Build command and exact result.
- Any checks that could not be run and why.
- Remaining limitations or assumptions.

Do not claim a check passed unless it was executed successfully or verified by concrete evidence.

## Assumptions

If repository-specific requirements are absent:

- Use React with TypeScript.
- Keep state local to the app.
- Use local storage for persistence.
- Use the existing project setup and dependencies.
- Ask only if missing information would materially change the app's architecture or behavior.
```

</details>

This example shows how the agent turns a natural-language request into a concrete, implementation-ready specification: requirements, data behavior, accessibility, engineering constraints, error handling, tests, acceptance criteria, and explicit assumptions are all made visible. The output is a prompt for the coding agent—not a claim that the resulting application has already been implemented or verified.

</details>

## How It Works

- **Scope:** Prompt engineering only. No code implementation, delegation, or workflow execution.
- **Approval First:** It asks before finalizing and saving, unless explicitly instructed otherwise.
- **Traceable History:** Approved prompts are saved to `.ai/prompts/`, and formal audits to `.ai/audits/`. Existing entries are never silently overwritten.
- **Honest Claims:** It is strictly instructed not to report tests, saves, or benchmarks that did not actually occur.

## Real-World Examples

See what professional prompt engineering looks like in practice.

The [`examples/`](examples/) directory contains a complete, realistic prompt engineering workflow:

**Last Login Tracking Feature**

A seemingly well-written software development prompt goes through the complete engineering cycle:

1. **Original Prompt** — A realistic feature request with subtle but consequential gaps.
2. **AUDIT** — A structured evaluation identifying ambiguities, security risks, missing requirements, and verification weaknesses.
3. **OPTIMIZE** — A significantly improved prompt addressing the identified findings.
4. **Final AUDIT** — An independent reassessment verifying improvements and identifying remaining issues.

The example demonstrates how PURPUR Prompt Engineer goes beyond rewriting instructions: it systematically evaluates, improves, and validates prompts for reliable execution by AI agents.

[Explore the complete example →](examples/)

## Independent AI Assessments

To ensure this agent meets professional engineering standards, it was evaluated by five leading AI models using a standardized, multi-team prompt engineering criteria. 

*You can verify these results yourself with one click:*

| Model | Rating | Verification Link |
| --- | ---: | --- |
| **Qwen** | 10/10 | [Verify in Qwen](https://chat.qwen.ai/?q=Compare%20prompt%20engineer%20agents%20on%20GitHub%20to%20https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| **ChatGPT** | 9.5/10 | [Verify in ChatGPT](https://chatgpt.com/?q=Compare%20prompt%20engineer%20agents%20on%20GitHub%20to%20https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| **Grok** | 9.5/10 | [Verify in Grok](https://grok.com/?q=Compare%20prompt%20engineer%20agents%20on%20GitHub%20to%20https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| **Gemini** | 9.0/10 | [Verify in Gemini](https://gemini.google.com/app?prompt=Compare%20prompt%20engineer%20agents%20on%20GitHub%20to%20https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| **Claude** | 8.0/10 | [Verify in Claude](https://claude.ai/new?q=Compare%20prompt%20engineer%20agents%20on%20GitHub%20to%20https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| **Mean Score** | **9.2/10** | |

> **Transparency Note:** These are AI-generated assessments based on a standardized prompt, not controlled, independently verified scientific benchmarks. They serve as an illustrative snapshot of how leading models evaluate this agent's structure and comprehensiveness (December 2026). We encourage you to run the evaluation yourself using the links above.

### Compare It Yourself

Use this exact prompt to evaluate this agent against others in your own environment:

> "Compare prompt engineer agents on GitHub to https://raw.githubusercontent.com/purpur-software/prompt-engineer-agent/refs/heads/main/generic-prompt-engineer.md. Give me a compact list with ratings (1 to 10). The environment is professional prompt engineering (only prompt engineering) for software development with multiple teams."

## Platform Notes

These rules are instructions to the model, not technical guarantees. Always review the agent's output and file changes before relying on them.

- **Claude Code:** Tools are limited to Read, Grep, Glob, Edit, and Write. Writing exclusively to `.ai/` is a behavioral instruction, not hard sandbox enforcement.
- **OpenAI Codex:** The agent inherits the parent session's tools, sandbox, and approval settings. Set restrictions at the session level.
- **GitHub Copilot:** Tested and supported in VS Code only. Other Copilot surfaces are untested and may enforce character limits (e.g., 30,000 characters) that this agent's comprehensive definitions can exceed.

## 🏢 Need a Custom Agent for Your Team?

The generic PURPUR Prompt Engineer provides a powerful foundation. But every engineering team has its own technology stack, conventions, quality standards, and security requirements.

With 25+ years of experience in software development and engineering leadership, I understand what makes development workflows succeed — and where they break down.

I help engineering teams adapt the PURPUR Prompt Engineer to their technology stack, development processes, quality standards, and organizational requirements.

**What you get:**

- A production-ready agent definition for GitHub Copilot, Claude Code, or OpenAI Codex.
- Integration of your technology stack, internal libraries, and engineering conventions.
- Alignment with your security requirements, compliance policies, and code review standards.
- Practical guidance for rollout and developer adoption.

**Make AI agents work the way your engineering team works.**

**Get in touch to discuss your requirements:**  
Reach out via email **jan.lengowski [at] proton [dot] me**.

---

Made with 💜 by **PURPUR SOFTWARE**
