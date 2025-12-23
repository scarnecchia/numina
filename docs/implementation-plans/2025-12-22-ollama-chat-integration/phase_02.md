# Ollama Chat Integration - Phase 2: Add Model Defaults

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-an-implementation-plan to implement this plan task-by-task.

**Goal:** Provide accurate context windows and capabilities for common Ollama models

**Architecture:** Add model entries to defaults registry, add Ollama case to provider defaults fallback

**Tech Stack:** Rust

**Scope:** 6 phases from original design (phase 2 of 6)

**Codebase verified:** 2025-12-22

---

## Task 1: Add Ollama Model Entries to init_defaults()

**Files:**
- Modify: `crates/pattern_core/src/model/defaults.rs` (add after existing model entries, before function closes ~line 555)

**Step 1: Add Ollama model defaults**

Add these entries inside `init_defaults()` after the existing model definitions:

```rust
    // ========================================
    // Ollama Models (Local)
    // ========================================

    // Olmo 3.1 (Allen AI) - 64K context
    defaults.insert(
        "olmo3.1",
        ModelDefaults {
            context_window: 65_536,
            max_output_tokens: Some(8_192),
            capabilities: vec![
                ModelCapability::TextGeneration,
                ModelCapability::SystemPrompt,
            ],
            cost_per_1k_prompt: None,
            cost_per_1k_completion: None,
        },
    );

    // Qwen3 (Alibaba) - 256K context
    defaults.insert(
        "qwen3",
        ModelDefaults {
            context_window: 262_144,
            max_output_tokens: Some(8_192),
            capabilities: vec![
                ModelCapability::TextGeneration,
                ModelCapability::FunctionCalling,
                ModelCapability::SystemPrompt,
            ],
            cost_per_1k_prompt: None,
            cost_per_1k_completion: None,
        },
    );

    // Mistral - 32K context
    defaults.insert(
        "mistral",
        ModelDefaults {
            context_window: 32_768,
            max_output_tokens: Some(8_192),
            capabilities: vec![
                ModelCapability::TextGeneration,
                ModelCapability::FunctionCalling,
                ModelCapability::SystemPrompt,
            ],
            cost_per_1k_prompt: None,
            cost_per_1k_completion: None,
        },
    );

    // GPT-OSS - 8K context (conservative)
    defaults.insert(
        "gpt-oss",
        ModelDefaults {
            context_window: 8_192,
            max_output_tokens: Some(4_096),
            capabilities: vec![
                ModelCapability::TextGeneration,
                ModelCapability::SystemPrompt,
            ],
            cost_per_1k_prompt: None,
            cost_per_1k_completion: None,
        },
    );
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors

---

## Task 2: Add Ollama Case to apply_provider_defaults()

**Files:**
- Modify: `crates/pattern_core/src/model/defaults.rs:669` (add Ollama case before the `_` wildcard match)

**Step 1: Add Ollama provider defaults**

Before the `_ => {` catch-all case (~line 669), add:

```rust
        "ollama" => {
            model_info.context_window = 8_192; // Conservative default for unknown models
            model_info.max_output_tokens = Some(4_096);
            model_info.capabilities = vec![
                ModelCapability::TextGeneration,
                ModelCapability::SystemPrompt,
            ];
            // Local inference = no cost
            model_info.cost_per_1k_prompt_tokens = None;
            model_info.cost_per_1k_completion_tokens = None;
        }
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors

---

## Task 3: Add Unit Tests for Ollama Defaults

**Files:**
- Modify: `crates/pattern_core/src/model/defaults.rs` (add to `#[cfg(test)]` module)

**Step 1: Write the tests**

Add to the existing `#[cfg(test)] mod tests` block:

```rust
    #[test]
    fn test_ollama_qwen3_defaults() {
        let model_info = ModelInfo {
            provider: "ollama".to_string(),
            id: "qwen3:4b".to_string(),
            name: "qwen3:4b".to_string(),
            capabilities: vec![],
            max_output_tokens: None,
            cost_per_1k_completion_tokens: None,
            cost_per_1k_prompt_tokens: None,
            context_window: 0,
        };

        let enhanced = enhance_model_info(model_info);

        assert_eq!(enhanced.context_window, 262_144, "Qwen3 should have 256K context");
        assert!(enhanced.capabilities.contains(&ModelCapability::FunctionCalling));
        assert!(enhanced.cost_per_1k_prompt_tokens.is_none(), "Local model should have no cost");
    }

    #[test]
    fn test_ollama_unknown_model_gets_provider_defaults() {
        let model_info = ModelInfo {
            provider: "ollama".to_string(),
            id: "some-unknown-model:latest".to_string(),
            name: "some-unknown-model:latest".to_string(),
            capabilities: vec![],
            max_output_tokens: None,
            cost_per_1k_completion_tokens: None,
            cost_per_1k_prompt_tokens: None,
            context_window: 0,
        };

        let enhanced = enhance_model_info(model_info);

        assert_eq!(enhanced.context_window, 8_192, "Unknown Ollama model should get conservative 8K default");
        assert!(enhanced.cost_per_1k_prompt_tokens.is_none(), "Local model should have no cost");
    }
```

**Step 2: Run tests to verify they pass**

Run: `cargo test -p pattern-core --lib -- test_ollama`
Expected: 2 tests pass

---

## Task 4: Commit Phase 2

**Step 1: Stage and commit**

```bash
git add crates/pattern_core/src/model/defaults.rs
git commit -m "feat(ollama): add model defaults for Ollama models

- Add defaults for olmo3.1 (64K), qwen3 (256K), mistral (32K), gpt-oss (8K)
- Add Ollama case to apply_provider_defaults() with conservative 8K fallback
- All local models have None for cost (free inference)
- Add unit tests for Ollama model defaults

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>"
```
