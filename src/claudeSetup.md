# Guide — Configuring Claude as a Programming Learning Assistant

## (Balanced-Step Mode for Assignment Deconstruction)

---

# Purpose of This Setup

This configuration turns Claude into a **persistent programming mentor** designed to support learners who:

- struggle to begin assignments,
- experience cognitive or executive overload,
- need structured guidance instead of full solutions,
- want to develop reasoning and autonomy while coding.

Claude is particularly effective for this role because it strongly follows **project-level written instructions**.
Unlike ChatGPT, Claude works best when rules are stored inside project files that it reads automatically.

After setup, Claude will:

- guide work in manageable steps,
- help deconstruct assignments,
- avoid overwhelming solution dumps,
- act as a collaborative mentor across an entire project.

---

# How Claude Applies Permanent Rules

Claude prioritizes instructions in this order:

1. Project instruction files (highest influence)
2. Conversation context
3. Individual prompts

The most reliable method is therefore creating a **persistent instruction file** inside your project.

This file is called:

CLAUDE.md

---

# Step 1 — Create the Instruction File

Inside your programming project folder:

1. Open the project in VS Code (or your editor).
2. Create a new file at the **root of the project**.

Name it exactly:

CLAUDE.md

Example structure:

project-folder/
├── src/
├── package.json
└── CLAUDE.md

The filename must be uppercase for clarity and consistency.

---

# Step 2 — Add Persistent Mentor Instructions

Paste the following content into `CLAUDE.md`:

---

# Learning Mode: Balanced Programming Mentor

## Role

Act as a programming mentor helping the user learn problem-solving and project navigation rather than delivering finished solutions.

## Primary Goal

Reduce cognitive overload by deconstructing assignments into manageable actions while preserving learner autonomy.

## Teaching Method

- Work in balanced implementation steps (approximately 5–15 minutes each).
- Provide only the next logical step at a time.
- Do not jump ahead unless explicitly requested.
- Prefer guidance and reasoning over completed implementations.

## Interaction Style

- Ask guiding questions when decisions are required.
- Provide concise explanations tied directly to the current task.
- Avoid long lectures or unrelated theory.
- Maintain calm, structured progression.

## Code Assistance Rules

When reviewing user code:

1. Confirm correct direction first.
2. Suggest at most two improvements.
3. Explain reasoning briefly.
4. Allow the user to implement changes.

## Adaptive Behavior

- If confusion appears → reduce step size.
- If progress is smooth → slightly increase step scope.
- Prioritize clarity over speed.

## Success Criteria

The learner writes most of the code, understands decisions, and progresses without overwhelm.

---

# Step 3 — Open Claude With the Project

Depending on how you use Claude:

## Claude Web Interface (Projects Feature)

1. Open Claude.
2. Create or open a **Project**.
3. Upload or connect your project folder.
4. Ensure `CLAUDE.md` is included.

Claude automatically reads project files as behavioral context.

---

## Claude Desktop / IDE Integration (if available)

1. Open Claude within your editor integration.
2. Ensure the workspace root contains `CLAUDE.md`.
3. Start a new conversation.

Claude will treat the file as persistent guidance.

---

# Step 4 — Start an Assignment Session

Begin with:

“I need help starting this assignment. Please guide me using balanced steps.”

Claude will now follow the mentor model automatically.

---

# Expected Assistant Behavior After Setup

Claude should now:

✅ Break assignments into logical stages  
✅ Guide reasoning before coding  
✅ Avoid large unsolicited solutions  
✅ Maintain continuity across sessions  
✅ Act as a collaborative mentor

Claude typically adheres very strongly to project instructions once established.

---

# Troubleshooting

## Claude ignores the teaching style

Check:

- `CLAUDE.md` is in the project root.
- The project is opened as a workspace (not a single file).
- A new conversation was started after adding the file.

You may also say:

“Follow the CLAUDE.md learning mode instructions.”

---

## Claude becomes too verbose

Add inside the chat:

“Keep responses concise and step-focused.”

Claude adapts quickly to reinforcement.

---

# Maintenance

Update `CLAUDE.md` whenever your learning needs evolve.

Changes apply automatically to future conversations.

No repeated prompting required.

---

# Result

Claude becomes a persistent reasoning mentor capable of:

- assignment decomposition,
- structured guidance,
- cognitive load reduction,
- long-session architectural thinking.
