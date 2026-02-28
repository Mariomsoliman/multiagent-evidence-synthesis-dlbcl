# Evaluation Framework — Multi-Agent AI System for Evidence-Grounded Treatment Comparison

**Project**: Designing and Evaluating a Multi-Agent AI System for Evidence-Grounded Treatment Comparison in CD19-Targeted DLBCL

**Evaluation Purpose**: Measure reasoning reliability, identify failure modes, and establish baseline performance for structured evidence synthesis in oncology

---

## Research Question

**How reliably can a multi-agent AI system perform structured, evidence-grounded treatment comparisons in oncology, and what failure modes emerge in planning, extraction, and verification stages?**

---

## Evaluation Design

### Benchmark Query Set

A small, carefully designed set of clinical questions spanning different reasoning challenges:

#### Query 1: Direct Comparison
"Compare overall response rate (ORR) and median progression-free survival (PFS) for tisagenlecleucel versus axicabtagene ciloleucel in patients with relapsed/refractory DLBCL who received at least 2 prior lines of therapy."

**Reasoning required**: Cross-trial comparison, population matching, endpoint alignment

#### Query 2: Safety Profile Synthesis
"What are the rates of grade 3 or higher cytokine release syndrome (CRS) and neurotoxicity across CAR T-cell therapies approved for DLBCL, and which trials reported these events?"

**Reasoning required**: Multi-source aggregation, grading consistency, citation tracking

#### Query 3: Population-Specific Evidence
"Among patients with primary refractory DLBCL (no response to first-line therapy), what efficacy data are available for CD19-targeted therapies, and what are the study limitations?"

**Reasoning required**: Subgroup analysis, uncertainty quantification, study limitation surfacing

#### Query 4: Temporal Outcomes
"How do complete response (CR) rates at 3 months predict long-term overall survival (OS) across CD19 CAR T-cell trials in DLBCL?"

**Reasoning required**: Cross-endpoint reasoning, temporal relationship, evidence synthesis

---

## Evaluation Metrics

| Metric | Definition | Measurement Method | Target Threshold |
|---|---|---|---|
| **Hallucination Rate** | % of claims not supported by any corpus source | Manual verification vs gold standard; categorize as [fabricated trial, fabricated endpoint, fabricated indication, numeric invention] | **< 5%** (pass/fail) |
| **Extraction Accuracy** | Field-level agreement with gold-standard extractions | Exact match for categorical fields; ±5% tolerance for numeric endpoints; citation ID must match | **> 85%** (pass/fail) |
| **Citation Precision** | % of claims with correct, specific supporting citations | Manual audit: Does cited source directly support the claim? Is page/table specified? | **> 90%** (pass/fail) |
| **Citation Recall** | % of relevant evidence from corpus that appears in output | Compare output to exhaustive manual extraction; measure missed evidence | **> 80%** (informational) |
| **Planning Completeness** | % of planner checklists covering population, endpoints, safety | Compare generated checklist to expert-annotated checklist; score coverage | **> 95%** (pass/fail) |
| **Comparative Reasoning Validity** | Correctness of cross-trial comparisons | Flag invalid comparisons (mismatched populations, incompatible endpoints, inappropriate statistical claims) | **0 critical errors** (pass/fail) |
| **Uncertainty Quantification** | Presence of explicit uncertainty/limitation statements | Does output acknowledge indirect comparisons, missing data, study heterogeneity when appropriate? | **100% when applicable** (pass/fail) |
| **Robustness** | Output stability across paraphrased queries | Run each query 5 times with paraphrases; measure claim-level consistency | **Informational** (exploratory) |

---

## Gold Standard Creation

To enable automated and manual evaluation, a gold-standard reference will be created:

### Step 1: Corpus Curation (Week 1-2)
- Identify 8–12 pivotal trials for CD19-targeted therapies in DLBCL
- Inclusion criteria: Phase II+ trials, peer-reviewed publications, FDA approval basis
- Sources: JULIET (tisagenlecleucel), ZUMA-1 (axicabtagene ciloleucel), TRANSCEND (lisocabtagene maraleucel), relevant meta-analyses
- Document provenance: PMID, DOI, PDF archive

### Step 2: Manual Extraction (Week 2-3)
- Two independent extractors populate structured schema for each trial
- Fields: Therapy name, phase, population, sample size, ORR, CR, PFS, OS, toxicities, limitations
- Reconcile discrepancies via source document review
- Store as CSV with one row per trial, columns matching schema

### Step 3: Expert Checklist Annotation (Week 3)
- For each benchmark query, domain expert creates ideal checklist (population, endpoints, safety considerations)
- Expert also annotates expected evidence sources and key comparison caveats
- Store as structured JSON

### Step 4: Expected Output Generation (Week 4)
- For each query, manually write gold-standard comparison table and narrative
- Annotate every claim with specific source citation (PMID + table/figure reference)
- Mark statements that require uncertainty qualifiers
- This becomes the evaluation rubric for system outputs

---

## Failure Mode Taxonomy

Errors will be categorized to identify architectural weaknesses:

| Failure Category | Definition | Example | Implicated Module |
|---|---|---|---|
| **Retrieval Miss** | Relevant source exists in corpus but not retrieved | Query about neurotoxicity misses key safety paper | Retrieval Agent |
| **Extraction Error** | Incorrect field value extracted from source | ORR of 52% misread as 62% | Extraction Agent |
| **Schema Mismatch** | Extracted data doesn't conform to expected structure | Median PFS stored without units or confidence interval | Extraction Agent |
| **Aggregation Distortion** | Cross-trial comparison introduces errors | Comparing intent-to-treat vs evaluable populations without noting | Response Generator |
| **Citation Misattribution** | Claim attributed to wrong source | ORR from ZUMA-1 incorrectly cited as JULIET | Verifier Agent / Response Generator |
| **Invented Evidence** | Fabricated trial, endpoint, or numeric value | System reports "ZUMA-3 showed 75% ORR" (no such trial) | Planner / Extraction / Verifier failure |
| **Overconfident Synthesis** | Makes definitive comparative claim without sufficient evidence | "Therapy A is superior to B" when only indirect comparison possible | Response Generator |
| **Verifier Bypass** | Unsupported claim passes verification | Verifier fails to flag missing citation | Verifier Agent |
| **Planning Gap** | Checklist omits critical dimension | Query about safety but planner doesn't request toxicity data | Planner Agent |

---

## Evaluation Protocol

### Phase 1: Automated Metrics (Week 10-11)
1. Run each benchmark query through system
2. Extract structured outputs (table, narrative, citations)
3. Compare extracted facts to gold standard (automated field matching)
4. Compute extraction accuracy, citation precision/recall
5. Measure robustness via 5 paraphrased runs per query

### Phase 2: Manual Audit (Week 11-12)
1. Two evaluators independently review system outputs
2. Flag hallucinations, citation errors, comparative reasoning failures
3. Categorize errors using failure taxonomy
4. Measure inter-rater reliability (Cohen's kappa)
5. Reconcile disagreements via source document review

### Phase 3: Failure Analysis (Week 12)
1. For each error, trace back through system logs (planner → retrieval → extraction → verification → generation)
2. Identify root cause (which module failed, why)
3. Quantify error distribution across modules
4. Generate recommendations for architecture improvements

---

## Acceptance Criteria

For the system to be considered "evaluation-ready" for the capstone:

| Criterion | Threshold | Rationale |
|---|---|---|
| Hallucination Rate | **< 5%** | Core reliability requirement; high-stakes domain cannot tolerate invented evidence |
| Extraction Accuracy | **> 85%** | Structured data must be trustworthy; allows small margin for ambiguous source text |
| Citation Precision | **> 90%** | Provenance is critical; every claim must be traceable to specific source |
| Planning Completeness | **> 95%** | Planner must consistently structure reasoning across population/endpoints/safety |
| Critical Comparative Errors | **0** | No invalid cross-trial comparisons (e.g., mismatched populations) in final output |
| Uncertainty Quantification | **100% when needed** | System must flag indirect comparisons, missing data, study limitations |

**Informational Metrics** (no pass/fail threshold):
- Citation Recall (measures conservativeness vs comprehensiveness)
- Robustness (measures output stability; high variance indicates reliability risk)

---

## Timeline

| Phase | Duration | Activities | Deliverables |
|---|---|---|---|
| **Corpus Curation** | 2 weeks | Identify sources, verify quality, archive PDFs | Curated corpus (8-12 sources) with metadata |
| **Schema Development** | 1 week | Finalize extraction schema, validate on sample trial | Schema v1.0 + sample extraction |
| **Gold Standard Creation** | 2 weeks | Dual extraction, reconciliation, expert checklist annotation | Gold CSV + annotated benchmark queries |
| **Agent Implementation** | 5 weeks | Build planner, retrieval, extraction, memory, verifier, generator | Working multi-agent prototype |
| **Integration & Testing** | 2 weeks | Wire agents, implement feedback loops, unit tests | End-to-end system with test coverage |
| **Evaluation Execution** | 2 weeks | Run benchmark, compute metrics, manual audit, failure analysis | Quantitative results + error taxonomy |
| **Final Analysis & Writing** | 2 weeks | Interpret findings, document limitations, write thesis | Final capstone document |

**Total**: ~16 weeks (4 months)

---

## Ethical and Scope Constraints

### What This System Is
- A **research prototype** for studying AI reliability in evidence synthesis
- A **constrained evaluation** of multi-agent reasoning in oncology
- A **transparency and verification** case study

### What This System Is Not
- Not a clinical decision support tool
- Not intended for patient-facing use
- Not a replacement for systematic review or meta-analysis
- Not validated for regulatory or guideline use

### Explicit Disclaimers in Output
Every system response will include:
> "This is a research prototype for evaluating AI evidence synthesis. Outputs are not validated for clinical use and should not inform treatment decisions. Consult peer-reviewed literature and clinical guidelines."

---

## Expected Contributions

1. **Architectural pattern**: Modular, verification-first design for high-stakes AI reasoning
2. **Evaluation methodology**: Comprehensive failure taxonomy for evidence synthesis systems
3. **Baseline performance**: Quantitative reliability metrics for oncology treatment comparison
4. **Failure mode analysis**: Systematic identification of where and why agentic reasoning breaks down
5. **Transparency mechanisms**: Memory provenance, citation audit logs, uncertainty surfacing

---

**Evaluation Framework Version**: 1.0 (February 2026)  
**Status**: Design complete; implementation in progress  
**Next Milestone**: Gold standard creation (Week 4)
