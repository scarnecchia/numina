# Ollama Chat Integration - Phase 3: Add Ollama Error Variants

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-an-implementation-plan to implement this plan task-by-task.

**Goal:** Provide helpful error messages when Ollama is configured but unavailable

**Architecture:** Add OllamaError enum with miette diagnostics following existing error patterns

**Tech Stack:** Rust, thiserror, miette

**Scope:** 6 phases from original design (phase 3 of 6)

**Codebase verified:** 2025-12-22

---

## Task 1: Add OllamaError Enum

**Files:**
- Modify: `crates/pattern_core/src/error.rs` (add new error enum after existing error types)

**Step 1: Add the error enum**

Find a suitable location after other error enums (around line 200-300 where other specialized errors are) and add:

```rust
/// Errors related to Ollama local model provider
#[derive(Debug, Error, Diagnostic)]
pub enum OllamaError {
    /// Ollama server is not reachable at the configured URL
    #[error("Ollama not reachable at {url}")]
    #[diagnostic(
        code(pattern::ollama::unreachable),
        help("Is Ollama running? Try: ollama serve")
    )]
    Unreachable {
        /// The URL that was attempted
        url: String,
    },

    /// Ollama health check failed
    #[error("Ollama health check failed at {url}: {reason}")]
    #[diagnostic(
        code(pattern::ollama::health_check_failed),
        help("Ensure Ollama is running and accessible at the specified URL")
    )]
    HealthCheckFailed {
        /// The URL that was checked
        url: String,
        /// The reason for failure
        reason: String,
    },
}
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors

---

## Task 2: Add Unit Test for Error Rendering

**Files:**
- Modify: `crates/pattern_core/src/error.rs` (add to `#[cfg(test)]` module if exists, or create one)

**Step 1: Write the test**

Add a test to verify error messages render correctly:

```rust
#[cfg(test)]
mod ollama_error_tests {
    use super::*;

    #[test]
    fn test_ollama_unreachable_error_message() {
        let err = OllamaError::Unreachable {
            url: "http://localhost:11434".to_string(),
        };

        let message = format!("{}", err);
        assert!(message.contains("Ollama not reachable"));
        assert!(message.contains("localhost:11434"));
    }

    #[test]
    fn test_ollama_health_check_failed_error_message() {
        let err = OllamaError::HealthCheckFailed {
            url: "http://localhost:11434".to_string(),
            reason: "connection refused".to_string(),
        };

        let message = format!("{}", err);
        assert!(message.contains("health check failed"));
        assert!(message.contains("connection refused"));
    }
}
```

**Step 2: Run tests to verify they pass**

Run: `cargo test -p pattern-core --lib -- ollama_error`
Expected: 2 tests pass

---

## Task 3: Commit Phase 3

**Step 1: Stage and commit**

```bash
git add crates/pattern_core/src/error.rs
git commit -m "feat(ollama): add Ollama-specific error types

- Add OllamaError enum with Unreachable and HealthCheckFailed variants
- Include miette diagnostics with helpful error messages
- Add unit tests for error message rendering

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>"
```
