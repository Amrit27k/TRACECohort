# TRACE: Stage 1 specifications

TRACE checks whether a cohort built from OMOP data in a secure data environment (SDE) still means what the study
intended. A study states its intent in a **Cohort Intent Specification (CIS)**. A trust's ETL is described through an
**adapter** in a standard form. The TRACE engine compares the two and writes one verdict per requirement, each backed by a
**provenance record** that links the cohort definition to the mapping decisions behind it.

This repository holds the Stage 1 specifications and one worked example: heart failure, on synthetic data mapped by the
Oxford OMOP Data Mapper for one NENC SDE trust (R0B). The adapter and engine code are not published yet; they are shown
to reviewers at the stage gate and released openly in WP5.

**Synthetic data: every figure demonstrates the mechanism, not prevalence. No patient data is in this repository.**

## Deliverables

| Stage 1 deliverable | Files |
|---|---|
| CIS authoring template with one exemplar (D1.1) | `cis/CIS-HF-GEN-001_v1.2-draft.yaml` |
| Prototype engine and adapter interface on one exemplar with synthetic data (D2.1, D2.3) | `adapter/contract/`, `adapter/template/`; the engine's output for the exemplar in `engine/out/hf_run1/` |
| Initial library of semantic assurance checks | The checks and their results for the exemplar: `engine/out/hf_run1/` (requirements, capabilities, code assessments, findings) |
| Proof-of-concept provenance model linking cohort definitions to mapping decisions (D2.2) | `engine/provenance/` |

## Contents

| Path | What |
|---|---|
| `cis/CIS-HF-GEN-001_v1.2-draft.yaml` | Heart failure CIS (draft, open decisions marked `<<DECIDE>>`) |
| `adapter/contract/trace_adapter_contract.json` | The adapter contract (0.3.1): the tables a trust bundle must hold, and the run-level `mapping_decision` table, with types, keys and allowed values |
| `adapter/template/adapter_engine.schema.json`, `.schema.yaml` | Schema of the site file: what a trust declares about its source extract and ETL |
| `adapter/template/adapter_engine_template.yaml` | Blank site file, every key commented |
| `adapter/template/adapter_engine_reference.html` | Every site-file key explained, with R0B as the example |
| `engine/provenance/README.md` | The provenance model: structure, sections, ids |
| `engine/provenance/provenance_record.schema.json`, `.schema.yaml` | The provenance record template (0.2.1), W3C PROV based |
| `engine/provenance/provenance_record_template.yaml` | Blank record, every field commented |
| `engine/provenance/examples/hf_run1_provenance.yaml` | The heart failure record for R0B Run 1 |
| `engine/provenance/examples/hf_run1_provenance_prov.json` | The same record in W3C PROV-JSON |
| `engine/out/hf_run1/verdicts.md` | The heart failure assessment for people: requirements, capabilities, value set, findings |
| `engine/out/hf_run1/requirements.csv`, `capabilities.csv` | REQ-* and CAP-* results with reasons and evidence ids |
| `engine/out/hf_run1/canonical_rows.csv`, `valueset.csv`, `findings.csv` | One row per code the run wrote that is in scope for the CIS: its mapping decisions, relation to intent, value-set status, findings |
| `engine/out/hf_run1/cis_codes.csv` | Every code the CIS lists, through the relation function |
| `engine/out/hf_run1/provenance.json`, `provenance_prov.json` | The record in JSON and PROV-JSON (the same record as the example) |

The JSON schemas are the source; the YAML files are generated from them. Paths inside the provenance record (for
example `../adapter/out/bundle_r0b`) name where the inputs were on the machine that ran the assessment; those inputs
are identified by their SHA-256 and are not in this repository.

## How the pieces connect

```
CIS (study intent) ─────────────────────┐
                                        ├─> TRACE engine ─> verdicts + provenance record
Trust bundle (mapping rules, MD-)  ─────┤
Run: mapping decisions (MDC-) ──────────┘
```

- A **mapping rule** (`MD-`) is one ETL transform filling one OMOP column, from the mapper's documentation.
- A **mapping decision** (`MDC-`) is one rule applied to one source code in one context (dataset, coded element,
  position) in a run: for example, ICD-10 I50.0 in the APC primary diagnosis, resolved directly to its OMOP concept.
- The provenance record cites the CIS, every input with its SHA-256, the decisions for the codes in scope for the CIS,
  the rules behind them, the code assessments (13 relation steps each) and the evidence gaps, so a reviewer can follow
  any verdict from the requirement down to the source column.

## Heart failure example, R0B Run 1 (synthetic)

Record `PR-1f8c6e1ef3f61807`, CIS-HF-GEN-001 v1.2-draft, accepted vocabulary release v5.0 29-AUG-26: 15 mapping
decisions from 9 rules, 15 code assessments for codes the run wrote, 24 for codes the CIS lists. Requirements: REQ-02,
REQ-04, REQ-06 and REQ-07 pass; REQ-03 needs review; REQ-01 fails (the CIS's clinical review date is still open);
REQ-05 fails (diagnosis position is not carried to OMOP in this run).

## Licence

To be decided by the project (see `LICENSE`).
