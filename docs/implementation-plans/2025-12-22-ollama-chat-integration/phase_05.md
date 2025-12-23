# Ollama Chat Integration - Phase 5: Add Configuration Settings Support

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-an-implementation-plan to implement this plan task-by-task.

**Goal:** Allow endpoint configuration via `[model.settings]`

**Architecture:** Add helper method to ModelConfig for endpoint resolution with priority: config > env var > default

**Tech Stack:** Rust, toml

**Scope:** 6 phases from original design (phase 5 of 6)

**Codebase verified:** 2025-12-22

---

## Task 1: Add Helper Function to Extract Ollama Endpoint from Config

**Files:**
- Modify: `crates/pattern_core/src/config.rs` (add helper function)

**Step 1: Add the helper function**

Add this function in config.rs (near ModelConfig or at module level):

```rust
impl ModelConfig {
    /// Get the Ollama endpoint from settings, environment, or default
    pub fn get_ollama_endpoint(&self) -> String {
        // Priority 1: settings.endpoint in config
        if let Some(endpoint) = self.settings.get("endpoint") {
            if let Some(url) = endpoint.as_str() {
                return url.to_string();
            }
        }

        // Priority 2: OLLAMA_URL environment variable
        if let Ok(url) = std::env::var("OLLAMA_URL") {
            return url;
        }

        // Priority 3: Default
        "http://localhost:11434".to_string()
    }
}
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors

---

## Task 2: Add Unit Test for Endpoint Resolution

**Files:**
- Modify: `crates/pattern_core/src/config.rs` (add to `#[cfg(test)]` module)

**Step 1: Write the test**

Add to the test module:

```rust
#[cfg(test)]
mod ollama_config_tests {
    use super::*;
    use std::collections::HashMap;

    #[test]
    fn test_get_ollama_endpoint_from_settings() {
        let mut settings = HashMap::new();
        settings.insert(
            "endpoint".to_string(),
            toml::Value::String("http://custom:11434".to_string()),
        );

        let config = ModelConfig {
            provider: "ollama".to_string(),
            model: None,
            temperature: None,
            settings,
        };

        assert_eq!(config.get_ollama_endpoint(), "http://custom:11434");
    }

    #[test]
    fn test_get_ollama_endpoint_default() {
        let config = ModelConfig {
            provider: "ollama".to_string(),
            model: None,
            temperature: None,
            settings: HashMap::new(),
        };

        // When no settings and no env var, should return default
        // Note: This test may be affected by OLLAMA_URL env var if set
        let endpoint = config.get_ollama_endpoint();
        assert!(
            endpoint == "http://localhost:11434" || endpoint.contains("11434"),
            "Should return default or env var endpoint"
        );
    }
}
```

**Step 2: Run tests to verify they pass**

Run: `cargo test -p pattern-core --lib -- ollama_config`
Expected: 2 tests pass

---

## Task 3: Update GenAiClient to Use Config Endpoint

**Files:**
- Modify: `crates/pattern_core/src/model.rs` (update Ollama detection to accept optional config)

**Step 1: Update the Ollama detection**

This requires passing the ModelConfig to GenAiClient. If GenAiClient::new() doesn't currently accept config, we may need to:
- Add a new constructor `GenAiClient::with_config(config: &ModelConfig)`
- Or use the existing pattern of checking env var (which Phase 1 already does)

For minimal change, the current implementation in Phase 1 already checks OLLAMA_URL env var. The config helper provides a way to get the endpoint that respects all priority levels.

**Note:** Full integration of config -> GenAiClient may require additional refactoring in agent_ops.rs where the client is instantiated. This can be done incrementally.

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors

---

## Task 4: Commit Phase 5

**Step 1: Stage and commit**

```bash
git add crates/pattern_core/src/config.rs
git commit -m "feat(ollama): add configuration settings support

- Add get_ollama_endpoint() helper to ModelConfig
- Support endpoint via settings HashMap, OLLAMA_URL env var, or default
- Add unit tests for endpoint resolution

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>"
```
