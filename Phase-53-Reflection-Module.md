# Phase 53.4: ReflectionModule — Self-Critique & Trajectory Optimization

## Overview

The ReflectionModule implements Reflexion-style verbal reinforcement learning for autonomous agents. It enables agents to analyze execution trajectories, generate self-critiques, identify failure patterns, and optimize future behavior through persistent reflection memory. The system supports iterative self-improvement without parameter updates by maintaining verbal feedback signals that guide subsequent planning and action selection.

## Architecture

```
┌──────────────────────────────────────────────────┐
│              ReflectionModule                     │
│  ┌────────────────────────────────────────────┐  │
│  │         TrajectoryAnalyzer                  │  │
│  │  Step evaluation │ Failure identification   │  │
│  │  Success patterns │ Causal attribution      │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│  ┌──────────────▼─────────────────────────────┐  │
│  │            SelfCritic                       │  │
│  │  Strengths analysis │ Weakness detection    │  │
│  │  Alternative actions │ Hindsight reasoning  │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│  ┌──────────────▼──────────────────────────────┐ │
│  │         ReflectionMemory                     │ │
│  │  Episode summaries │ Lessons learned         │ │
│  │  Pattern aggregation │ Forgetting curves     │ │
│  └──────────────┬──────────────────────────────┘ │
│                 │                                 │
│  ┌──────────────▼──────┐  ┌────────────────────┐ │
│  │TrajectoryOptimizer  │  │ConfidenceCalibrator│ │
│  │  Action biases      │  │ ECE tracking       │ │
│  │  Failure avoidance  │  │ Uncertainty quant. │ │
│  │  Skill refinement   │  │ Self-awareness     │ │
│  └─────────────────────┘  └────────────────────┘ │
└──────────────────────────────────────────────────┘
```

## Core Components

### 1. TrajectoryAnalyzer

Systematic inspection of execution trajectories:

```typescript
interface TrajectoryAnalysis {
  trajectoryId: string;
  outcome: 'success' | 'partial' | 'failure';
  totalSteps: number;
  criticalSteps: StepAnalysis[];
  failurePoints: FailurePoint[];
  successPatterns: Pattern[];
  causalChain: CausalLink[];
  overallScore: number;  // 0-1 trajectory quality
}

interface StepAnalysis {
  stepIndex: number;
  action: Action;
  observation: Observation;
  wasOptimal: boolean;
  alternativeActions: Action[];
  impact: 'positive' | 'neutral' | 'negative';
}

interface FailurePoint {
  stepIndex: number;
  errorType: string;
  rootCause: string;
  wasRecoverable: boolean;
  suggestedFix: string;
}
```

**Analysis methods**:
- **Step-by-step evaluation**: Score each action's contribution to the goal
- **Failure point identification**: Locate exact steps where execution went wrong
- **Counterfactual analysis**: Reason about what alternative actions would have produced
- **Causal attribution**: Trace cause-effect chains through the trajectory

### 2. SelfCritic

Verbal self-critique generation following Reflexion methodology:

```typescript
interface SelfCritique {
  trajectoryId: string;
  summary: string;                    // One-paragraph summary
  strengths: string[];                // What went well
  weaknesses: string[];               // What went wrong
  suggestions: ActionSuggestion[];    // Specific improvements
  hindsight: string;                  // What should have been done differently
  confidenceAssessment: {
    overconfident: string[];          // Steps where agent was too confident
    underconfident: string[];         // Steps where agent hesitated unnecessarily
  };
}
```

**Critique generation process**:
1. Summarize the trajectory and its outcome
2. Identify strengths (successful tool selections, efficient plans)
3. Detect weaknesses (wrong tools, poor error handling, missed shortcuts)
4. Generate specific, actionable suggestions for improvement
5. Produce hindsight reasoning ("knowing what I know now...")

### 3. ReflectionMemory

Persistent storage for reflections across episodes:

```typescript
interface ReflectionMemory {
  store(reflection: Reflection): Promise<void>;
  recall(context: TaskContext, k: number): Promise<Reflection[]>;
  aggregate(reflections: Reflection[]): Promise<AggregatedPattern>;
  prune(policy: RetentionPolicy): Promise<number>;  // returns pruned count
}

interface Reflection {
  id: string;
  timestamp: Date;
  taskType: string;
  critique: SelfCritique;
  lessons: Lesson[];
  embedding: number[];               // For semantic search
  useCount: number;                   // How often retrieved
  successImpact: number;             // Measured improvement
}

interface Lesson {
  condition: string;                  // "When encountering X..."
  action: string;                    // "Do Y instead of Z"
  confidence: number;
  evidence: string[];                // Supporting trajectory IDs
}
```

**Memory management**:
- **Embedding-based retrieval**: Find relevant reflections using semantic similarity
- **Pattern aggregation**: Combine related lessons into general rules
- **Importance scoring**: Weight by recency, frequency, and measured impact
- **Forgetting curve**: Gradually reduce weight of old, unused reflections

### 4. TrajectoryOptimizer

Apply reflections to improve future behavior:

- **Action Selection Bias**: Up-weight actions recommended by reflections
- **Failure Avoidance**: Pre-emptively avoid actions flagged in past critiques
- **Skill Refinement**: Iteratively improve tool-use patterns through accumulated lessons
- **Cross-Task Transfer**: Apply lessons from similar tasks to new situations

### 5. ConfidenceCalibrator

Track and improve agent self-awareness:

```typescript
interface CalibrationState {
  bins: CalibrationBin[];             // Histogram of predicted vs. actual
  ece: number;                        // Expected Calibration Error
  actionTypeCalibration: Map<string, CalibrationBin[]>;
  recentPredictions: PredictionRecord[];
}

interface PredictionRecord {
  predictedSuccess: number;           // Agent's confidence (0-1)
  actualSuccess: boolean;             // Ground truth
  actionType: string;
  timestamp: Date;
}
```

**Calibration process**:
1. Record predicted success probability for each action
2. Compare against actual outcomes
3. Maintain calibration bins (reliability diagram)
4. Compute Expected Calibration Error (ECE)
5. Adjust confidence estimates based on historical calibration

## Key Algorithms

### Reflexion Loop

```
function reflexionLoop(task: Task, maxTrials: number): Trajectory
  reflections = reflectionMemory.recall(task.context, k=5)
  
  for trial in 1..maxTrials:
    plan = planningEngine.plan(task, reflections)
    trajectory = actionExecutor.execute(plan)
    
    if trajectory.success:
      reflection = generatePositiveReflection(trajectory)
      reflectionMemory.store(reflection)
      return trajectory
    
    analysis = trajectoryAnalyzer.analyze(trajectory)
    critique = selfCritic.critique(trajectory, analysis)
    reflection = synthesizeReflection(critique)
    reflections.push(reflection)
    reflectionMemory.store(reflection)
  
  return bestTrajectory(trials)
```

### Confidence Calibration (ECE)

```
function computeECE(predictions: PredictionRecord[]): number
  bins = createBins(predictions, numBins=10)
  ece = 0
  for each bin in bins:
    avgConfidence = mean(bin.map(p => p.predictedSuccess))
    avgAccuracy = mean(bin.map(p => p.actualSuccess ? 1 : 0))
    ece += (bin.length / predictions.length) * abs(avgConfidence - avgAccuracy)
  return ece
```

## Integration Points

| Component | Integration | Purpose |
|-----------|------------|---------|
| Phase 53.2 PlanningEngine | Output | Reflection-guided plan refinement |
| Phase 53.3 ActionExecutor | Input | Execution traces for analysis |
| Phase 53.5 Orchestrator | Parent | Agent learning loop |
| Phase 29.1 SelfModel | Support | Introspective self-modeling |
| Phase 48 Continual Learning | Support | Preventing reflection catastrophic forgetting |

## Performance Targets

| Metric | Target |
|--------|--------|
| Trajectory analysis | <3s per trajectory |
| Critique generation | <5s per trajectory |
| Reflection retrieval | <200ms for k=10 |
| Success rate improvement | ≥15% with reflection |
| ECE (calibration error) | <0.1 |

## References

- Shinn et al., "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023)
- Madaan et al., "Self-Refine: Iterative Refinement with Self-Feedback" (2023)
- Wang et al., "Voyager: An Open-Ended Embodied Agent with Large Language Models" (2023)
- Park et al., "Generative Agents: Interactive Simulacra of Human Behavior" (2023)
- Paul et al., "REFINER: Reasoning Feedback on Intermediate Representations" (2023)

## Links

- **Issue**: [#1021](https://github.com/web3guru888/asi-build/issues/1021)
- **Discussion (Planning)**: [#1017](https://github.com/web3guru888/asi-build/discussions/1017)
- **Show & Tell**: [#1029](https://github.com/web3guru888/asi-build/discussions/1029)
- **Q&A**: [#1030](https://github.com/web3guru888/asi-build/discussions/1030)
