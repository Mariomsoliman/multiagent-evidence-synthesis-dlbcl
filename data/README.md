# Data Directory

This directory contains the curated corpus of high-quality oncology sources for the CD19 DLBCL evidence synthesis project.

## Planned Contents

### Curated Corpus (`/curated-corpus/`)
- **Purpose**: Manually verified, high-quality sources for CD19-targeted therapies in DLBCL
- **Size**: 8-12 pivotal trials, meta-analyses, FDA labels
- **Format**: PDF archives with metadata (PMID, DOI, NCT number)

### Expected Sources

| Trial/Source | Therapy | Publication | PMID |
|-------------|---------|-------------|------|
| JULIET | Tisagenlecleucel | N Engl J Med 2019 | 30428871 |
| ZUMA-1 | Axicabtagene ciloleucel | N Engl J Med 2017 | 29226797 |
| TRANSCEND | Lisocabtagene maraleucel | Lancet 2020 | 32888407 |
| (Additional sources) | Various | TBD | TBD |

### Gold Standard (`/gold-standard/`)
- **Purpose**: Manual extractions for evaluation benchmark
- **Format**: CSV with one row per trial, columns matching structured schema
- **Fields**: 25+ standardized fields (therapy name, phase, ORR, PFS, OS, toxicity, etc.)
- **Validation**: Dual extraction with inter-rater reconciliation

### Metadata (`/metadata/`)
- Source provenance (PMID, DOI, publication date)
- Extraction timestamps
- Curator notes

## Data Collection Status

| Phase | Status | Timeline |
|-------|--------|----------|
| Source identification | ✅ Planned | Week 1-2 |
| Quality verification | 🔄 In progress | Week 2 |
| PDF archival | ⏳ Pending | Week 2-3 |
| Manual extraction | ⏳ Pending | Week 3-4 |
| Gold standard validation | ⏳ Pending | Week 4-5 |

## Ethical and Legal Considerations

- **No patient-level data**: Only published, aggregated trial results
- **Citation compliance**: All sources properly cited with PMID/DOI
- **Research use only**: Data used solely for academic evaluation of AI system reliability
- **No redistribution**: PDFs not included in public repository due to copyright; only metadata and extractions provided

## Data Schema

See [`docs/structured-evidence-schema.md`](../docs/structured-evidence-schema.md) for complete field definitions and examples.

---

**Status**: Directory structure prepared; corpus curation in progress  
**Last Updated**: February 2026
