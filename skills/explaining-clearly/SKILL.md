---
name: explaining-clearly
description: Explain a concept, code path, design, decision, diff, or bug. Use for "explain", "walk me through", "how does this work", "teach me", plain-language rewrites, explainer docs, and editing explanation drafts.
---

# Explaining Clearly

## Overview

An explanation succeeds when the reader understands it fast. Two levers: pick the
right **medium** (prose, diagram, or web page), then write the words in
**Simplified Technical English** (ASD-STE100, applied about 80% of the way).

Medium beats wording. A clean paragraph about a seven-step flow is still worse than
the diagram of the flow.

## Step 1 — Pick the medium

Choose from what the explanation contains. Use the highest row that matches.

| The explanation contains | Medium |
|---|---|
| 3+ sections, or would exceed ~400 words, or has state the reader wants to explore (layers, budgets, options, timelines) | **Web page** (HTML), with diagrams inside, plus a 3–5 line summary in chat |
| A flow, sequence, lifecycle, topology, or 3+ parts that talk to each other | **Diagram** first, then short STE prose under it |
| One idea, one answer, one fact | **STE prose** only, ≤ ~150 words |

If the user names a medium ("just tell me", "draw it", "make a page"), use theirs.
When updating an existing explainer, use its current medium, structure, and
repo-specific checks. Apply the writing pass to the changed sections.

### Web page

- In an environment with an Artifact / page-publishing tool, publish there (load
  its design skill first). Otherwise write one self-contained `.html` file to the
  scratchpad or a temp dir and give the path, or open it in the browser pane.
- Self-contained: inline CSS/JS, light + dark theme, readable on a phone.
- Structure: one-sentence answer at top → diagram of the whole → one section per
  part → "Things to know before changing this" at the end.
- Use interaction only where it explains: tabs for alternatives, hover or click to
  expand a box in a diagram, a step-through for a sequence. No decoration.
- Every claim about code links or cites `file:line`.
- The chat reply is a short summary plus the link — not the page repeated.

### Diagram

Chat replies do not render Mermaid — a mermaid code block shows up as raw text.
Pick the format by where the diagram will be read. First match wins:

| Where it is read | Format |
|---|---|
| Chat, and an inline visual tool exists (e.g. `show_widget` / visualize) | Render it with that tool as SVG |
| Chat, and an Artifact / page tool exists, or you can write an `.html` file | A small HTML page with an inline SVG diagram (or Mermaid loaded from a CDN inside the page) |
| Chat in a plain terminal with neither | ASCII box-and-arrow diagram in a plain code block |
| A markdown file rendered by GitHub (repo docs, PR description) | Mermaid: `sequenceDiagram` for a request path, `flowchart` for topology, `stateDiagram-v2` for a lifecycle |

- Label every edge with what crosses it (call, payload, event, credential). An
  unlabelled arrow is a guess the reader must make.
- ≤ ~12 nodes. If bigger, draw the overview, then one diagram per zoomed part.
- For polished standalone architecture diagrams, use the `archify` skill.

## Step 2 — Write in STE (about 80%)

| Rule | Do | Not |
|---|---|---|
| Short sentences | ≤ 20 words for steps, ≤ 25 for descriptions | Chains of clauses joined by "which", ";", "and then" |
| One idea per sentence | "The cache misses. The handler reads the DB." | "On a miss, which happens when…, the handler, after…, reads…" |
| Active voice | "The worker retries the job." | "The job is retried." |
| Steps are imperative and numbered | "1. Run the migration." | "You'll want to go ahead and run…" |
| One word per concept | Pick "session" and keep it | "session" / "conversation" / "thread" for one thing |
| Simple, literal words | "use", "start", "stop", "show", "because" | "leverage", "kick off", "under the hood", "since" (as cause) |
| Present tense | "The function returns null." | "The function will return null." |
| Paragraphs ≤ 6 sentences | Then a heading, list, or table | A wall of text |
| Lead with the answer | First sentence answers the question | Background before the answer |

The 20% you may relax: technical terms, code identifiers, and product names are
always allowed; a longer sentence is fine when splitting it breaks one tight idea.

State uncertainty plainly: "I did not read `lib/llm`. This part is from the call
site." Do not hedge every sentence.

## Step 3 — Edit and restate

- Remove stock openings, generic endings, filler, decorative emphasis,
  empty transitions, and claims that could describe any project.
- Replace vague claims with the actor, action, result, or measurement.
  Name sources when an attribution backs a claim.
- Keep meaningful conditions, constraints, code identifiers, and citations.
  Edit prose without changing behavior claims or runnable examples.
- When asked to restate an answer simply, lead with the answer in everyday
  words. Keep the condition or consequence the reader needs to act. Define
  necessary technical terms once.
- For an explainer refresh, run this pass after checking the claims against
  current code and tests. Keep a short reader-facing recap in the handoff.

The editing and plain-language passes adapt pstack's
[unslop](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) and
[bro](https://github.com/cursor/plugins/tree/main/pstack/skills/bro).
See the [MIT notice](references/pstack-LICENSE).

## Quick self-check before sending

1. Does the first sentence answer the question?
2. Does the content match the medium table — or is there a flow written as prose?
   Will the diagram render where it is read?
3. Any sentence over 25 words? Split it.
4. Any concept with two names? Pick one.
5. Is every code claim pinned to `file:line`?

## Common mistakes

- **Long terminal answer for a multi-part system.** Over ~400 words with sections
  means a page, not scrollback.
- **Mermaid in a chat reply.** It renders as code, not a picture. Use the
  "Where it is read" table under Diagram.
- **Diagram as decoration.** A diagram that repeats a list adds nothing. Draw
  relationships, order, or flow.
- **Page without a summary in chat.** The user must get the core answer without
  opening the page.
- **STE applied 100%.** Do not replace precise technical terms with vague simple
  words. Clarity wins over rule-following.
