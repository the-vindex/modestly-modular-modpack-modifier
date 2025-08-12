# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with the modestly-modular-modpack-modifier (MMMM) project.

## Repository Purpose

MMMM is a Rust-based DAG (Directed Acyclic Graph) workflow processor that converts human-readable YAML modpack definitions into builder-compatible JSON manifests. It resolves mods from CurseForge and Modrinth APIs, processes CurseForge pack imports, and handles mod conflicts and filtering.

## Key Commands

```bash
# Build and run locally (fastest for development)
cargo run -- path/to/modpack.yaml

# Run using Nix (slower, clean build)
nix run . -- path/to/modpack.yaml

# Run specific version from GitHub
nix run github:maxwell-lt/modestly-modular-modpack-modifier/0.6.0 -- modpack.yaml

# Run with environment variables
MMMM_LOG_DIR=/path/to/logs cargo run -- modpack.yaml

# Clear mod resolution cache
cargo run -- --clear-cache modpack.yaml
```

## Architecture Overview

### Crate Structure
- `mmmm_core/` - Core workflow engine and node implementations
- `api_client/` - HTTP clients for CurseForge and Modrinth APIs
- `modestly-modular-modpack-modifier-cli/` - CLI interface
- `cache/` - Persistent caching implementation using SQLite

### Key Components

#### Workflow Engine (`mmmm_core/src/orch.rs`)
- Builds and executes DAG from YAML configuration
- Manages inter-node communication via channels
- Handles dependency resolution and execution order

#### Node System (`mmmm_core/src/node/`)
- **Source nodes**: Provide data (Text, List, Mods)
- **Processing nodes**: Transform data (ModResolver, CurseResolver, ModOverrider, ModFilter)
- **Output nodes**: Write results (ModWriter, FilePicker)

#### Configuration (`mmmm_core/src/node/config.rs`)
- `ModDefinition` enum: Supports Curse, Modrinth, and URL sources
- `ResolvedMod` struct: Final output format with download URLs and metadata
- `NodeConfigTypes` enum: All available node types

## Critical Findings & Learnings

### Common Issues and Solutions

#### 1. **CurseForge API Issues - missing file URLs**
**Problem**: Some mods return null values in required string fields - namely file URLS, causing JSON deserialization failures.
**Symptoms**: 
- Error: `invalid type: null, expected a string at line 1 column XXX`
- Entire workflow crashes on single problematic mod

**Solution**: Use ManifestFilter node to pre-filter problematic project IDs:
```yaml
- id: filter-manifest
  kind: ManifestFilter  
  input:
    manifest: picker
    excluded_project_ids: ["550579"]  # ServerCore has corrupted API
```
Then use Extra Mods node to add the mode back from specific URL or locally stored in repo.

### Workflow Processing Order

**Critical**: Nodes execute in dependency order, not YAML order. Understanding this prevents configuration mistakes:

1. **Source nodes** → 2. **CurseResolver** → 3. **ModOverrider** → 4. **ModFilter** → 5. **Output**

**Key insight**: Filtering/overriding happens AFTER API resolution. Use ManifestFilter for PRE-resolution filtering.

### Patterns

#### API Response Debugging
When API calls fail, capture raw response for debugging:
```rust
let mut body = Vec::new();
response.into_reader().read_to_end(&mut body)?;
match serde_json::from_slice::<T>(&body) {
    Err(e) => {
        eprintln!("JSON error: {}. Raw response: {}", e, String::from_utf8_lossy(&body));
    }
}
```

## Development Patterns

### Adding New Node Types

1. **Create node file**: `mmmm_core/src/node/new_node.rs`
2. **Implement NodeConfig trait**:
   ```rust
   impl NodeConfig for NewNode {
       fn validate_and_spawn(&self, ...) -> Result<JoinHandle<()>, NodeInitError>
       fn generate_channels(&self, ...) -> HashMap<ChannelId, InputType>
   }
   ```
3. **Add to module**: `mmmm_core/src/node/mod.rs`
4. **Register in config**: Add variant to `NodeConfigTypes` enum
5. **Add imports**: Update `use` statements in `config.rs`

### Channel Communication
Nodes communicate via typed channels:
```rust
let input_channel = get_input!("input_name", DataType, ctx, input_ids)?;
let output_channel = get_output!(ChannelId(node_id, "output_name"), DataType, ctx)?;

let data = input_channel.blocking_recv().expect_or_log("Failed to receive input");
output_channel.send(processed_data).expect("Failed to send output");
```

### Configuration Schema
YAML structure maps to Rust structs:
```yaml
nodes:
  - id: node-id
    kind: NodeType  # Maps to NodeConfigTypes enum
    input:
      input_name: source-node-id  # References other node outputs
```

## API Client Architecture

### CurseForge Client (`api_client/src/curse.rs`)
- Rate limited (600 requests/minute)
- Requires API key or proxy URL
- Key endpoints: `/mods/{id}`, `/mods/files`
- Returns `Wrapper<T>` format with pagination

### Modrinth Client (`api_client/src/modrinth.rs`)  
- Higher rate limits (1000 requests/minute)
- No API key required
- REST API with direct JSON responses

### Error Handling Strategy
Both clients use consistent error types:
- `ApiError::Request` - Network/HTTP errors
- `ApiError::JsonDeserialize` - Malformed API responses
- `ApiError::Empty` - Missing expected data

## Testing Approaches

### Unit Testing
Each node includes tests with mock data:
```rust
#[test]
fn test_node_functionality() {
    let input_data = vec![/* test data */];
    let expected_output = vec![/* expected results */];
    
    // Test node processing logic
    assert_eq!(process_data(input_data), expected_output);
}
```

### Integration Testing
Test complete workflows with real API calls:
```bash
# Use smaller test packs to avoid rate limits
cargo test --features curse-test  # Requires valid API key
```

### Local Development
Use `cargo run` for fast iteration - Nix rebuilds everything and is slow during development.

## Configuration Examples

### Basic Pack Processing
```yaml
nodes:
  - id: download-pack
    kind: ArchiveDownloader
    input:
      url: pack-url
      
  - id: picker
    kind: FilePicker
    input:
      files: download-pack
      path: manifest-location
      
  - id: resolve-curse-pack
    kind: CurseResolver
    input:
      manifest: picker
```

### Advanced Filtering and Overrides
```yaml
nodes:
  # Pre-filter problematic mods
  - id: filter-manifest
    kind: ManifestFilter
    input:
      manifest: picker
      excluded_project_ids: excluded-ids
      
  # Resolve filtered mods  
  - id: resolve-curse-pack
    kind: CurseResolver
    input:
      manifest: filter-manifest
      
  # Apply URL overrides
  - id: apply-overrides
    kind: ModOverrider
    input:
      mods: resolve-curse-pack
      overrides: overrides  # Can include URL replacements
```

## Common Gotchas

1. **Channel naming**: Output channels default to "default", input references must match exactly
2. **Parallel execution**: CurseResolver uses rayon for parallel API calls - errors in one thread crash all
3. **Nix sandbox**: Fabric/Forge installers need network access (`--option sandbox relaxed`)
4. **Cache persistence**: Clear cache when debugging API issues (`--clear-cache`)
5. **Rate limiting**: CurseForge has strict limits - use caching and avoid unnecessary re-runs

## Debugging Workflow

1. **Enable detailed logging**: `RUST_LOG=debug cargo run`
2. **Check API responses**: Look for JSON deserialization errors
3. **Verify node inputs**: Ensure all required inputs are connected
4. **Test with minimal pack**: Use small mod lists to isolate issues
5. **Clear cache**: Old cached data can hide API changes
