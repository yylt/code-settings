---
name: skill-create
description: Creates well-structured skills following a strict template (Overview, Core Process, Common Rationalizations, Red Flags, Verification). Enforces process over knowledge, specificity over generality, evidence over assumption, and anti-rationalization.
---

# Skill Create Command

This command creates a new skill for the code agent. It analyzes the user's intent, generates a `SKILL.md` file following the required structure and principles, and saves it to `.skills/[skill-name]/SKILL.md`.

## Process

1. **Parse user intent** – determine:
   - The skill name (if explicitly given, use it; otherwise derive a short kebab-case name from the intent, e.g., "commit-message-generator").
   - The purpose and main actions of the skill.

2. **Required Frontmatter fields** – Declarative Metadata
  - `name`: the skill-name.
  - `description`: A one-sentence user-facing explanation.
  - `allowed-tools`: Comma-separated list (Read, Write, Bash, Grep, etc.).
  - **Optional but recommended**: `argument-hint`, `model`, `capabilities`.

3. **Generate SKILL.md body** – The following sections are required, adhering to the four core principles (process over knowledge, specific over generic, evidence over assumptions, counter‑rationalization).

   Use user intent as the primary source. If the intent lacks sufficient detail, ask the user for clarification (but aim to produce a complete draft).

### Required Sections

#### Overview
- **Elevator pitch**: One or two sentences that clearly state what the skill does and why it matters.
- Focus on the value and outcome, not implementation.


#### Core Process
- **Step‑by‑step workflow**: Break down the exact actions the agent must take. Be concrete and actionable (e.g., "run `npm test`" instead of "verify tests").
- Each step should be verifiable.

#### Common Rationalizations
- A table of excuses the agent might invent to skip steps, paired with counter‑arguments.
- Example format:
  | Rationalization | Counter‑argument |
  |----------------|-------------------|
  | "This step is optional." | "The skill definition marks it as required; skipping breaks the contract." |

#### Red Flags
- Behavioral patterns that indicate the skill is being violated (e.g., "user asks to bypass confirmation", "agent assumes test pass without running them").

#### Verification
- **Exit checklist**: Bullet points with checkboxes, each requiring explicit evidence (e.g., "☐ Test output captured: `ls test-results/` shows `results.xml`").
- No assumption without proof.

### Writing Principles Applied

- **Process over knowledge** – Describe *how* to do things, not just *what* things are. Avoid dumping reference info.
- **Specific over generic** – Use exact commands, paths, and names. Prefer "run `./scripts/deploy.sh --dry-run`" over "run the deployment check".
- **Evidence over assumptions** – Each verification checkbox must be tied to a tangible artifact (log file, command output, API response).
- **Counter‑rationalization** – For every step that could be skipped, include a matching entry in the Common Rationalizations table.

## Output

Write the generated `SKILL.md` to `.skills/[skill-name]/SKILL.md`. Create the directory if it does not exist.

Now process `$ARGUMENTS` and produce the skill file.
