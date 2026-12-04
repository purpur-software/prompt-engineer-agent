# PURPUR Prompt Engineer

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status: Stable](https://img.shields.io/badge/Status-Stable-green)

**Professional prompt engineering for reliable AI agent workflows.**

PURPUR Prompt Engineer is a specialized agent for creating, evaluating, auditing, and optimizing prompts and agent definitions. It is designed for professional software development environments where quality, consistency, and traceability matter.

## The Problem PURPUR Prompt Engineer Solves

We've all been there: you ask an AI coding agent to "build a simple Todo app," and it produces something that technically works but overlooks validation, edge cases, accessibility, testing, and maintainability.

Getting reliable results requires much more detailed instructions. You could write a comprehensive specification yourself every time — but that's exactly the work you want AI to help you with.

**That's why PURPUR Prompt Engineer exists.**

PURPUR Prompt Engineer transforms high-level intent into structured, actionable, and model-aware prompts that give AI agents clearer requirements, explicit constraints, and verifiable acceptance criteria.

**Spend less time writing instructions. Spend more time building software.**

## Why PURPUR Prompt Engineer?

Most prompt-engineering assistants focus on improving wording. PURPUR focuses on improving the quality of instructions that AI agents actually execute.

- **Dedicated focus** — Exclusively prompt engineering. No code implementation, feature development, or workflow execution.
- **Critical by design** — Challenges assumptions, identifies weaknesses, and distinguishes genuine problems from unnecessary improvements.
- **Systematic AUDIT** — Evaluates prompt quality, execution feasibility, and verification reliability using structured criteria.
- **Model-aware** — Considers the capabilities and limitations of different AI models.
- **Traceable revisions** — Supports versioned prompts, documented decisions, audit results, and revision history.
- **Team-ready** — Promotes consistent prompt engineering practices across projects, agents, and development teams.

The goal isn't to produce longer prompts. It's to produce better instructions and more reliable execution.

## In Practice: From Vague to Executable

<details>

  <summary>
    <strong>👀 See a Practical Prompt Optimization Example (Click to expand)</strong>
  </summary>

**❌ Original Prompt (Typical Developer Request)**

> "Build me a todo app in React. It should let me add tasks, mark them complete, and delete them. Make it look nice and save the tasks so they don't disappear when I refresh."

**✅ PURPUR-Optimized Prompt (Detailed Implementation Specification)**

<details>

  <summary>View the full optimized prompt (100+ lines)</summary>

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

</details>

*💡 **What changed**: The original prompt leaves critical decisions to the AI (validation logic, accessibility, testing, error handling, state management). The optimized prompt eliminates guesswork by specifying requirements, constraints, acceptance criteria, and verification steps — giving the coding agent a much clearer implementation target.*

</details>

## Cross-Model Evaluations

PURPUR Prompt Engineer has been evaluated by five AI models against the same professional multi-team prompt-engineering criteria.

| Model           |     Rating | Links                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------- | ---------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ChatGPT         |     9.5/10 | [Run in ChatGPT](https://chatgpt.com/?q=Compare%20prompt%20engineer%20agents%20on%20github%20to%20%28https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md%29.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| Gemini          |     9.0/10 | [Open Gemini](https://gemini.google.com/app)                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Qwen            |      10/10 | [Open Qwen](https://chat.qwen.ai/)                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Grok            |     9.5/10 | [Run in Grok](https://grok.com/?q=Compare+prompt+engineer+agents+on+github+to+\(https:%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md\).+Give+me+a+compact+list+with+ratings+\(1+to+10\).+The+environment+is+professional+prompt+engineering+\(only+prompt+engineering\)+for+software+development+with+multiple+teams.)                                                                               |
| Claude          |     8.0/10 | [Run in Claude](https://claude.ai/new?q=Compare%20prompt%20engineer%20agents%20on%20github%20to%20%28https%3A%2F%2Fraw.githubusercontent.com%2Fpurpur-software%2Fprompt-engineer-agent%2Frefs%2Fheads%2Fmain%2Fgeneric-prompt-engineer.md%29.%20Give%20me%20a%20compact%20list%20with%20ratings%20%281%20to%2010%29.%20The%20environment%20is%20professional%20prompt%20engineering%20%28only%20prompt%20engineering%29%20for%20software%20development%20with%20multiple%20teams.) |
| **Mean rating** | **9.2/10** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

These ratings represent AI-generated assessments, not controlled scientific benchmarks. They are indicative evaluations rather than independently verified performance measurements.

Evaluation snapshot: December 2026

## Compare It Yourself

Evaluate GitHub prompt-engineering agents using exactly the same criteria.

**Comparison prompt:**

> Compare prompt engineer agents on github to (https://raw.githubusercontent.com/purpur-software/prompt-engineer-agent/refs/heads/main/generic-prompt-engineer.md). Give me a compact list with ratings (1 to 10). The environment is professional prompt engineering (only prompt engineering) for software development with multiple teams.

**Keep the prompt unchanged** to maintain comparable evaluation conditions.

## Installation

PURPUR Prompt Engineer supports multiple AI development environments.

**GitHub Copilot**

Copy the agent definition into your project's `.github/agents/` directory.

**Claude Code**

Copy the agent definition into `.claude/agents/`.

**OpenAI Codex**

Copy the agent definition into `.codex/agents/`.

Refer to the repository for platform-specific agent definitions and installation instructions.

## Professional Prompt Engineering

PURPUR Prompt Engineer is designed for teams that want more control over how AI agents interpret and execute instructions.

Whether you're creating a single specialized agent or coordinating a multi-agent development environment, the objective remains the same:

**Better prompts. Clearer requirements. More reliable AI work.**

---

**Repository:** [github.com/purpur-software/prompt-engineer-agent](https://github.com/purpur-software/prompt-engineer-agent)

### 🏢 Need a Custom Agent for Your Team?

The generic PURPUR Prompt Engineer provides a powerful foundation. But every engineering team has its own technology stack, conventions, quality standards, and security requirements.

With 25+ years of experience in software development and engineering leadership, I understand what makes development workflows succeed — and where they break down.

I specialize in adapting the PURPUR Prompt Engineer into a **custom AI agent tailored to your organization's engineering environment.**

**What you get:**
- A production-ready agent definition for GitHub Copilot, Claude Code, or OpenAI Codex.
- Integration of your technology stack, internal libraries, and engineering conventions.
- Alignment with your security requirements, compliance policies, and code review standards.
- Practical guidance for rollout and developer adoption.

**Make AI agents work the way your engineering team works.**

**Get in touch to discuss your requirements:**

[jan.lengowski@proton.me](mailto:jan.lengowski@proton.me)

---

Made with 💜 by **PURPUR SOFTWARE**
