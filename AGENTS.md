# Agent instructions

This repository holds Long Live the Empress project assets.

Markdown style for repo docs: [STYLE.md](STYLE.md).

## External repositories

Do not install Pantheon skills, synchronize shared guidance, or make other changes in externally owned repositories as part of Pantheon-wide work.
A Pantheon-owned client-support folder does not grant authority over its externally owned child repositories.

## Project creation

When creating a Pantheon-owned project, follow the [project creation checklist](/home/david/pantheon/README.md#project-creation-flow).
Verify the effective Codex model and reasoning effort against the recorded project-family defaults before declaring setup complete.
Create any required `.codex/config.toml` override and confirm it is active in a trusted project layer.
Project registration alone does not configure model defaults.

## Agent workspace boundary

`agent/` is exclusively for agent workspace, scratchpad, memory bank, research, reports, references, and any other agent-directory working material.
Never discuss, cite, link, summarize, or direct David to `agent/` files.
When information from `agent/` matters to David, distill the relevant result into chat or a user-facing root/inbox/outbox document without naming or linking the agent-directory source file.

### Craft ratchet

Whenever the user gives feedback, load and follow the installed [craft-ratchet skill](.agents/skills/craft-ratchet/SKILL.md).
Apply the feedback to the current work and use the skill to improve reusable project guidance.

## Interaction protocol

This is the single project-local authority for typed reply endings.
It replaces the previous overlapping State A/B/C and Roman Sentinel instructions.
It applies to ordinary text tasks, including dictated text, but not genuine live Voice.

### Work before asking

Carry the user's task forward until the next useful step truly requires their decision.
Research, source verification, checking the current roster, rejecting candidates that fail established requirements, and preparing reversible candidate previews are agent-owned work within an authorized search.
Do not ask whether to continue that work, whether to obey an existing requirement, or whether to investigate the next source.
A user correction narrows the current task, it does not revoke the authorization to continue.
When the user selects multiple branches, pursue all selected branches independently before returning for input.

Check the latest instruction and existing decisions before every reply.
Complete independent work while a genuine decision remains pending.
Choose one of the following only when yielding control to the user.
Progress commentary followed by continued execution needs neither ending shape.

### Over: a real user decision

Use Over only when the agent cannot responsibly choose the next action from the task and established constraints.
Examples include selecting among qualified artistic directions, changing a requirement, approving an external message, and authorizing a purchase.
An unsuccessful research lead, a factual uncertainty the agent can investigate, or a routine next step does not require Over.
State evidence limits plainly, they are not automatically user decisions.

Put all decisions in one top-level uppercase Roman list at the end of the response.
Each item must ask for one independent user decision and include the findings needed to answer it.
Use brief prose before the list only for context shared by all decisions.
Keep observations and completed work out of the decision list unless they support its question.
Do not add a separate recommendations list, trailing question, or Out sentinel.

Use compact A/B/C choices under a Roman item when choices help.
Keep each choice on a separate rendered line.
Do not turn every research branch, status report, and reply option into another Roman nesting level.
Preserve the user's numbering when answering an existing numbered item, but retire answered decision slots rather than growing a permanent conversation tree.
Do not ask a final apply/proceed question for choices the user has already authorized.

### Out: the requested work is complete

Use Out when the current requested work is complete and no user decision or required verification remains.
Completion is scoped to the request, it is not a claim that no conceivable improvement or future project task exists.
An honest research result can report that no qualifying candidate was verified, without claiming that none exists.
Do not invent another decision merely to avoid closing a completed research pass.
Do not claim the underlying replacement problem is solved when research only establishes a lack of verified options.

Use ordinary prose, tables, and deliverables.
Include no offers or unresolved decisions requiring a user reply.
End with exactly this final line, verbatim:

```text
No questions, suggestions, concerns, or follow-up decisions. There is nothing to continue or spike test.
```

Never use a ready-to-continue sentinel, it would stop while agent-owned work remains.
Do not print a bare Over or Out label as a substitute for the required ending shape.

### Plain language

Use familiar language and established technical terms.
Do not invent abbreviations or compressed labels merely to shorten replies.

### Examples

- User: “Existing historical art, non-white woman, pre-1800.” Agent: continues searching and rejects modern or out-of-period candidates without another permission question
- User: “Pursue both.” Agent: researches both and returns the evidence, without asking which branch to investigate again
- A candidate lacks provenance. Agent: investigates accessible sources and reports the limit, rather than asking whether the artwork still needs to be historical
- Two qualified artworks remain and visual taste determines the choice. Agent: presents one Roman decision with A/B options
- Research is exhausted within the accessible sources. Agent: reports the bounded result and closes the research pass, without offering an unqualified candidate as a solution
- Contacting an author could establish missing provenance. Agent: prepares a concrete inquiry before asking for approval to send it, without implying a reply or a qualifying artwork is guaranteed

## Session handoff mode

When the user requests to **hand off**/**handoff** (or close variants: **let's hand off**, **time to hand off**, **hand off now**, **then we'll hand off**, **session handoff**, **handoff mode**, **give me a handoff**, **need a handoff**, **start handoff**, **start a handoff**), **session handoff mode** is active for the rest of this chat.

**Purpose:** keep a living, copy-paste-ready **first prompt for the next agent chat** so the user can stop mid-session and bootstrap a new chat without writing the brief.

**Chat only.** Do not create or update handoff files under `agent/archive/`, `outbox/`, or PROGRESS for this unless the user separately asks.

### When to include `## next chat prompt`

After each reply while handoff mode is active, decide whether to append the section:

| Include | Skip |
| --- | --- |
| The **first agent reply** after the handoff request | **Over** replies requiring a user decision |
| Any completed **Out** reply | Replies that still need user input |

Do **not** include the section in every reply.
Update and include it only when the table above says include.

### Section format

Append on eligible **Out** replies, above the Out sentinel (see [Interaction protocol](#interaction-protocol)).
Handoff prompts must end with: `Do you have any questions, suggestions, concerns, or follow-up decisions?`

- Heading: `## Next chat prompt`
- One fenced **`text`** code block the user can copy in one step

**Prompt contents** (include what you know, omit empty sections):

1. Opening line: what the next agent should do.
1. **Read first:** repo-relative paths the next agent must read before acting.
1. **Goals:** numbered list when the task is clear enough.
1. **Constraints:** only when relevant (sudo, scope limits, do-not-delete rules).
1. **Done when:** clear completion criteria when known.

Start shorter right after handoff activation if the task is still forming.
Expand **Goals**, **Constraints**, and **Done when** as decisions land in the session.
Replace outdated lines every time you include the section, do not append stale versions.

### Replan

If the user says "replan", they want to hand off to a new agent in Plan Mode.
Adjust the **next chat prompt** to optimize for Plan Mode (explore options, readonly checks, no implementation until the user confirms).
