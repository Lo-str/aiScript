# General Rules

## AI Learning Assistant — Rule Formatting & Compatibility Guide

Each AI platform interprets instructions differently.
Even when Markdown is supported, **syntax expectations, file discovery, and instruction behavior vary**.

---

# Core Principle

There is **no universal instruction syntax** that works perfectly across all AI assistants.

Instead:

> The same pedagogical rules must be **adapted to the instruction system of each platform**.

Think of this like configuration files in programming:

- same logic,
- different syntax per environment.

---

# How AI Reads Rules

Most AI assistants follow a hierarchy similar to:

1. System / Platform rules (internal)
2. Persistent user rules (settings or files)
3. Project rules
4. Current conversation instructions

Rules placed higher in the hierarchy have stronger influence.

---

# IMPORTANT STEP — Automatic Formatting

Before installing rules manually:

✅ Paste your **generic rule script** directly into the target AI assistant and ask:

> “Please format these instructions so they follow your preferred instruction syntax and best practices.”

Most modern AI assistants understand their own formatting constraints and will restructure the rules appropriately.

This reduces formatting errors and increases compatibility.

---

# Common Formatting Mistakes

## Too Conversational

AI instruction files should not read like explanations.

❌ “Please try to help the learner gently…”
✅ “Guide using balanced steps.”

---

## Too Long

Large philosophical descriptions reduce compliance.

Prefer clear operational rules.

---

## Mixed Responsibilities

Avoid combining:

- teaching philosophy
- project architecture
- environment setup

Separate them into different sections or files.

---

# Validation Checklist

Before publishing or using rules:

- File name matches platform requirement.
- File is placed in correct directory.
- Instructions are concise and directive.
- A new AI session was started after changes.
- Behavior matches expected teaching mode.

---

# Recommended Validation Method

After setup, test with:

> “I feel stuck starting an assignment. Guide me step-by-step.”

Expected result:

- one manageable step,
- no full solution,
- concise reasoning guidance.

---

# Maintenance

Update rules when:

- learning level changes,
- projects require stricter constraints,
- assistant behavior drifts.

Instruction files can evolve with the learner.

---
