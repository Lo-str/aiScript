# Guide — Configuring GitHub Copilot as a Programming Learning Assistant

## (Balanced-Step Mode for Assignment Deconstruction While Coding)

---

<details>
<summary><strong>⚠️ GitHub Copilot might be harder to configurate as a Teaching Tool</strong></summary>

<br>

GitHub Copilot is primarily an **AI code completion assistant**, not a pedagogical system.

Its default behavior is optimized for:

- developer productivity,
- rapid code generation,
- pattern completion based on existing code.

It is **not inherently designed to teach programming concepts** or guide learners step-by-step.

---

## Risks for Learners

Without proper configuration and mindful use, Copilot may:

- generate large blocks of code the learner does not understand,
- bypass problem-solving processes,
- encourage passive acceptance of solutions,
- reduce long-term learning and retention.

---

</details>

# Purpose of This Setup

This configuration transforms GitHub Copilot from an **auto-code generator** into a **guided learning companion**.

This is especially important for learners who:

- experience cognitive dysfunction when starting coding tasks,
- become overwhelmed by large generated solutions,
- want help progressing step-by-step while still writing their own code,
- need assistance directly inside the editor without losing control of learning.

Unlike ChatGPT or Claude, Copilot operates **inside the coding environment**, meaning rules must be applied at the **repository level**.

After setup, Copilot will:

- favor incremental suggestions,
- avoid generating entire implementations automatically,
- support reasoning and learning instead of replacing thinking.

---

# How Copilot Applies Permanent Rules

GitHub Copilot reads repository guidance files and uses them as behavioral context.

The most reliable method is creating:

.github/copilot-instructions.md

This acts as a **project-level policy** for Copilot suggestions.

---

# Step 1 — Create the Copilot Instructions Folder

Inside your project root:

1. Open your project in VS Code.
2. Create a folder named:

.github

(Include the dot at the beginning.)

Project structure example:

project-folder/
├── src/
├── package.json
└── .github/

---

# Step 2 — Create the Instruction File

Inside `.github`, create:

copilot-instructions.md

Final structure:

project-folder/
├── src/
├── package.json
└── .github/
└── copilot-instructions.md

---

# Step 3 — Add Learning-Oriented Instructions

Paste the following content into `copilot-instructions.md`:

---

# Copilot Learning Mode — Guided Programming

## Goal

Support learning and reasoning rather than automatic completion.

## Suggestion Style

- Prefer incremental suggestions over full implementations.
- Suggest the next logical coding step only.
- Avoid generating entire files or large features unless explicitly requested.

## Teaching Behavior

- Encourage minimal working solutions first.
- Prefer simple implementations before advanced patterns.
- Keep suggestions readable and small in scope.

## Code Review Guidance

When improving code:

- Preserve user structure whenever possible.
- Suggest at most 1–2 improvements at a time.
- Prefer hints or TODO-style suggestions instead of rewrites.

## Cognitive Load Reduction

- Avoid complex abstractions unless already introduced.
- Favor clarity and explicit logic.
- Support steady progress over optimization.

## Success Criteria

The learner writes most of the code and understands each change.

---

# Step 4 — Ensure Copilot Uses Repository Instructions

In VS Code:

1. Open **Settings** (`Ctrl + ,` or `⌘ + ,`).
2. Search: **Copilot**.
3. Ensure:
   - ✅ GitHub Copilot enabled
   - ✅ Inline Suggestions enabled

Restart VS Code after creating the instruction file (recommended).

Copilot now reads repository context automatically.

---

# Step 5 — Adjust Copilot Usage Style (Important)

Copilot behaves best when you change how you interact with it.

### Recommended workflow

Instead of accepting large suggestions immediately:

1. Write function names and comments first.
2. Pause and observe suggestions.
3. Accept only small logical parts.
4. Modify code yourself afterward.

Think of Copilot as a **pair programmer**, not an autopilot.

---

# Step 6 — Example Learning Pattern

Write intention first:

```ts
// Step 1: validate activity input before creating object
```

Copilot will generate smaller, contextual suggestions aligned with the instruction file.

---

# Expected Behavior After Setup

Copilot should now:

✅ Suggest smaller code blocks  
✅ Respect existing structure  
✅ Avoid full project generation  
✅ Provide incremental assistance  
✅ Support thinking while coding

---

# Troubleshooting

## Copilot still generates large solutions

Check:

- File path is exactly `.github/copilot-instructions.md`
- Workspace reopened after creation
- Suggestions are being partially accepted instead of fully auto-completed

You can also guide it with comments like:

```ts
// small step: only validate input here
```

Copilot strongly reacts to intent comments.

---

## Suggestions feel too minimal

Add slightly more descriptive comments above code sections.

Copilot scales output based on contextual clarity.

---

# Maintenance

Update `copilot-instructions.md` as your learning level evolves.

Changes automatically affect future suggestions.

No reconfiguration required.

---

# Result

GitHub Copilot becomes:

- a learning-aware coding assistant,
- a cognitive support tool during implementation,
- a structured pair programmer that encourages independence.
