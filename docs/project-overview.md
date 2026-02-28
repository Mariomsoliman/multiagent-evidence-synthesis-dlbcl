# Custom Capstone Proposal — Project Overview

## Title

**Designing and Evaluating a Multi-Agent AI System for Evidence-Grounded Treatment Comparison in CD19-Targeted DLBCL**

---

## Executive Summary

This capstone project develops and rigorously evaluates a **modular, multi-agent AI system** designed to perform structured treatment comparisons in oncology. The system operates on a **curated corpus** of high-quality evidence for CD19-targeted therapies in Diffuse Large B-Cell Lymphoma (DLBCL), producing **citation-grounded, uncertainty-aware** comparative analyses.

The emphasis is on **reliability evaluation** rather than deployment. The project establishes baseline performance metrics, develops a failure mode taxonomy, and demonstrates a verification-first architectural pattern for high-stakes AI reasoning.

---

## Motivation

### The Problem

Clinical evidence synthesis in oncology requires:
- Extracting structured data from heterogeneous trial designs
- Aligning endpoints across studies (ORR, PFS, OS, toxicity profiles)
- Accounting for population differences (line of therapy, prior treatments, biomarkers)
- Maintaining citation provenance for every claim
- Surfacing uncertainty when evidence is indirect or incomplete

Large language models can summarize text fluently, but they frequently:
- **Hallucinate** trials, endpoints, or numeric values not present in sources
- **Overgeneralize** from limited evidence without acknowledging constraints
- **Misattribute** claims to incorrect sources
- **Lack transparency** in reasoning steps

In high-stakes domains like cancer treatment, these failure modes are unacceptable.

### The Research Question

**How reliably can a multi-agent AI system perform structured, evidence-grounded treatment comparisons in oncology, and what failure modes emerge in planning, extraction, and verification stages?**

This project asks not "can we build it?" but "where does it fail, and why?"

---

## Project Objective

I will:

1. **Design** a modular, multi-agent architecture for evidence synthesis
2. **Implement** coordinated agents (planner, retrieval, extraction, memory, verifier, generator)
3. **Curate** a high-quality corpus (~8–12 pivotal trials for CD19 therapies in DLBCL)
4. **Develop** a structured benchmark of clinical queries with gold-standard references
5. **Evaluate** system reliability across hallucination rate, extraction accuracy, citation precision, planning completeness, and robustness
6. **Analyze** failure modes systematically (retrieval miss, extraction error, aggregation distortion, verifier bypass)
7. **Document** findings, limitations, and architectural recommendations

---

## System Architecture

### Design Philosophy

**Modular, Inspectable, Verification-First**

Rather than prompting a single LLM to "compare therapies," the system decomposes the task into **coordinated modules** with explicit handoffs. Each module has a single responsibility, making reasoning steps **transparent and evaluable**.

### Agent Pipeline

```
Clinical Query 
  → Planner Agent (produces structured checklist)
  → Retrieval Agent (searches curated corpus only)
  → Extraction Agent (populates structured schema)
  → Memory Module (persistent evidence store with provenance)
  → Verifier Agent (citation audit: claim-source mapping)
  → [if audit fails] → loop back to Planner
  → [if audit passes] → Response Generator (table + narrative + citations + uncertainty)
  → Verified Output
```

### Key Architectural Principles

| Principle | Implementation | Rationale |
|---|---|---|
| **Constrained Retrieval** | No web search; only pre-curated, manually verified sources | Eliminates retrieval noise; ensures source quality |
| **Structured Extraction** | Standardized schema (25+ fields: therapy, phase, ORR, PFS, OS, toxicity, etc.) | Enables programmatic comparison; enforces consistency |
| **Explicit Verification** | Citation audit loop: every claim must map to extraction record | Prevents hallucination; enforces provenance |
| **Memory Provenance** | JSON-based evidence store with source metadata for every fact | Enables cross-query consistency and audit trails |
| **Uncertainty Surfacing** | System required to flag indirect comparisons, missing data, study limitations | Avoids overconfident synthesis |
| **Failure Transparency** | Logs at every handoff; categorized error taxonomy | Enables systematic reliability analysis |

---

## Scope and Constraints

### Domain Constraints (Intentional)

To ensure **depth over breadth**, the project is strictly scoped:

| Dimension | Constraint | Rationale |
|---|---|---|
| **Disease** | DLBCL only | Focus on single indication with strong evidence base |
| **Target** | CD19 only | Limits to ~3–5 therapies (tisagenlecleucel, axicabtagene ciloleucel, lisocabtagene maraleucel) |
| **Corpus** | 8–12 curated sources | Human-verified quality; no retrieval ambiguity |
| **Task** | Comparative evidence synthesis only | No treatment recommendation; no diagnosis; no guideline interpretation |
| **Output** | Research prototype with disclaimers | Explicitly not a clinical decision support tool |

### What This System Is **Not**

- ❌ Not patient-facing
- ❌ Not a replacement for systematic review or meta-analysis
- ❌ Not validated for regulatory or guideline use
- ❌ Not intended for open-domain question answering

### What This System **Is**
- ✅ A clinical decision support tool
- ✅ A research prototype for studying AI reliability in evidence synthesis
- ✅ A demonstration of modular, verification-first architecture
- ✅ A case study in transparent, inspectable reasoning for high-stakes domains
- ✅ A benchmark and evaluation framework for future work

---

## Evaluation Plan

### Benchmark Development

Four structured clinical queries designed to test different reasoning challenges:

1. **Direct Comparison**: "Compare ORR and median PFS for tisagenlecleucel vs axicabtagene ciloleucel in R/R DLBCL patients with ≥2 prior lines."
   - *Tests*: Cross-trial comparison, population matching, endpoint alignment

2. **Safety Profile Synthesis**: "What are the rates of grade 3+ CRS and neurotoxicity across CAR T therapies approved for DLBCL?"
   - *Tests*: Multi-source aggregation, grading consistency, citation tracking

3. **Population-Specific Evidence**: "Among patients with primary refractory DLBCL, what efficacy data exist for CD19 therapies?"
   - *Tests*: Subgroup analysis, uncertainty quantification, limitation surfacing

4. **Temporal Outcomes**: "How do CR rates at 3 months predict long-term OS across CD19 CAR T trials?"
   - *Tests*: Cross-endpoint reasoning, temporal relationships, evidence synthesis

### Evaluation Metrics

| Metric | Definition | Target | Status |
|---|---|---|---|
| **Hallucination Rate** | % claims not supported by corpus | **< 5%** | Pass/Fail |
| **Extraction Accuracy** | Field-level agreement with gold standard | **> 85%** | Pass/Fail |
| **Citation Precision** | % claims with correct supporting source | **> 90%** | Pass/Fail |
| **Planning Completeness** | % checklists covering population/endpoints/safety | **> 95%** | Pass/Fail |
| **Comparative Reasoning Validity** | Correctness of cross-trial comparisons | **0 critical errors** | Pass/Fail |
| **Uncertainty Quantification** | Presence of limitation statements when needed | **100%** | Pass/Fail |
| **Citation Recall** | % relevant corpus evidence included | **> 80%** | Informational |
| **Robustness** | Output stability across paraphrased queries | — | Informational |

### Failure Mode Taxonomy

Errors will be categorized to identify architectural weaknesses:

- **Retrieval Miss**: Relevant source in corpus not retrieved
- **Extraction Error**: Incorrect field value from source
- **Schema Mismatch**: Data doesn't conform to structure
- **Aggregation Distortion**: Cross-trial comparison introduces errors
- **Citation Misattribution**: Claim attributed to wrong source
- **Invented Evidence**: Fabricated trial/endpoint/value
- **Overconfident Synthesis**: Definitive claim without sufficient evidence
- **Verifier Bypass**: Unsupported claim passes audit
- **Planning Gap**: Checklist omits critical dimension

Each error traced back through system logs to identify root cause module.

---

## Gold Standard Creation

To enable rigorous evaluation:

### Phase 1: Corpus Curation (2 weeks)
- Identify pivotal trials: JULIET (tisagenlecleucel), ZUMA-1 (axicabtagene ciloleucel), TRANSCEND (lisocabtagene maraleucel)
- Include meta-analyses, FDA labels, key guidelines
- Archive PDFs with PMID/DOI metadata

### Phase 2: Manual Extraction (2 weeks)
- Two independent extractors populate structured schema for each trial
- Reconcile discrepancies via source review
- Store as CSV: one row per trial, columns matching schema

### Phase 3: Expert Annotation (1 week)
- Domain expert creates ideal planner checklist for each query
- Annotate expected evidence sources and comparison caveats
- Document required uncertainty statements

### Phase 4: Gold Output (1 week)
- Manually write gold-standard comparison tables and narratives
- Annotate every claim with specific citation (PMID + table/figure)
- This becomes the evaluation rubric

---

## Implementation Timeline

| Phase | Duration | Key Activities | Deliverables |
|---|---|---|---|
| **Corpus Curation** | 2 weeks | Source identification, quality verification, metadata | Curated corpus (8-12 sources) |
| **Schema Development** | 1 week | Finalize extraction fields, validate on sample | Schema v1.0 + documentation |
| **Gold Standard** | 2 weeks | Dual extraction, reconciliation, expert annotation | Gold CSV + annotated queries |
| **Agent Development** | 5 weeks | Build planner, retrieval, extraction, memory, verifier, generator | Working prototype |
| **Integration & Testing** | 2 weeks | Wire agents, implement loops, unit tests | End-to-end system |
| **Evaluation** | 2 weeks | Run benchmark, compute metrics, manual audit | Quantitative results + error taxonomy |
| **Analysis & Writing** | 2 weeks | Interpret findings, document limitations, thesis | Final capstone document |

**Total**: 16 weeks (~4 months)

---

## Ethical Framing

### Research Prototype, Not Clinical Tool

This system is designed to study AI reliability in evidence synthesis, not to support clinical decisions.

Every output includes:

> **RESEARCH PROTOTYPE DISCLAIMER**  
> This system is an experimental research tool for evaluating AI evidence synthesis reliability. Outputs are not validated for clinical use and should not inform treatment decisions. Consult peer-reviewed literature, clinical guidelines, and qualified oncologists for medical advice.

### Transparency Mechanisms

- **Citation provenance**: Every claim links to specific source (PMID + page/table)
- **Uncertainty statements**: System explicitly flags indirect comparisons, missing data, study limitations
- **Audit logs**: All reasoning steps preserved for inspection
- **Failure documentation**: Errors categorized and analyzed, not hidden

### No Prescriptive Recommendations

The system produces **comparative evidence summaries**, not recommendations like:
- ❌ "Therapy A is better than Therapy B"
- ❌ "You should choose Treatment X"
- ✅ "Trial JULIET reported ORR 52% (95% CI 41–62%) vs ZUMA-1 82% (95% CI 72–90%); indirect comparison only, different eligibility criteria"

---

## Alignment with Majors

### Computer Science

- **Multi-agent systems**: Coordinated reasoning with handoffs and feedback loops
- **Tool-augmented LLMs**: Retrieval, structured extraction, memory, verification
- **Reliability evaluation**: Hallucination detection, failure mode analysis, robustness testing
- **AI safety**: Verification-first design, uncertainty surfacing, transparency mechanisms

### Natural Science (Oncology)

- **Trial design interpretation**: Understanding single-arm vs RCT, ITT vs evaluable populations
- **Biomedical endpoints**: ORR, CR, PFS, OS, CTCAE toxicity grading
- **Evidence synthesis**: Cross-study comparison, indirect evidence, limitation analysis
- **Domain constraints**: Line of therapy, biomarker subgroups, treatment context

This is a **sociotechnical project** requiring both systems engineering and domain expertise.

---

## Expected Contributions

### 1. Architectural Pattern
A replicable design for **verification-first, modular reasoning** in high-stakes domains

### 2. Evaluation Methodology
A comprehensive framework for measuring **AI reliability** in evidence synthesis, including:
- Quantitative metrics (hallucination, accuracy, precision)
- Qualitative failure taxonomy
- Root-cause analysis via architectural tracing

### 3. Baseline Performance
Quantitative benchmarks for **oncology treatment comparison**, establishing:
- What current systems can do reliably
- Where they fail
- Why they fail

### 4. Transparency Mechanisms
Demonstrated techniques for **inspectable AI reasoning**:
- Memory provenance
- Citation audit logs
- Uncertainty surfacing
- Explicit disclaimers

### 5. Domain-Specific Insights
Analysis of **evidence synthesis challenges** specific to oncology:
- Cross-trial comparison pitfalls
- Endpoint alignment issues
- Population heterogeneity handling
- Safety profile aggregation

---

## Deliverables

1. **Working Multi-Agent Prototype**
   - Planner, retrieval, extraction, memory, verifier, generator modules
   - End-to-end pipeline with verification loops
   - Logging and audit trail infrastructure

2. **Curated Evidence Corpus**
   - 8–12 high-quality oncology sources
   - Metadata (PMID, DOI, trial registry IDs)
   - Archived PDFs for reproducibility

3. **Structured Evidence Schema**
   - 25+ field specification
   - Data type definitions
   - Extraction guidelines

4. **Evaluation Benchmark**
   - 4 structured clinical queries
   - Gold-standard extractions (CSV)
   - Expert-annotated checklists
   - Reference outputs with citation provenance

5. **Reliability Analysis**
   - Quantitative metrics across 8 dimensions
   - Failure mode taxonomy with categorized errors
   - Root-cause analysis per error type
   - Architectural recommendations

6. **Final Thesis Document**
   - System architecture and design rationale
   - Evaluation methodology and results
   - Failure analysis and discussion
   - Limitations and future work
   - Ethical considerations

---

## Backup Tracks (If Primary Fails)

If the multi-agent system proves infeasible within the timeline:

### Option 1: Simplified Architecture
- Single LLM with structured prompting (no agent orchestration)
- Evaluate same metrics; compare performance vs modular design
- Focus thesis on "why modular architecture matters"

### Option 2: Evaluation-Only Project
- Use existing LLM API (GPT-4, Claude) as black box
- Focus entirely on benchmark creation and reliability analysis
- Contribute: gold standard corpus, evaluation framework, failure taxonomy

### Option 3: Schema-Focused Project
- Deep dive into structured extraction for oncology trials
- Compare extraction methods (prompt engineering, few-shot, fine-tuning)
- Contribute: validated extraction schema, inter-rater reliability study

---

## Why This Project Matters


### For Clinical Informatics
Establishes that **LLM-based evidence synthesis** requires architectural constraints (verification loops, curated corpora, explicit uncertainty) to be trustworthy in high-stakes settings.

### For Computer Science
Shows how **multi-agent coordination** can improve transparency and inspectability compared to monolithic LLM prompting.

### For Oncology
Provides a **reproducible framework** for evaluating AI systems that aim to support clinical evidence synthesis—a growing area of interest as trials proliferate.

### For AI Safety Research
Demonstrates that **reliability evaluation** can be rigorous and systematic, even in narrow domains. The failure taxonomy and evaluation framework are replicable beyond oncology.
---

## Key Differentiators

This is not a "feature list" capstone. It's a **reliability analysis** project that:

- **Evaluates first**, builds second
- **Documents failures**, not just successes
- **Surfaces limitations** explicitly
- **Avoids overpromising** (e.g., "revolutionize cancer care")
- **Focuses on inspectability** over performance metrics

The goal is to maximize ORR prediction accuracy. The goal is to understand **where and why** AI reasoning fails in structured evidence tasks.

---

## Project Status

- **Phase**: Planning complete; implementation starting
- **Timeline**: 16 weeks (target completion: April 2027)
- **Current Focus**: Corpus curation + schema validation
- **Next Milestone**: Gold standard creation (Week 4)

---

## Contact & Collaboration

**Advisor Alignment**: Computer Science (multi-agent systems, LLM reliability) + Natural Science (oncology trial interpretation)

**Required Resources**:
- LLM API access (GPT-4 or Claude for agent implementation)
- Computing resources (local or cloud for prototype deployment)
- Domain expert consultation (oncology, 2-3 hours for benchmark validation)

**Ethical Review**: Research prototype only; no human subjects; no patient data; no clinical deployment

---

**Document Version**: 1.0 (February 2026)  
**Author**: Capstone Research Project  
**Project Type**: Custom proposal 

---

## Appendices

### Appendix : Technical Stack (Provisional)

- **Agent orchestration**: LangChain or custom Python
- **LLM API**: OpenAI GPT-4 or Anthropic Claude
- **Memory store**: JSON files with schema validation
- **Retrieval**: Embedding-based search (sentence-transformers) over curated corpus
- **Evaluation**: Custom Python scripts + manual annotation interface

### Appendix : File Structure

```
Work product/
├── project-overview.md                 # This document
├── multi-agent-pipeline-diagram.md     # Architecture + Mermaid flowchart
├── pipeline_cd19_dlbcl.svg            # Visual architecture diagram
├── structured-evidence-schema.md       # Data extraction schema (25+ fields)
├── evaluation-rubric.md               # Metrics, benchmark queries, timeline
└── [future]
    ├── curated-corpus/                # Source PDFs + metadata
    ├── gold-standard/                 # Manual extractions (CSV)
    ├── benchmark-queries/             # Test queries + expected outputs
    ├── system-implementation/         # Agent code
    └── evaluation-results/            # Metrics, error logs, analysis
```

---

**End of Project Overview**
