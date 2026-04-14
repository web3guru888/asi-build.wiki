# Phase 53.3: ActionExecutor — Sandboxed Tool Invocation & Error Recovery

## Overview

The ActionExecutor provides a robust execution engine for autonomous agent tool invocations. It handles parameter validation, sandboxed execution with resource isolation, comprehensive error handling with retry strategies, structured output parsing, and full execution tracing for observability. The system ensures reliable tool use even with untrusted or unreliable external services.

## Architecture

```
┌──────────────────────────────────────────────────┐
│               ActionExecutor                      │
│  ┌────────────────────────────────────────────┐  │
│  │          InvocationEngine                   │  │
│  │  Parameter marshalling │ Schema validation  │  │
│  │  Sync/async modes     │ Rate limiting       │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│  ┌──────────────▼─────────────────────────────┐  │
│  │         ExecutionSandbox                    │  │
│  │  ┌──────────┐ ┌───────────┐ ┌───────────┐ │  │
│  │  │ Resource │ │ Filesystem│ │  Network   │ │  │
│  │  │ Limits   │ │ Isolation │ │  Policy    │ │  │
│  │  └──────────┘ └───────────┘ └───────────┘ │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│  ┌──────────────▼──────┐  ┌────────────────────┐ │
│  │    ErrorHandler      │  │   OutputParser     │ │
│  │  Classification      │  │  Schema validation │ │
│  │  Retry strategies    │  │  NL parsing        │ │
│  │  Fallback selection  │  │  Multi-modal       │ │
│  │  Graceful degrade    │  │  Confidence score  │ │
│  └─────────────────────┘  └────────────────────┘ │
│                                                   │
│  ┌────────────────────────────────────────────┐  │
│  │          ExecutionTracer                    │  │
│  │  Action logs │ I/O recording │ Metrics     │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

## Core Components

### 1. InvocationEngine

Core tool calling mechanism with full parameter management:

```typescript
interface InvocationConfig {
  mode: 'sync' | 'async';
  timeoutMs: number;
  maxConcurrent: number;
  rateLimiter: RateLimitConfig;
  retryPolicy: RetryPolicy;
}

interface Action {
  toolId: string;
  parameters: Record<string, unknown>;
  context: ActionContext;
  priority: 'low' | 'medium' | 'high' | 'critical';
}

interface ActionResult {
  status: 'success' | 'failure' | 'timeout' | 'cancelled';
  output: unknown;
  executionTimeMs: number;
  retryCount: number;
  trace: ExecutionTrace;
}
```

**Execution modes**:
- **Synchronous**: Block until result (default for single actions)
- **Asynchronous**: Fire-and-forget with callback/promise
- **Batch**: Execute multiple actions with dependency ordering
- **Streaming**: Progressive output for long-running tools

### 2. ExecutionSandbox

Isolated execution environment for security and resource control:

```typescript
interface SandboxConfig {
  resources: {
    maxCpuMs: number;          // CPU time limit
    maxMemoryMb: number;       // Memory limit
    maxDiskMb: number;         // Disk I/O limit
    maxNetworkKb: number;      // Network bandwidth limit
  };
  permissions: {
    networkAccess: NetworkPolicy;
    fileSystemAccess: FSPolicy;
    environmentVars: string[];
    allowedDomains: string[];
  };
  isolation: 'process' | 'container' | 'vm';
}
```

**Isolation levels**:
- **Process**: OS-level process isolation with resource cgroups
- **Container**: Docker-based isolation for untrusted tools
- **VM**: Full VM isolation for maximum security

### 3. ErrorHandler

Comprehensive error management with intelligent recovery:

```typescript
interface RetryPolicy {
  maxRetries: number;
  baseDelayMs: number;
  maxDelayMs: number;
  backoffMultiplier: number;
  jitter: boolean;
  retryableErrors: ErrorClass[];
  fallbackTools: string[];
}

enum ErrorClass {
  TRANSIENT = 'transient',       // Network timeout, rate limit
  PERMANENT = 'permanent',       // Invalid params, auth failure
  RESOURCE = 'resource',         // Out of memory, quota exceeded
  VALIDATION = 'validation',     // Schema mismatch
  UNKNOWN = 'unknown'
}
```

**Recovery strategies**:
1. **Exponential Backoff + Jitter**: For transient errors (network, rate limits)
2. **Parameter Adjustment**: Auto-correct invalid parameters when possible
3. **Fallback Tool Selection**: Switch to alternative tools with same capability
4. **Graceful Degradation**: Return partial results when full execution fails

### 4. OutputParser

Structured result extraction from tool outputs:

- **Schema Validation**: Validate output against ToolDescriptor.outputSchema
- **Natural Language Parsing**: Extract structured data from text outputs using LLM
- **Multi-Modal Handling**: Process text, images, data tables, and files
- **Confidence Scoring**: Rate parsing reliability for downstream decision-making

```typescript
interface ParsedOutput {
  structured: Record<string, unknown>;  // Schema-validated data
  raw: string;                          // Original output
  confidence: number;                   // 0-1 parsing confidence
  warnings: string[];                   // Parsing issues
}
```

### 5. ExecutionTracer

Full observability for debugging and analysis:

```typescript
interface ExecutionTrace {
  traceId: string;
  spans: TraceSpan[];
  startTime: Date;
  endTime: Date;
  totalDurationMs: number;
  metrics: {
    toolInvocations: number;
    retries: number;
    errors: number;
    bytesTransferred: number;
  };
}

interface TraceSpan {
  spanId: string;
  operation: string;
  input: unknown;
  output: unknown;
  durationMs: number;
  status: 'ok' | 'error';
  children: TraceSpan[];
}
```

## Key Algorithms

### Retry with Exponential Backoff

```
function executeWithRetry(action: Action, policy: RetryPolicy): ActionResult
  for attempt in 0..policy.maxRetries:
    try:
      result = sandbox.execute(action)
      if result.status == 'success':
        return result
    catch error:
      if not isRetryable(error, policy):
        if policy.fallbackTools.length > 0:
          return tryFallback(action, policy.fallbackTools)
        throw error
      delay = min(
        policy.baseDelayMs * (policy.backoffMultiplier ^ attempt),
        policy.maxDelayMs
      )
      if policy.jitter:
        delay *= random(0.5, 1.5)
      sleep(delay)
  
  return ActionResult { status: 'failure', retryCount: policy.maxRetries }
```

### Batch Execution with Dependencies

```
function executeBatch(actions: Action[], deps: DependencyGraph): ActionResult[]
  results = {}
  ready = actions.filter(a => deps.predecessors(a).isEmpty())
  
  while ready.length > 0:
    // Execute all ready actions in parallel
    batchResults = parallel(ready.map(a => execute(a)))
    results.merge(batchResults)
    
    // Find newly ready actions
    completed = batchResults.filter(r => r.status == 'success').map(r => r.action)
    ready = findNewlyReady(deps, completed, results)
  
  return results
```

## Integration Points

| Component | Integration | Purpose |
|-----------|------------|---------|
| Phase 53.1 ToolRegistry | Input | Tool schemas and invocation metadata |
| Phase 53.2 PlanningEngine | Input | Planned actions to execute |
| Phase 53.4 ReflectionModule | Output | Execution traces for analysis |
| Phase 53.5 Orchestrator | Parent | Agent loop coordination |

## Performance Targets

| Metric | Target |
|--------|--------|
| Single action execution overhead | <50ms |
| Concurrent invocations | up to 10 parallel |
| Tracing overhead | <5% of execution time |
| Retry latency (3 retries) | <30s total |
| Output parsing | <200ms per result |

## References

- Significant Gravitas, "AutoGPT: An Autonomous GPT-4 Experiment" (2023)
- Schick et al., "Toolformer: Language Models Can Teach Themselves to Use Tools" (2023)
- Qin et al., "ToolLLM: Facilitating LLMs to Master 16000+ Real-world APIs" (2023)
- Shen et al., "HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in HuggingFace" (2023)

## Links

- **Issue**: [#1020](https://github.com/web3guru888/asi-build/issues/1020)
- **Discussion (Planning)**: [#1017](https://github.com/web3guru888/asi-build/discussions/1017)
- **Show & Tell**: [#1027](https://github.com/web3guru888/asi-build/discussions/1027)
- **Q&A**: [#1028](https://github.com/web3guru888/asi-build/discussions/1028)
