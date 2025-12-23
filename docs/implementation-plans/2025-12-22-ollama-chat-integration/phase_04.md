# Ollama Chat Integration - Phase 4: Update Agent Initialization Error Messages

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-an-implementation-plan to implement this plan task-by-task.

**Goal:** Include Ollama in "no providers available" error message

**Architecture:** Update error messages in agent_ops.rs to guide users on Ollama setup

**Tech Stack:** Rust

**Scope:** 6 phases from original design (phase 4 of 6)

**Codebase verified:** 2025-12-22

---

## Task 1: Update Error Messages to Include Ollama

**Files:**
- Modify: `crates/pattern_cli/src/agent_ops.rs:312-348` (update error messages)

**Step 1: Add Ollama to provider list in error messages**

Find the error message that lists available providers (around line 312-348) and update to include Ollama. Look for text like "Set ANTHROPIC_API_KEY, GEMINI_API_KEY..." and update to:

```rust
"No models available. Set an API key (ANTHROPIC_API_KEY, GEMINI_API_KEY, OPENAI_API_KEY, GROQ_API_KEY, COHERE_API_KEY) or ensure Ollama is running at localhost:11434 (or set OLLAMA_URL)"
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-cli`
Expected: Compiles with no errors

---

## Task 2: Add Import for OllamaError

**Files:**
- Modify: `crates/pattern_cli/src/agent_ops.rs` (add import at top)

**Step 1: Add the import**

At the top of the file with other imports from pattern_core, add:

```rust
use pattern_core::error::OllamaError;
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-cli`
Expected: Compiles with no errors

---

## Task 3: Export OllamaError from pattern_core

**Files:**
- Modify: `crates/pattern_core/src/error.rs` or `crates/pattern_core/src/lib.rs` (ensure OllamaError is exported)

**Step 1: Verify or add export**

Check if OllamaError is exported. If not, ensure it's public and exported in the error module's public interface.

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-cli`
Expected: Compiles with no errors

---

## Task 4: Commit Phase 4

**Step 1: Stage and commit**

```bash
git add crates/pattern_cli/src/agent_ops.rs crates/pattern_core/src/error.rs
git commit -m "feat(ollama): update error messages to include Ollama guidance

- Add Ollama to list of provider options in error messages
- Import OllamaError for future Ollama-specific error handling
- Guide users to check if Ollama is running

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>"
```
