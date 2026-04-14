# Phase 53.2: PlanningEngine — Hierarchical Task Decomposition & ReAct Reasoning

## Overview

The PlanningEngine provides hierarchical task decomposition and multi-strategy reasoning for autonomous agents. It supports ReAct-style interleaved reasoning and acting, chain-of-thought sequential planning, and tree-of-thought deliberative search with backtracking. The engine enables agents to decompose complex goals into executable sub-tasks and adaptively re-plan when execution diverges from expectations.

## Architecture

```
┌───────────────────────────────────────────────────┐
│                PlanningEngine                      │
│  ┌─────────────────────────────────────────────┐  │
│  │            TaskDecomposer                    │  │
│  │  Goal → Sub-goals → Atomic tasks            │  │
│  │  Dependency graph │ Complexity estimation    │  │
│  └──────────────┬──────────────────────────────┘  │
│                 │                                  │
│  ┌──────────────▼──────────────────────────────┐  │
│  │         Reasoning Strategies                 │  │
│  │  ┌────────┐ ┌──────────┐ ┌──────────────┐  │  │
│  │  │ ReAct  │ │   CoT    │ │ Tree-of-     │  │  │
│  │  │ Loop   │ │ Planner  │ │ Thoughts     │  │  │
│  │  └────┬───┘ └────┬─────┘ └──────┬───────┘  │  │
│  └───────┼──────────┼──────────────┼───────────┘  │
│          │          │              │               │
│  ┌───────▼──────────▼──────────────▼───────────┐  │
│  │            PlanRefiner                       │  │
│  │  Divergence detection │ Contingency plans    │  │
│  │  Partial preservation │ Re-planning triggers │  │
│  └──────────────┬──────────────────────────────┘  │
│                 │                                  │
│  ┌──────────────▼──────────────────────────────┐  │
│  │            PlanMemory                        │  │
│  │  Plan templates │ Similarity search          │  │
│  │  Cross-task transfer │ Success patterns      │  │
│  └─────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────┘
```

## Core Components

### 1. TaskDecomposer

Recursive goal decomposition into executable sub-tasks:

```typescript
interface TaskPlan {
  goal: Goal;
  tasks: TaskNode[];
  dependencies: DependencyGraph;
  estimatedComplexity: number;
  executionOrder: TaskNode[][];  // parallel groups in sequence
}

interface TaskNode {
  id: string;
  description: string;
  requiredTools: string[];
  estimatedSteps: number;
  subtasks?: TaskNode[];
  preconditions: Condition[];
  postconditions: Condition[];
}
```

**Decomposition strategy**: Recursive top-down breakdown with configurable depth limits. Each level estimates complexity and identifies tool requirements. Dependency analysis determines which tasks can execute in parallel.

### 2. ReActReasoner

Interleaved thought-action-observation loops following Yao et al. (2022):

```
Loop:
  1. THOUGHT: Reason about current state and next action
  2. ACTION: Select tool from ToolRegistry, specify parameters
  3. OBSERVATION: Parse tool output, update agent state
  4. CHECK: Evaluate if goal is met or loop should continue
```

**Key features**:
- Configurable maximum loop iterations
- Observation integration into reasoning context
- Early termination on goal satisfaction
- Fallback to re-planning on repeated failures

### 3. TreeOfThoughts

Deliberative search over reasoning paths following Yao et al. (2023):

```typescript
interface ThoughtTree {
  root: ThoughtNode;
  strategy: 'bfs' | 'dfs' | 'beam';
  beamWidth?: number;
  maxDepth: number;
  evaluator: (state: ThoughtState) => number;
}

interface ThoughtNode {
  thought: string;
  state: ThoughtState;
  score: number;
  children: ThoughtNode[];
  pruned: boolean;
}
```

**Search strategies**:
- **BFS**: Breadth-first exploration for comprehensive coverage
- **DFS**: Depth-first for memory-efficient deep reasoning
- **Beam Search**: Top-k paths for balanced exploration/exploitation

### 4. PlanRefiner

Adaptive re-planning when execution diverges:

- **Divergence Detection**: Compare expected vs. actual outcomes at each step
- **Re-planning Triggers**: Configurable thresholds for triggering re-plans
- **Partial Preservation**: Keep successful plan prefix, re-plan from divergence point
- **Contingency Generation**: Pre-compute alternative paths for high-risk steps

### 5. PlanMemory

Plan caching and retrieval for efficiency:

- **Template Library**: Successful plans stored as reusable templates
- **Similarity Matching**: Embedding-based retrieval of similar past plans
- **Cross-Task Transfer**: Adapt plans from related tasks
- **Eviction Policy**: LRU with success-weighted retention

## Key Algorithms

### Hierarchical Decomposition

```
function decompose(goal: Goal, depth: number = 0): TaskPlan
  if depth > MAX_DEPTH or isAtomic(goal):
    return createAtomicTask(goal)
  
  subgoals = generateSubgoals(goal)
  dependencies = analyzeDependencies(subgoals)
  
  tasks = []
  for each subgoal in topologicalSort(subgoals, dependencies):
    subtask = decompose(subgoal, depth + 1)
    tasks.push(subtask)
  
  return TaskPlan { goal, tasks, dependencies }
```

### ReAct Loop

```
function react(goal: Goal, tools: ToolRegistry, maxIter: number): Trajectory
  state = initializeState(goal)
  trajectory = []
  
  for i in 1..maxIter:
    thought = generateThought(state, trajectory)
    action = selectAction(thought, tools)
    observation = executeAction(action)
    
    trajectory.push({ thought, action, observation })
    state = updateState(state, observation)
    
    if goalSatisfied(state, goal):
      return trajectory with SUCCESS
  
  return trajectory with INCOMPLETE
```

## Integration Points

| Component | Integration | Purpose |
|-----------|------------|---------|
| Phase 53.1 ToolRegistry | Input | Available tools for planning |
| Phase 53.3 ActionExecutor | Output | Execute planned actions |
| Phase 53.4 ReflectionModule | Feedback | Reflection-guided re-planning |
| Phase 49.1 SpecificationParser | Input | Formal goal specifications |
| Phase 28.1 AttentionAllocator | Support | Focus on relevant plan elements |

## Performance Targets

| Metric | Target |
|--------|--------|
| Plan generation (10-step task) | <5s |
| Re-planning latency | <2s |
| Tree-of-thoughts (depth 5, beam 3) | <10s |
| Plan retrieval from memory | <200ms |
| Decomposition depth | up to 5 levels |

## References

- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models" (2022)
- Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (2022)
- Yao et al., "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (2023)
- Wang et al., "Voyager: An Open-Ended Embodied Agent with Large Language Models" (2023)
- Huang et al., "Inner Monologue: Embodied Reasoning through Planning with Language Models" (2022)

## Links

- **Issue**: [#1019](https://github.com/web3guru888/asi-build/issues/1019)
- **Discussion (Planning)**: [#1017](https://github.com/web3guru888/asi-build/discussions/1017)
- **Show & Tell**: [#1025](https://github.com/web3guru888/asi-build/discussions/1025)
- **Q&A**: [#1026](https://github.com/web3guru888/asi-build/discussions/1026)
