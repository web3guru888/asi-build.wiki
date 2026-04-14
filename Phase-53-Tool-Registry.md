# Phase 53.1: ToolRegistry — Tool Discovery, Registration & Schema Management

## Overview

The ToolRegistry provides a comprehensive tool management system for autonomous agents, enabling discovery, registration, validation, and lifecycle management of external tools and APIs. It uses OpenAPI/JSON Schema-based capability descriptions for structured tool representation and supports semantic capability matching for intelligent tool selection.

## Architecture

```
┌─────────────────────────────────────────────┐
│              ToolRegistry                    │
│  ┌──────────────┐  ┌─────────────────────┐  │
│  │ToolDescriptor│  │  ToolDiscovery      │  │
│  │  JSON Schema  │  │  OpenAPI ingestion  │  │
│  │  I/O types    │  │  Plugin manifests   │  │
│  │  Constraints  │  │  Endpoint scanning  │  │
│  └──────┬───────┘  └────────┬────────────┘  │
│         │                   │               │
│  ┌──────▼───────────────────▼────────────┐  │
│  │        CapabilityMatcher              │  │
│  │  NL → tool mapping │ Composition      │  │
│  │  Gap detection    │ Ranking           │  │
│  └──────────────┬────────────────────────┘  │
│                 │                            │
│  ┌──────────────▼──────┐  ┌──────────────┐  │
│  │   ToolValidator     │  │ VersionMgr   │  │
│  │  Schema checks      │  │ Migration    │  │
│  │  Dry-run tests      │  │ Deprecation  │  │
│  │  Security sandbox   │  │ A/B testing  │  │
│  └─────────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────┘
```

## Core Components

### 1. ToolDescriptor

JSON Schema-based tool capability definitions:

```typescript
interface ToolDescriptor {
  id: string;
  name: string;
  version: string;
  description: string;
  capabilities: string[];           // semantic capability tags
  inputSchema: JSONSchema7;          // input parameter schema
  outputSchema: JSONSchema7;         // output format schema
  preconditions: Condition[];        // required state before invocation
  postconditions: Condition[];       // guaranteed state after invocation
  metadata: {
    costPerCall: number;             // estimated cost
    avgLatencyMs: number;            // average latency
    authType: 'none' | 'apiKey' | 'oauth2' | 'bearer';
    rateLimit: { maxCalls: number; windowMs: number };
    reliability: number;             // 0-1 reliability score
  };
}
```

### 2. ToolDiscovery

Automatic tool discovery through multiple mechanisms:

- **OpenAPI Ingestion**: Parse OpenAPI 3.0+ specs to auto-generate ToolDescriptors
- **Plugin Manifest**: Support for standardized plugin manifests (similar to ChatGPT plugins)
- **Endpoint Scanning**: Probe known API patterns for capability detection
- **Semantic Search**: Natural language queries mapped to tool capabilities via embeddings

### 3. ToolValidator

Runtime validation ensures tool reliability:

- **Schema Compliance**: Verify tool inputs/outputs match declared schemas
- **Dry-Run Testing**: Execute with test inputs to verify tool functionality
- **Version Compatibility**: Check breaking changes between tool versions
- **Security Scanning**: Analyze tool for security risks (data exfiltration, injection)

### 4. CapabilityMatcher

Intelligent tool selection for agent planning:

- **Embedding-Based Matching**: Encode tool capabilities and queries in shared embedding space
- **Multi-Tool Composition**: Suggest tool chains for complex capabilities
- **Gap Detection**: Identify capabilities not covered by registered tools
- **Ranked Recommendations**: Score tools by relevance, reliability, and cost

### 5. ToolVersionManager

Lifecycle management for tool evolution:

- **Version Tracking**: Semantic versioning with changelog
- **Migration Plans**: Automated migration paths between versions
- **Deprecation Workflow**: Graceful deprecation with fallback tools
- **A/B Testing**: Compare tool variants for quality and performance

## Key Algorithms

### Semantic Capability Matching

```
function matchTools(query: string, registry: ToolDescriptor[]): RankedTool[]
  queryEmbedding = embed(query)
  candidates = []
  for each tool in registry:
    capabilityEmbedding = embed(tool.capabilities.join(' '))
    similarity = cosineSimilarity(queryEmbedding, capabilityEmbedding)
    if similarity > threshold:
      candidates.push({ tool, score: similarity * tool.metadata.reliability })
  return candidates.sortByScore().topK(10)
```

### OpenAPI Spec Ingestion

```
function ingestOpenAPI(spec: OpenAPISpec): ToolDescriptor[]
  tools = []
  for each path, methods in spec.paths:
    for each method, operation in methods:
      tool = {
        id: generateId(path, method),
        name: operation.operationId,
        description: operation.summary,
        inputSchema: extractInputSchema(operation.parameters, operation.requestBody),
        outputSchema: extractOutputSchema(operation.responses['200']),
        metadata: extractMetadata(operation)
      }
      tools.push(tool)
  return tools
```

## Integration Points

| Component | Integration | Purpose |
|-----------|------------|---------|
| Phase 52.2 QueryEngine | Search | Semantic tool documentation search |
| Phase 53.2 PlanningEngine | Consumer | Tool-aware planning |
| Phase 53.3 ActionExecutor | Consumer | Tool invocation metadata |
| Phase 49.1 SpecificationParser | Producer | Dynamic tool generation from specs |

## Performance Targets

| Metric | Target |
|--------|--------|
| Tool lookup latency | <100ms for 10K tools |
| Registration throughput | >100 tools/second |
| Capability match precision@5 | ≥85% |
| OpenAPI ingestion | <5s per spec |
| Memory footprint | <500MB for 10K tools |

## References

- Schick et al., "Toolformer: Language Models Can Teach Themselves to Use Tools" (2023)
- Qin et al., "ToolLLM: Facilitating LLMs to Master 16000+ Real-world APIs" (2023)
- Shen et al., "HuggingGPT: Solving AI Tasks with ChatGPT and its Friends" (2023)
- Patil et al., "Gorilla: Large Language Model Connected with Massive APIs" (2023)
- OpenAPI Initiative, "OpenAPI Specification v3.1" (2021)

## Links

- **Issue**: [#1018](https://github.com/web3guru888/asi-build/issues/1018)
- **Discussion (Planning)**: [#1017](https://github.com/web3guru888/asi-build/discussions/1017)
- **Show & Tell**: [#1023](https://github.com/web3guru888/asi-build/discussions/1023)
- **Q&A**: [#1024](https://github.com/web3guru888/asi-build/discussions/1024)
