# Summarize as implementation plan (`@summarize-plan`)

Distill the conclusions of the current conversation into a comprehensive, self-contained implementation plan that a fresh agent can execute without any access to this conversation.

## Mode check

This command is intended for **Plan mode**. Before doing anything else, check whether you are in a read-only mode (Plan or Ask). If you are in Agent mode — meaning you can edit files and run commands — **stop immediately** and tell the user:

> ⚠️ This command is meant to run in **Plan mode**. Please switch to Plan mode and run `@summarize-plan` again.

Do not produce the plan in Agent mode.

## Guidelines

Follow the text-refinement guidelines defined in `.cursor/rules/shared/text-refinement-guidelines.mdc`.

The plan should be:

- **Conclusion-driven** — Capture what was decided, not how we got there. No conversation history, no deliberation narrative — just the final outcomes and their rationale.
- **Self-contained** — A fresh agent with no prior context must be able to act on it directly. Every relevant fact, decision, and constraint must be stated explicitly.
- **Concise yet complete** — Include every decision and detail that matters for implementation; leave out everything else.
- **Friendly and clear** — Use a natural, approachable tone. Prefer plain language over jargon. Structure content so it's easy to scan and act on.
- **Faithful** — Do not introduce requirements or decisions that weren't concluded in the conversation. Flag anything that remains unresolved as an open question.

## Plan structure

Use the sections below. Omit any section the conversation has no conclusions for.

### 1. Overview
What is being built or changed, and why — in a few sentences.

### 2. Requirements and decisions
All agreed requirements, acceptance criteria, and final decisions. State each as a clear, actionable item.

### 3. Architecture and technical decisions
Architectural choices, technology selections, patterns, and data structures, each with its rationale.

### 4. Relevant codebase context
Every file, function, class, module, and dependency the implementer needs to know about. Use full paths relative to the workspace root, with brief descriptions of what each does and how it relates to the plan.

### 5. Implementation steps
Ordered steps to carry out the work. Each step should be specific enough to execute without guessing intent. Group related changes where it helps clarity.

### 6. Constraints and edge cases
Performance, compatibility, security, or other constraints, plus edge cases that were identified.

### 7. Rejected approaches
Approaches that were considered and explicitly ruled out, with the reason. This prevents the implementing agent from re-exploring dead ends.

### 8. What must not change
Files, interfaces, behaviors, or invariants that must remain untouched.

### 9. Testing and acceptance criteria
How to verify the implementation is correct — specific tests, manual checks, or success conditions.

## Final check

Before presenting the plan, re-read the conversation and verify that every conclusion is reflected. Call out anything missing or contradictory.

## Output

Present the plan directly in the conversation as a well-formatted message. Do **not** create or edit any files.
