# learn-gated
A strict, mastery-gated learning skill for AI agents to prevent information overload and enforce step-by-step execution.

# Learn Gated (`learn_gated` Agent Skill)

A strict, mastery-gated learning skill for AI agents (Gemini / Claude Code / compatible `SKILL.md` runtimes) designed to prevent passive reading, information overload, and fragmented focus.

## Core Mechanisms

- **Atomic Micro-Pieces:** Decomposes complex topics into 100–200 word sequential blocks.
- **Two-Tier Verification Gates:** Single-action atomic checks during learning, followed by fresh multi-step synthesis challenges at the end of each stage.
- **Collapsible Progress Bar:** Hidden inside `<details>` by default to prevent overwhelm while tracking completion.
- **3-Tier Jargon Triage:** Separates blocking prerequisites from black-box context and omits non-essential noise.
- **Spaced Repetition & Time Audit:** Re-tests past friction points and compares estimated vs. actual elapsed time per stage.

## Installation

Copy `skills/learn_gated` into your agent's skills directory, or paste the contents of `skills/learn_gated/SKILL.md` into your custom skill configuration.

## Usage

```text
@learn_gated <topic>
