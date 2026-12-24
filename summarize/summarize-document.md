# Summarize as document (`@summarize-document`)

Distill the conclusions of the current conversation into a well-structured Markdown document. The document captures what was decided, established, and concluded — not the history of how we got there. It's meant for human readers, whether teammates, future-you, or an agent picking up the work later.

## Guidelines

Follow the text-refinement guidelines defined in `.cursor/rules/shared/text-refinement-guidelines.mdc`.

The document should be:

- **Conclusion-driven** — Present the final outcomes, decisions, and facts. No conversation history, no "we discussed X and then decided Y" — just the conclusions themselves.
- **Concise yet informative** — Capture everything worth remembering; leave out the deliberation that led there.
- **Friendly and approachable** — Write so that someone unfamiliar with the conversation can read it comfortably. Favor clear language and a natural tone.
- **Well-structured** — Use headings, lists, and short paragraphs to make the content easy to scan and reference later.
- **Faithful** — Reflect what was actually concluded. Flag unresolved items as open questions rather than inventing answers.

## What to include

Review the entire conversation and extract the conclusions:

- **Context and background** — The relevant starting conditions and what prompted the work.
- **Goals and requirements** — What we set out to achieve.
- **Decisions and rationale** — What was decided and why, including alternatives that were ruled out.
- **Technical details** — Relevant files, components, patterns, or implementation notes worth preserving.
- **Constraints and edge cases** — Anything that limits or shapes the work.
- **Open questions** — Anything left unresolved or flagged for future attention.

Organize these into a document that reads naturally. Use headings that fit the content — the list above is a guide, not a rigid template. Merge or split sections as the material warrants.

## Output format

Write the summary as a **Markdown file** (`.md`). Create the file in the workspace; do not only paste the content in chat.

- **Path** — If the user gives a file path (or folder + name), use it. If they do not, place the file at the **root of the project** (e.g. `summary-topic.md`).
- **Title and filename** — If the user gives a document title and/or filename, use those (derive a sensible filename from the title when only a title is given). If they do not, choose a **short, descriptive title** and a matching **kebab-case** `.md` filename that reflects the conversation’s conclusions.

The file should start with an H1 matching the chosen title, then the structured body from the guidelines above. After writing the file, tell the user the path and give a brief overview of what the document contains.
