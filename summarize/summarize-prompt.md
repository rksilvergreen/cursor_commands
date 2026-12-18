# Summarize as agent prompt (`@summarize-prompt`)

Distill the conclusions of the current conversation into a concise briefing prompt that can be handed to a fresh agent. The prompt should give that agent everything it needs to understand the context, goals, and decisions — without any conversation history or deliberation narrative.

## Guidelines

Follow the text-refinement guidelines defined in `.cursor/rules/shared/text-refinement-guidelines.mdc`.

The prompt should be:

- **Conclusion-driven** — State what was decided, agreed, or established as fact. Do not describe how the conversation arrived at those conclusions.
- **Concise yet informative** — Cover what matters, skip what doesn't. A briefing, not a transcript.
- **Friendly and clear** — Write in a natural, approachable tone. Prefer plain language. The reader should grasp the full picture quickly.
- **Self-contained** — The receiving agent has no access to this conversation. Every relevant conclusion and piece of context must be stated explicitly.
- **Faithful** — Don't add requirements or decisions that weren't concluded in the conversation. If something is unresolved, say so.

## What to include

Summarize the conversation's conclusions into a single, flowing prompt that covers:

- **What we're trying to do** — the goal or problem in plain terms.
- **Key decisions and conclusions** — what was agreed, chosen, or settled.
- **Important context** — relevant files, components, constraints, or background the new agent needs.
- **What to avoid** — approaches or directions that were ruled out, and why.
- **Open questions** — anything left unresolved that the new agent should be aware of.

There is no rigid section format. Organize the prompt however communicates the information most naturally — whether that's a few focused paragraphs, a short list, or a mix. Use your judgment based on the content.

## Output

Present the prompt directly in the conversation as a well-formatted message. Do **not** create or edit any files.
