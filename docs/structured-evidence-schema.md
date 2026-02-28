# Structured Evidence Schema — CD19 DLBCL Treatment Comparison

**Purpose**: Standardized extraction schema for oncology trial data to support consistent, structured evidence synthesis

**Scope**: CD19-targeted therapies in Diffuse Large B-Cell Lymphoma (DLBCL)

---

## Schema Definition

| Field Name | Type | Short Description | Example |
|---|---|---|---|
| Therapy Name | text | Official or investigational name of therapy | Tisagenlecleucel (Kymriah) |
| NCT Number | text | ClinicalTrials.gov identifier | NCT02445248 |
| Trial Phase | categorical | Clinical trial phase (I, I/II, II, III, IV) | Phase II |
| Study Design | categorical | Design type (single-arm, RCT, open-label, blinded) | Single-arm, multicenter, open-label |
| Population Summary | text | Key eligibility criteria | R/R DLBCL, ≥2 prior lines, ECOG 0-1, age ≥18 |
| Line of Therapy | categorical | Treatment line or relapse/refractory status | Third-line or later (median 3 prior regimens) |
| Sample Size (Enrolled) | numeric | Number of patients enrolled in study | n=111 |
| Sample Size (Evaluable) | numeric | Number of patients included in efficacy analysis | n=93 |
| Primary Endpoint | text | Protocol-defined primary outcome measure | Best overall response rate (ORR) by month 3 |
| ORR (%) | numeric | Objective response rate (CR + PR) | 52% (95% CI: 41–62) |
| CR Rate (%) | numeric | Complete response rate | 40% (95% CI: 30–50) |
| Median PFS | text | Median progression-free survival with units and CI | 3.1 months (95% CI: 2.9–4.2 months) |
| Median OS | text | Median overall survival with units and CI | 11.1 months (95% CI: 6.6–NE) |
| Follow-up Duration | text | Median or mean follow-up time | Median 14 months (range: 0.1–26) |
| Grade 3+ CRS (%) | numeric | Cytokine release syndrome (CTCAE grade ≥3) | 22% (any grade 58%) |
| Grade 3+ Neurotoxicity (%) | numeric | Neurologic adverse events (CTCAE grade ≥3) | 12% (any grade 21%) |
| Other Major Toxicities | text | Notable adverse events (infections, cytopenias, etc.) | Prolonged cytopenias 35%, infections 20% |
| Study Limitations | text | Methodological or generalizability constraints | Single-arm design, short follow-up, no control arm |
| Comparator Arm (if RCT) | text | Standard of care or control therapy | Standard chemotherapy (investigator's choice) |
| Statistical Significance | text | p-values or confidence intervals for primary endpoint | p < 0.001 vs historical control (ORR 26%) |
| Publication Year | numeric | Year of primary publication | 2019 |
| First Author | text | Lead author surname | Schuster |
| Journal | text | Publication venue | New England Journal of Medicine |
| Citation | citation | Full reference with PMID or DOI | Schuster SJ et al. N Engl J Med. 2019;380(1):45-56. PMID:30428871 |

---

## Schema Notes

### Design Rationale
- **Granular efficacy fields**: Separate ORR, CR, PFS, OS to enable precise comparison
- **Toxicity stratification**: Grade 3+ events reported separately from any-grade for risk assessment
- **Population clarity**: Line of therapy and eligibility captured to contextualize outcomes
- **Citation provenance**: Every extraction links to verifiable source

### Handling Missing Data
- Fields without reported data marked as `"NR"` (not reported) or `"NA"` (not applicable)
- Indirect evidence (e.g., pooled analyses, subgroup data) flagged with `"indirect"` qualifier
- Confidence intervals included when available; point estimates only when CIs not reported

### Data Types
- **Numeric**: Percentages, counts, survival times (stored as float)
- **Text**: Free text for complex fields (population, toxicity descriptions)
- **Categorical**: Controlled vocabulary (phase, design, line of therapy)
- **Citation**: Structured reference with PMID for automated lookup

---

## Usage in Multi-Agent System

1. **Extraction Agent** populates this schema from unstructured trial publications
2. **Memory Module** stores extraction records in JSON format with schema validation
3. **Verifier Agent** checks that comparative claims reference specific schema fields
4. **Response Generator** queries memory using schema field names for table generation

---

## Quality Control

- **Gold standard validation**: 10% of extractions manually checked against source documents
- **Inter-extractor reliability**: Multiple extractions of same source should match within tolerance (±2% for numeric fields)
- **Citation audit**: Every extraction must link to specific page/table in source document

---

## Future Extensions

- Add fields for biomarker subgroups (e.g., MYC/BCL2 double-hit, cell of origin)
- Capture time-to-event data (PFS/OS curves) as structured JSON
- Include quality-of-life endpoints when reported
- Expand to other CD19 disease contexts (CLL, ALL)

---

**Schema Version**: 1.0 (February 2026)  
**Maintainer**: Capstone Research Prototype  
**Validation Status**: Draft (pending gold-standard benchmark creation)
