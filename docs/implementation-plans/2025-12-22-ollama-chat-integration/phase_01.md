# Ollama Chat Integration - Phase 1: Add Ollama Health Check

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-an-implementation-plan to implement this plan task-by-task.

**Goal:** Detect Ollama availability during GenAiClient initialization

**Architecture:** Add health check function that pings Ollama endpoint, integrate into GenAiClient::new() alongside other provider checks

**Tech Stack:** Rust, reqwest (HTTP client), tokio (async runtime), genai crate

**Scope:** 6 phases from original design (phase 1 of 6)

**Codebase verified:** 2025-12-22

---

## Task 1: Add Ollama Health Check Function

**Files:**
- Modify: `crates/pattern_core/src/model.rs` (add function before `GenAiClient` impl block ~line 250)

**Step 1: Write the health check function**

Add this function before the `GenAiClient` impl block:

```rust
/// Check if Ollama is available at the given URL
async fn check_ollama_health(url: &str) -> bool {
    let client = match reqwest::Client::builder()
        .timeout(std::time::Duration::from_secs(2))
        .build()
    {
        Ok(c) => c,
        Err(_) => return false,
    };

    match client.get(url).send().await {
        Ok(response) => response.status().is_success(),
        Err(_) => false,
    }
}
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors (warnings OK)

---

## Task 2: Add Ollama Detection to GenAiClient::new()

**Files:**
- Modify: `crates/pattern_core/src/model.rs:284` (after COHERE check, before `Ok(Self {...})`)

**Step 1: Add Ollama endpoint detection**

After line 284 (the Cohere check), add:

```rust
        // Check for Ollama (no API key needed, just health check)
        let ollama_url = std::env::var("OLLAMA_URL")
            .unwrap_or_else(|_| "http://localhost:11434".to_string());
        if check_ollama_health(&ollama_url).await {
            tracing::debug!(url = %ollama_url, "Ollama available");
            available_endpoints.push(AdapterKind::Ollama);
        } else {
            tracing::debug!(url = %ollama_url, "Ollama not available");
        }
```

**Step 2: Verify it compiles**

Run: `cargo check -p pattern-core`
Expected: Compiles with no errors

---

## Task 3: Add Unit Test for Health Check

**Files:**
- Modify: `crates/pattern_core/src/model.rs` (add to `#[cfg(test)]` module at end of file)

**Step 1: Write the test**

Add to the existing `#[cfg(test)] mod tests` block:

```rust
    #[tokio::test]
    async fn test_ollama_health_check_returns_false_on_invalid_url() {
        // Should return false for unreachable URL
        let result = super::check_ollama_health("http://127.0.0.1:99999").await;
        assert!(!result, "Health check should return false for invalid URL");
    }

    #[tokio::test]
    async fn test_ollama_health_check_timeout() {
        // Should return false and not hang on non-responding host
        let start = std::time::Instant::now();
        let result = super::check_ollama_health("http://10.255.255.1:11434").await;
        let elapsed = start.elapsed();

        assert!(!result, "Health check should return false for timeout");
        assert!(elapsed < std::time::Duration::from_secs(5), "Should timeout within 5 seconds");
    }
```

**Step 2: Run tests to verify they pass**

Run: `cargo test -p pattern-core --lib -- check_ollama_health`
Expected: 2 tests pass

---

## Task 4: Commit Phase 1

**Step 1: Stage and commit**

```bash
git add crates/pattern_core/src/model.rs
git commit -m "feat(ollama): add health check for Ollama endpoint detection

- Add check_ollama_health() function with 2-second timeout
- Detect Ollama in GenAiClient::new() via OLLAMA_URL or localhost:11434
- Add unit tests for health check failure cases

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>"
```
