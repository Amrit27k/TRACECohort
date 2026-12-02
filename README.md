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
| CIS authoring template with one exemplar | `Deliverable1-cis/CIS-HF-GEN-001_v1.2-draft.yaml` |
| Prototype engine and adapter interface on one exemplar with synthetic data | `Deliverable2-adapter-engine/adapter/contract/`, `Deliverable2-adapter-engine/adapter/adapter_template/`; the engine's output for the exemplar in `Deliverable2-adapter-engine/engine/out/hf_run1/` |
| Patient view of the exemplar | `Deliverable2-adapter-engine/engine/out/patient_view_run1_hf/` |
| Initial library of semantic assurance checks for OMOP concepts and mappings | `Deliverable3-concepts-mappings/` (mapping rules and their checks against the run), with the engine's concept checks for the exemplar in `Deliverable2-adapter-engine/engine/out/hf_run1/` |
| Proof-of-concept provenance model linking cohort definitions to mapping decisions | `Deliverable4-provenance/` |

## Contents

| Path | What |
|---|---|
| `Deliverable1-cis/CIS_generic_template.yaml` | Main CIS template (deliverable) |
| `Deliverable1-cis/CIS-HF example sign-off template.docx.yaml` | Sign-off decision template for the CIS |
| `Deliverable1-cis/CIS-HF-GEN-001_v1.2-draft.yaml` | Heart failure CIS example (draft, open decisions marked `<<DECIDE>>`) |
| `Deliverable1-cis/CIS-LYMPH-cHL-001_v1.11-draft.yaml` | cHL CIS example |
| `Deliverable2-adapter-engine/adapter/contract/trace_adapter_contract.json` | The adapter contract: the tables a trust bundle must hold, and the run-level `mapping_decision` table, with types, keys and allowed values |
| `Deliverable2-adapter-engine/adapter/adapter_template/adapter_engine.schema.json`, `.schema.yaml` | Schema of the site file: what a trust declares about its source extract and ETL |
| `Deliverable2-adapter-engine/adapter/adapter_template/adapter_engine_template.yaml` | Blank site file, every key commented |
| [`Deliverable2-adapter-engine/adapter/adapter_template/adapter_engine_reference.html`](https://amrit27k.github.io/TRACECohort/Deliverable2-adapter-engine/adapter/adapter_template/adapter_engine_reference.html) | Every site-file key explained, with R0B as the example |
| `Deliverable2-adapter-engine/engine/out/hf_run1/verdicts.md` | The heart failure assessment for people: requirements, capabilities, value set, findings |
| `Deliverable2-adapter-engine/engine/out/hf_run1/requirements.csv`, `capabilities.csv` | REQ-* and CAP-* results with reasons and evidence ids |
| `Deliverable2-adapter-engine/engine/out/hf_run1/canonical_rows.csv`, `valueset.csv`, `findings.csv` | One row per code the run wrote that is in scope for the CIS: its mapping decisions, relation to intent, value-set status, findings |
| `Deliverable2-adapter-engine/engine/out/hf_run1/cis_codes.csv` | Every code the CIS lists, through the relation function |
| `Deliverable2-adapter-engine/engine/out/hf_run1/provenance.json`, `provenance_prov.json` | The record in JSON and PROV-JSON (the same record as the example) |
| [`Deliverable2-adapter-engine/engine/out/patient_view_run1_hf/patient_view.html`](https://amrit27k.github.io/TRACECohort/Deliverable2-adapter-engine/engine/out/patient_view_run1_hf/patient_view.html) | Patient view of Run 1: one section per person, where each source value went and whether the cohort includes them |
| `Deliverable3-concepts-mappings/column_lineage.csv` | Every mapping rule the ETL documents: the output column it fills, how (copy, constant, lookup, concept resolution), from which source columns, with the rule text and an evidence label. The rules the checks refer to |
| `Deliverable3-concepts-mappings/decision_check.csv` | Each mapping rule checked against what Run 1 wrote: confirmed (80), no output rows (167), not checkable in this version (200: concept resolution and lookups, which the engine's concept checks cover); none failed |
| [`Deliverable3-concepts-mappings/mapper_guide.html`](https://amrit27k.github.io/TRACECohort/Deliverable3-concepts-mappings/mapper_guide.html) | Guide to the ETL's metadata: which documentation and transforms were read, how a row travels from staging to OMOP, and what never reaches OMOP (specialty, treatment function, diagnosis position) |
| `Deliverable4-provenance/README.md` | The provenance model: structure, sections, ids |
| `Deliverable4-provenance/provenance_record.schema.json`, `.schema.yaml` | The provenance record template, W3C PROV based |
| `Deliverable4-provenance/provenance_record_template.yaml` | Blank record template of provenance |
| `Deliverable4-provenance/examples/hf_run1_provenance.json`, `.yaml` | The heart failure record for R0B Run 1 |

The JSON schemas are the source; the YAML files are generated from them.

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

CIS-HF-GEN-001 v1.2, accepted vocabulary release
v5.0 29-AUG-26: 15 mapping decisions (made by 2 rules), 13 mapping rules cited in all, 15 code assessments for codes the
run wrote, 24 for codes the CIS lists. Requirements: REQ-01, REQ-04, REQ-06 and REQ-07 pass; REQ-02 and REQ-03 need
review (REQ-02: P29.0, Neonatal cardiac failure, is not in the CIS but its concept enters a concept-based cohort);
REQ-05 fails (diagnosis position is not carried to OMOP in this run). CAP-DXROUTE is unmet: no A&E diagnosis reaches
OMOP in this run.

In the patient view, the STRICT and PERMISSIVE cohorts each take in 5 cases, one of them against intent (HF-10, through
P29.0). The SOURCE_VALUE cohort takes in 3, none against intent.

## Patient view 
[Open Patient View](https://amrit27k.github.io/TRACECohort/Deliverable2-adapter-engine/engine/out/patient_view_run1_hf/patient_view.html)

The patient view joins the adapter's per-item accounting with the engine's assessment, one section per person. For each
coded source value it shows where it went (mapped, merged, not staged, rejected and so on), the mapping decisions that
handled it, and whether a cohort built on OMOP would include the person. It compares three ways of building the cohort:

- **STRICT:** OMOP concepts the value set admits;
- **PERMISSIVE:** any concept related to the intent;
- **SOURCE_VALUE:** the CIS codes in the kept source values.

It then marks each person as agreeing with the intent at source, admitted against it, or missed. It decides nothing of
its own: it reads the run folder and the engine output.

The cases are the planted synthetic cases HF-01 to HF-11. On real data the patient view is patient-level and stays
inside the secure environment; only the aggregate `cohort_summary.csv` would leave, after small-number checks.
