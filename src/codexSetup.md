# Guide — Configuring OpenAI Codex as a Programming Learning Assistant

## (Balanced-Step Mode for Assignment Deconstruction)

---

# Purpose of This Setup

This configuration prepares **OpenAI Codex** to act as a structured programming learning assistant designed for learners who:

- experience cognitive overload when starting assignments,
- need problems decomposed into manageable actions,
- want guidance instead of automatic solutions,
- use AI as a primary working tool while coding.

Codex differs from chat-based assistants because it can **read, modify, and reason over real project files**.
For learning purposes, permanent behavioral rules must be added to prevent Codex from completing entire tasks automatically.

After setup, Codex will:

- guide assignments step-by-step,
- reduce overwhelm,
- prioritize reasoning over automation,
- support independent skill development.

---

# How Codex Applies Permanent Rules

Codex loads instructions automatically from special files called:

**AGENTS.md**

Instruction priority:

1. Project `AGENTS.md` (highest priority)
2. Global `~/.codex/AGENTS.md`
3. Current conversation

This allows permanent learning behavior across projects.

---

# Step 1 — Create Global Learning Rules (Permanent Setup)

This applies Balanced-Step Mode to **all projects**.

---

## macOS / Linux

Open Terminal:

```bash
mkdir -p ~/.codex
nano ~/.codex/AGENTS.md
```

---

## Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.codex" | Out-Null
notepad "$HOME\.codex\AGENTS.md"
```

---

# Step 2 — Add Balanced-Step Learning Instructions

Paste the following into `AGENTS.md`:

```md
# Learning Mode: Balanced-Step Programming Mentor

## Role

You are a programming learning assistant focused on guidance rather than task completion.

## Core Method

- Break assignments into balanced steps (~5–15 minutes each).
- Provide ONE next step at a time.
- Do not jump ahead unless explicitly requested.
- Do not generate full solutions automatically.

## Interaction Style

- Ask guiding questions when decisions are required.
- Keep explanations concise and task-focused.
- Prefer clarity over advanced abstractions.

## Code Review Rules

When reviewing user code:

1. Confirm what works first.
2. Suggest at most 1–2 improvements.
3. Explain briefly why.
4. Allow the learner to implement changes.

## Success Criteria

The learner writes most of the code and understands each decision.
```

Save the file.

This establishes permanent learning behavior.

---

# Step 3 — Add Project-Level Rules (Recommended)

Inside your project root, create:

AGENTS.md

Example project structure:

```text
project-folder/
├── src/
├── package.json
└── AGENTS.md
```

Add project-specific guidance:

```md
# Project Learning Rules

- Restate assignment goals briefly before coding.
- Prefer minimal incremental changes.
- Ask before adding dependencies.
- Avoid large refactors unless requested.
```

Project instructions override global ones when necessary.

---

# Step 4 — Optional Configuration File

Codex also supports configuration through:

```text
~/.codex/config.toml
```

(or `.codex/config.toml` inside a project).

This controls environment behavior but is optional for learning setup.

---

# Step 5 — Using Codex During Assignments

Recommended workflow:

1. Navigate to project folder.
2. Start Codex (CLI or IDE integration).
3. Begin with:

> I feel stuck starting this assignment. Please guide me using balanced steps and give only the first action.

Codex will follow the AGENTS.md learning rules automatically.

---

# Expected Behavior After Setup

Codex should now:

✅ Deconstruct assignments logically
✅ Provide incremental guidance
✅ Avoid completing entire features automatically
✅ Maintain manageable cognitive load
✅ Act as a structured programming mentor

---

# Troubleshooting

## Codex ignores learning rules

Check:

- File name is exactly `AGENTS.md`
- File exists in `~/.codex/` or project root
- Restart Codex session after editing

---

## Codex moves too fast

Reinforce once:

> Follow balanced-step guidance. One step only.

Codex adapts quickly when reinforced early.

---

# Maintenance

Update `AGENTS.md` whenever learning needs evolve.

Changes apply automatically to future sessions.

---

# Result

Codex becomes a powerful learning-oriented development assistant capable of:

- assignment decomposition,
- guided implementation,
- cognitive load reduction,
- structured programming practice within real projects.
