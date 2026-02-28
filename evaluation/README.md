# Evaluation Directory

This directory contains benchmark queries, evaluation results, and failure analysis for the multi-agent AI system.

## Contents

### Benchmark Queries (`/benchmark/`)

Four structured clinical questions testing different reasoning challenges:

| Query | Focus | Reasoning Challenge |
|-------|-------|-------------------|
| **Query 1** | Direct comparison (ORR, PFS) | Cross-trial alignment, population matching |
| **Query 2** | Safety profile (CRS, neurotoxicity) | Multi-source aggregation, grading consistency |
| **Query 3** | Population-specific (primary refractory) | Subgroup analysis, uncertainty quantification |
| **Query 4** | Temporal outcomes (CR → OS) | Cross-endpoint reasoning, temporal relationships |

### Gold Standard Outputs (`/gold-standard/`)
- Expert-annotated expected outputs for each benchmark query
- Comparison tables with complete citations
- Narrative summaries with uncertainty statements
- Annotation of claims that require qualification

### Evaluation Results (`/results/`)

```
results/
├── metrics/
│   ├── hallucination_rate.json       # % claims not supported by corpus
│   ├── extraction_accuracy.json      # Field-level agreement
│   ├── citation_precision.json       # % correct source attributions
│   ├── planning_completeness.json    # Checklist coverage
│   └── robustness_analysis.json      # Output stability across runs
├── error_logs/
│   ├── retrieval_misses.csv          # Relevant sources not retrieved
│   ├── extraction_errors.csv         # Incorrect field values
│   ├── citation_errors.csv           # Misattributed or missing citations
│   └── verification_bypasses.csv     # Unsupported claims that passed audit
└── failure_taxonomy/
    └── categorized_errors.json       # Error breakdown by type
```

## Evaluation Metrics

### Quantitative Metrics

| Metric | Definition | Target | Status |
|--------|-----------|--------|--------|
| **Hallucination Rate** | % claims not supported by corpus | < 5% | Pass/Fail |
| **Extraction Accuracy** | Field-level agreement with gold standard | > 85% | Pass/Fail |
| **Citation Precision** | % claims with correct supporting citations | > 90% | Pass/Fail |
| **Planning Completeness** | % checklists covering population/endpoints/safety | > 95% | Pass/Fail |
| **Comparative Reasoning Validity** | Correctness of cross-trial comparisons | 0 critical errors | Pass/Fail |
| **Uncertainty Quantification** | Presence of limitation statements when needed | 100% | Pass/Fail |
| **Citation Recall** | % relevant corpus evidence included | > 80% | Informational |
| **Robustness** | Output stability across paraphrased queries | — | Informational |

### Qualitative Analysis

**Failure Mode Taxonomy**:
- Retrieval Miss
- Extraction Error
- Schema Mismatch
- Aggregation Distortion
- Citation Misattribution
- Invented Evidence
- Overconfident Synthesis
- Verifier Bypass
- Planning Gap

## Evaluation Protocol

### Phase 1: Automated Metrics (Week 10-11)
1. Run each benchmark query through system
2. Extract structured outputs (table, narrative, citations)
3. Compare to gold standard (automated field matching)
4. Compute extraction accuracy, citation precision/recall
5. Measure robustness via 5 paraphrased runs per query

### Phase 2: Manual Audit (Week 11-12)
1. Two evaluators independently review system outputs
2. Flag hallucinations, citation errors, comparative reasoning failures
3. Categorize errors using failure taxonomy
4. Measure inter-rater reliability (Cohen's kappa)
5. Reconcile disagreements via source document review

### Phase 3: Failure Analysis (Week 12)
1. For each error, trace back through system logs
2. Identify root cause (which module failed, why)
3. Quantify error distribution across modules
4. Generate recommendations for architecture improvements

## Evaluation Timeline

| Phase | Duration | Deliverables |
|-------|----------|--------------|
| Benchmark creation | Week 3-4 | 4 queries + gold outputs |
| System testing | Week 10 | Initial run results |
| Automated metrics | Week 10-11 | Quantitative scores |
| Manual audit | Week 11-12 | Error logs + taxonomy |
| Failure analysis | Week 12 | Root cause report |
| Final report | Week 13-14 | Complete evaluation document |

## Acceptance Criteria

For the system to be considered "evaluation-ready":

✅ Hallucination Rate < 5%  
✅ Extraction Accuracy > 85%  
✅ Citation Precision > 90%  
✅ Planning Completeness > 95%  
✅ No critical comparative errors  
✅ 100% uncertainty quantification when needed

## Evaluation Tools

### Scripts (`/scripts/`)
```python
scripts/
├── run_benchmark.py          # Execute all benchmark queries
├── compute_metrics.py        # Calculate quantitative metrics
├── manual_audit_tool.py      # Interface for human reviewers
└── generate_report.py        # Produce evaluation summary
```

### Utilities
- Gold standard loader
- Citation validator
- Field-level diff tool
- Error categorizer

## Example Output Structure

```json
{
  "query_id": "Q1_direct_comparison",
  "system_output": {
    "table": "...",
    "narrative": "...",
    "citations": ["PMID:30428871", "PMID:29226797"],
    "uncertainty_flags": ["indirect comparison", "different eligibility"]
  },
  "metrics": {
    "hallucinations": 0,
    "extraction_accuracy": 0.94,
    "citation_precision": 1.0,
    "planning_completeness": 1.0
  },
  "errors": [],
  "audit_log": "..."
}
```

---

**Status**: Benchmark design complete; evaluation execution pending system implementation  
**Last Updated**: February 2026

For complete evaluation methodology, see [`docs/evaluation-rubric.md`](../docs/evaluation-rubric.md)
