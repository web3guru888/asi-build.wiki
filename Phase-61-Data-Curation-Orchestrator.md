# Phase 61.5 — DataCurationOrchestrator

## Overview

The DataCurationOrchestrator provides end-to-end data pipeline orchestration, coordinating quality assessment (61.1), active learning (61.2), augmentation (61.3), and version control (61.4) into a unified data-centric AI workflow. It implements automated data improvement pipelines that systematically enhance dataset quality.

**Issue**: [#1150](https://github.com/web3guru888/asi-build/issues/1150)  
**Discussions**: [S&T #1159](https://github.com/web3guru888/asi-build/discussions/1159) · [Q&A #1160](https://github.com/web3guru888/asi-build/discussions/1160)  
**Phase Planning**: [#1145](https://github.com/web3guru888/asi-build/discussions/1145)

## Architecture

```mermaid
graph TB
    DCO[DataCurationOrchestrator] --> PM[PipelineManager]
    DCO --> WF[WorkflowEngine]
    DCO --> MS[MetricsStore]
    DCO --> SC[SchedulerController]
    
    PM --> DQA[DataQualityAssessor<br/>Phase 61.1]
    PM --> AL[ActiveLearner<br/>Phase 61.2]
    PM --> AE[AugmentationEngine<br/>Phase 61.3]
    PM --> DVC[DataVersionController<br/>Phase 61.4]
    
    WF --> QAP[QualityAssessmentPipeline]
    WF --> ALP[ActiveLabelingPipeline]
    WF --> AUG[AugmentationPipeline]
    WF --> VER[VersioningPipeline]
    WF --> E2E[EndToEndPipeline]
    
    MS --> QM[QualityMetrics]
    MS --> LM[LearningCurves]
    MS --> DM[DriftMetrics]
```

## Key Components

### PipelineManager
- Pipeline definition, validation, and execution
- DAG-based dependency resolution
- Parallel and sequential step execution
- Error handling, recovery, and retry policies
- Pipeline versioning for reproducibility

### WorkflowEngine
- **QualityAssessmentPipeline**: Profile → Validate → Detect outliers → Report
- **ActiveLabelingPipeline**: Query → Annotate → Retrain → Evaluate → Repeat
- **AugmentationPipeline**: Analyze imbalance → Select strategy → Augment → Validate
- **VersioningPipeline**: Snapshot → Track lineage → Check drift → Contract validation
- **EndToEndPipeline**: Full data improvement cycle combining all sub-pipelines

### MetricsStore
- Quality score tracking over time
- Learning curve visualization data
- Drift metric time series
- Pipeline execution metrics (latency, throughput, error rates)

### SchedulerController
- Cron-based and event-triggered pipeline execution
- Retry policies with exponential backoff
- Dead letter queue for failed pipeline runs

## Interface Definitions

```typescript
interface CurationPipeline {
  id: string;
  name: string;
  steps: PipelineStep[];
  triggers: PipelineTrigger[];
  config: PipelineConfig;
  version: string;
}

interface PipelineRun {
  id: string;
  pipelineId: string;
  status: RunStatus;
  startTime: Date;
  endTime?: Date;
  steps: StepExecution[];
  metrics: PipelineMetrics;
  artifacts: Artifact[];
}

interface DataImprovementPlan {
  currentQualityScore: number;
  targetQualityScore: number;
  recommendations: Recommendation[];
  estimatedLabelingBudget: number;
  prioritizedActions: Action[];
}

interface CurationReport {
  datasetId: string;
  qualityBefore: DataQualityReport;
  qualityAfter: DataQualityReport;
  labelingRounds: number;
  samplesLabeled: number;
  samplesAugmented: number;
  versionsCreated: number;
  improvementMetrics: ImprovementMetrics;
}

class DataCurationOrchestrator {
  constructor(config: OrchestratorConfig);
  createPipeline(definition: CurationPipeline): Promise<string>;
  runPipeline(pipelineId: string, input: Dataset): Promise<PipelineRun>;
  getPipelineStatus(runId: string): Promise<PipelineRun>;
  cancelPipeline(runId: string): Promise<void>;
  runQualityAssessment(dataset: Dataset): Promise<DataQualityReport>;
  runActiveLabelingCycle(dataset: Dataset, budget: number): Promise<LabelingReport>;
  runAugmentationCycle(dataset: Dataset, targetSize: number): Promise<AugmentationReport>;
  runFullCuration(dataset: Dataset, plan: DataImprovementPlan): Promise<CurationReport>;
  generateImprovementPlan(dataset: Dataset): Promise<DataImprovementPlan>;
  estimateROI(plan: DataImprovementPlan): Promise<ROIEstimate>;
  monitorDataQuality(datasetId: string): AsyncGenerator<QualityAlert>;
  schedulePipeline(pipelineId: string, cron: string): Promise<void>;
  exportForTraining(dataset: Dataset, format: ExportFormat): Promise<TrainingDataset>;
  exportForRAG(dataset: Dataset): Promise<RAGDataset>;
  exportForFineTuning(dataset: Dataset): Promise<PEFTDataset>;
}

enum StepType {
  QUALITY_ASSESSMENT = 'quality_assessment',
  OUTLIER_REMOVAL = 'outlier_removal',
  LABEL_NOISE_CLEANING = 'label_noise_cleaning',
  ACTIVE_LABELING = 'active_labeling',
  AUGMENTATION = 'augmentation',
  CLASS_BALANCING = 'class_balancing',
  SCHEMA_VALIDATION = 'schema_validation',
  DRIFT_CHECK = 'drift_check',
  VERSION_COMMIT = 'version_commit',
  EXPORT = 'export'
}
```

## Configuration

```typescript
interface OrchestratorConfig {
  qualityAssessor: DataQualityConfig;
  activeLearner: ActiveLearnerConfig;
  augmentation: AugmentationConfig;
  versionControl: DataVersionConfig;
  pipeline: { maxConcurrentRuns: number; defaultTimeout: number; retryPolicy: RetryPolicy };
  scheduling: { enabled: boolean; timezone: string; maxScheduledPipelines: number };
  monitoring: { metricsRetention: number; alertChannels: string[]; dashboardRefreshInterval: number };
  integration: { ragPipelineEnabled: boolean; peftExportEnabled: boolean; inferenceBenchmarkEnabled: boolean };
}
```

## Cross-Phase Integration

| Phase | Integration |
|-------|-------------|
| Phase 52 (RAG) | Export curated documents for retrieval pipeline |
| Phase 55 (AI Safety) | Data auditing for alignment datasets |
| Phase 59 (PEFT) | Curated datasets for parameter-efficient fine-tuning |
| Phase 60 (Inference) | Validated benchmark datasets for serving evaluation |

## Testing Strategy

- Unit tests for pipeline step execution
- Integration tests for complete pipeline workflows
- End-to-end tests for full curation cycles
- Scheduling and trigger tests
- Failure recovery and retry tests
- Cross-phase integration tests
- Performance tests for large-scale datasets
- Concurrent pipeline execution tests

## References

- Ng, A. (2021). "MLOps: From Model-centric to Data-centric AI." DeepLearning.AI.
- Zha, D., et al. (2023). "Data-centric Artificial Intelligence: A Survey." arXiv:2303.10158.
- Polyzotis, N., et al. (2017). "Data Management Challenges in Production Machine Learning." SIGMOD.
- Amershi, S., et al. (2019). "Software Engineering for Machine Learning." ICSE-SEIP.
- Sambasivan, N., et al. (2021). "'Everyone wants to do the model work, not the data work': Data Cascades in High-Stakes AI." CHI.

---

| ← [Phase 61.4: DataVersionController](Phase-61-Data-Version-Controller) | [Home](Home) | Phase 62 → |
