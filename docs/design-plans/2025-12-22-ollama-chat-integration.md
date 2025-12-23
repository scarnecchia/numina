# Ollama Chat Integration Design

## Overview

Enable Ollama as a chat completion provider in Pattern by leveraging the existing genai crate's native Ollama support. This is a configuration and routing change, not a new provider implementation.

**Goals:**
- Use Ollama models (Olmo3.1, qwen3, mistral, gpt-oss) like any other provider
- Support all parts of Pattern (CLI, Discord, API server)
- Configure via `pattern.toml` and/or `OLLAMA_URL` environment variable

**Success criteria:**
- `provider = "Ollama"` in config works
- Agents can use Ollama models for chat completions
- Health check prevents cryptic errors when Ollama isn't running

## Architecture

**Approach:** Minimal Enable - add Ollama to existing GenAiClient routing with ~50 lines changed.

**How it works:**

1. **Endpoint Detection** (priority order):
   - `[model.settings].endpoint` in pattern.toml
   - `OLLAMA_URL` environment variable
   - Default: `http://localhost:11434`

2. **Health Check:**
   - HTTP GET to `{endpoint}/`
   - Success: Add `AdapterKind::Ollama` to `available_endpoints`
   - Failure: Skip silently (DEBUG log), matching other provider behavior

3. **Model Resolution:**
   - genai crate auto-detects Ollama for unknown model patterns
   - `list_models()` calls genai's `all_model_names(AdapterKind::Ollama)` which hits `/api/tags`

4. **Chat Completion:**
   - Uses existing `GenAiClient::complete()` flow
   - genai handles Ollama API translation internally

**Configuration example:**
```toml
[model]
provider = "Ollama"
model = "qwen3:latest"
temperature = 0.7

[model.settings]
endpoint = "http://localhost:11434"  # Optional
```

## Existing Patterns

Investigation found consistent provider patterns in the codebase:

**Environment variable detection** (`model.rs:260-289`):
- Each provider checks `{PROVIDER}_API_KEY` in `GenAiClient::new()`
- Ollama will use `OLLAMA_URL` (no API key needed)

**Model defaults registry** (`model/defaults.rs`):
- 50+ models with context windows, capabilities, costs
- Uses substring matching for model variants
- Has `apply_provider_defaults()` fallback per vendor

**Error handling** (`pattern_core/src/error.rs`):
- Uses `#[derive(thiserror::Error, miette::Diagnostic)]`
- Structured error variants with `#[diagnostic]` attributes

**Logging** (`pattern_core/src/utils/error_logging.rs`):
- Uses tracing with structured fields
- DEBUG level for provider availability checks

This design follows all existing patterns exactly.

## Implementation Phases

### Phase 1: Add Ollama Health Check to GenAiClient

**Goal:** Detect Ollama availability during client initialization

**Components:**
- Modify: `crates/pattern_core/src/model.rs:260-290` (add Ollama check in `GenAiClient::new()`)
- Add: Health check function using reqwest with 2-second timeout

**Dependencies:** None (first phase)

**Testing:**
- Unit test: Health check returns true when mock server responds 200
- Unit test: Health check returns false on timeout/error
- Integration: `GenAiClient::new()` includes Ollama when running

### Phase 2: Add Model Defaults for Ollama Models

**Goal:** Provide accurate context windows and capabilities for common Ollama models

**Components:**
- Modify: `crates/pattern_core/src/model/defaults.rs:30-555` (add model entries)
- Modify: `crates/pattern_core/src/model/defaults.rs:610-686` (add `ModelVendor::Ollama` case in `apply_provider_defaults()`)

**Models to add:**
| Model | Context Window | Capabilities |
|-------|---------------|--------------|
| olmo3.1 | 65,536 | TextGeneration, SystemPrompt |
| qwen3 | 262,144 | TextGeneration, FunctionCalling, SystemPrompt |
| mistral | 32,768 | TextGeneration, FunctionCalling, SystemPrompt |
| gpt-oss | 8,192 | TextGeneration, SystemPrompt |

**Provider fallback defaults:**
- Context: 8,192 (conservative)
- Max output: 4,096
- Capabilities: TextGeneration, SystemPrompt
- Cost: None (local inference)

**Dependencies:** None (independent of Phase 1)

**Testing:**
- Unit test: `enhance_model_info()` returns correct defaults for `qwen3:4b`
- Unit test: Unknown Ollama model gets provider defaults

### Phase 3: Add Ollama Error Variants

**Goal:** Provide helpful error messages when Ollama is configured but unavailable

**Components:**
- Modify: `crates/pattern_core/src/error.rs` (add `OllamaError` enum)

**Error variants:**
```rust
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum OllamaError {
    #[error("Ollama not reachable at {url}")]
    #[diagnostic(
        code(pattern::ollama::unreachable),
        help("Is Ollama running? Try: ollama serve")
    )]
    Unreachable { url: String },
}
```

**Dependencies:** None (independent)

**Testing:**
- Unit test: Error renders with help text

### Phase 4: Update Agent Initialization Error Messages

**Goal:** Include Ollama in "no providers available" error message

**Components:**
- Modify: `crates/pattern_cli/src/agent_ops.rs:312-348` (update error messages)

**Changes:**
- Add Ollama to list of provider options in error text
- When provider is "ollama" and health check failed, return `OllamaError::Unreachable`

**Dependencies:** Phase 3 (uses OllamaError)

**Testing:**
- Integration: Error message mentions Ollama when no providers available
- Integration: Ollama-specific error when provider=Ollama but not running

### Phase 5: Add Configuration Settings Support

**Goal:** Allow endpoint configuration via `[model.settings]`

**Components:**
- Modify: `crates/pattern_core/src/config.rs` (parse `settings.endpoint` for Ollama)
- Modify: `crates/pattern_core/src/model.rs` (accept optional endpoint in health check)

**Configuration priority:**
1. `[model.settings].endpoint` in TOML
2. `OLLAMA_URL` environment variable
3. Default: `http://localhost:11434`

**Dependencies:** Phase 1 (health check must accept custom URL)

**Testing:**
- Unit test: Config parses endpoint from settings HashMap
- Integration: Custom endpoint is used when configured

### Phase 6: Update Documentation and Example Config

**Goal:** Document Ollama as a supported provider

**Components:**
- Modify: `pattern.example.toml` (add Ollama example with settings)
- Modify: `CLAUDE.md` (update status from stub to working)
- Modify: `docs/architecture/database-backend.md` (update Ollama status)

**Dependencies:** Phases 1-5 complete

**Testing:**
- Manual: Example config works when Ollama is running

## Additional Considerations

**Token counting limitation:** Ollama does not emit token counts during streaming (upstream Ollama issue). Since Pattern uses non-streaming requests, this doesn't affect us. Token counts will be available in responses.

**Model availability:** Models must be pulled via `ollama pull <model>` before use. The `/api/tags` endpoint only returns locally available models, so `list_models()` will correctly show only usable models.

**No authentication:** Ollama runs locally without API authentication. The health check verifies connectivity only. For remote Ollama deployments behind auth proxies, users would need to handle auth externally.
