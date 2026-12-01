# TRACE assessment: CIS-HF-GEN-001 v1.2

Site R0B, bundle built 2026-11-24, run run1, vocabulary release 'v5.0 29-AUG-26' (vocabulary table, 'None' row), engine 0.3.0, 2026-12-01.

CIS status: SIGNED -- TRACE clinical sign-off 2026-12-01. Open placeholders in the CIS: 13.

Synthetic data: figures demonstrate the mechanism, not prevalence.

Run manifest: accepted vocabulary release 'v5.0 29-AUG-26' (supersedes the CIS's ATHENA_2025Q3_UK).
Closure CC-001: SNOMED Condition at v5.0 29-AUG-26: PROPOSED, not declared: no effect.

## Requirements

| Requirement | Part | Status | Why |
|---|---|---|---|
| REQ-01 | clinical_construct | **PASS** | definition present; clinical review dated 2026-12-01 |
| REQ-02 | concept_semantics | **PASS** | all 7 listed concepts relate to intent within tolerance 1 |
| REQ-03 | concept_semantics | **NEEDS_REVIEW** | no boundary control admitted; 15 concept(s) under I13.9, I25.5, I25.9, I42.x, J81 have no hierarchy path to the anchor, which counts as absence of evidence until closure is declared complete in the run manifest |
| REQ-04 | concept_semantics | **PASS** | every admitted concept is in Condition |
| REQ-05 | data_realisation | **FAIL** | diagnosis position: UNMET (POSITION_NOT_REPRESENTED); source value: MET; source concept id retained on 15 of 15 code rows in scope |
| REQ-06 | phenotype_logic | **PASS** | every bundle input is hashed in its manifest; vocabulary release recorded (v5.0 29-AUG-26) |
| REQ-07 | phenotype_logic | **PASS** | every relevant code row (15) is attributable to v0.4 mapping decisions (15 decisions, per rule and code); coded_id as defined by the synthetic workbook's Match file |

## Capabilities

| Capability | Status | Effect | Finding |
|---|---|---|---|
| CAP-DXROUTE | **UNMET** | ROUTE_COVERAGE_DIVERGENCE | diagnoses do not reach OMOP from every feed (AE, OP). AE: 0 of 7 diagnosis items at source reach OMOP; routes with rows: none; routes without rows: SusAEAsthmaticPatient, SusAEConditionOccurrence, SusAEDiabeticPatient; APC: 27 of 27 diagnosis items at source reach OMOP; routes with rows: SusAPCConditionOccurrence, SusAPCSusDiagnosisObservation; OP: 17 of 22 diagnosis items at source reach OMOP; routes with rows: SusOPConditionOccurrence, SusOPICDDiagnosisObservation. The cohort must read both condition_occurrence and observation |
| CAP-SRCVALUE | **MET** |  | source-value copy rules confirmed on the run: SusAPCConditionOccurrence, SusOPConditionOccurrence, SusAPCSusDiagnosisObservation, SusOPICDDiagnosisObservation |
| CAP-POSITION | **UNMET** | POSITION_NOT_REPRESENTED | no mapping rule writes condition_status_concept_id; position is staged (IsPrimaryDiagnosis) and dropped |
| CAP-RELEASE | **MET** |  | the run used 'v5.0 29-AUG-26', the release accepted in the run manifest (from the vocabulary table, 'None' row; SNOMED 2026-02-01 SNOMED CT International Edition; 2026-03-01 SNOMED CT US Edition; 2026-04-08 SNOMED CT UK Edition; ICD10 2021 Release; OPCS4 2021 Release). cdm_source.vocabulary_version is empty in the run; the CIS still names ATHENA_2025Q3_UK, superseded for stage1 by the run manifest |
| CAP-SERVICECTX | **UNMET** | ROUTE_COVERAGE_DIVERGENCE | not carried to OMOP (EG-003, EG-004); present at source: Main Specialty Code, Treatment Function Code |
| CAP-PROCCTX | **MET** |  | procedure source values confirmed on the run: SusAPCProcedureOccurrence, SusOPProcedureOccurrence; positions are not kept |

## Value set: codes the run wrote

| Status | Code rows |
|---|---|
| INCLUDE | 9 |
| OUT_OF_SCOPE | 26 |
| REVIEW | 6 |

26 code row(s) are out of scope: not in the CIS code lists and not linked to the anchor (left out of canonical_rows.csv, valueset.csv and provenance.json).

| Feed | Rule | Code | CIS role | Mapper rule | Target concept | Relation | Value set |
|---|---|---|---|---|---|---|---|
| APC | SusAPCConditionOccurrence | I110 | include | DIRECT_MAP | 314378 Hypertensive heart disease with congestive heart failure | narrowMatch (2) | INCLUDE |
| APC | SusAPCConditionOccurrence | I130 | include | DIRECT_MAP | 439696 Hypertensive heart and renal disease with (congestive) heart failure | narrowMatch (2) | INCLUDE |
| APC | SusAPCConditionOccurrence | I132 | include | DIRECT_MAP | 439694 Hypertensive heart and renal disease with both (congestive) heart failure and renal failure | narrowMatch (2) | INCLUDE |
| APC | SusAPCConditionOccurrence | I255 | boundary | DIRECT_MAP | 4110961 Generalized ischemic myocardial dysfunction | NOT_CHECKABLE | REVIEW |
| APC | SusAPCConditionOccurrence | I420 | boundary | DIRECT_MAP | 4163710 Dilated cardiomyopathy | NOT_CHECKABLE | REVIEW |
| APC | SusAPCConditionOccurrence | I500 | include | DIRECT_MAP | 319835 Congestive heart failure | narrowMatch (1) | INCLUDE |
| APC | SusAPCConditionOccurrence | I501 | include | DIRECT_MAP | 439846 Left ventricular failure | narrowMatch (1) | INCLUDE |
| APC | SusAPCConditionOccurrence | I50X | indeterminate | DIRECT_MAP | 316139 Heart failure | exactMatch (0) | REVIEW |
| APC | SusAPCConditionOccurrence | J81X | boundary | DIRECT_MAP | 4078925 Pulmonary edema | NOT_CHECKABLE | REVIEW |
| APC | SusAPCConditionOccurrence | P290 | unlisted | DIRECT_MAP | 4172864 Neonatal cardiac failure | narrowMatch (1) | INCLUDE |
| OP | SusOPConditionOccurrence | I130 | include | DIRECT_MAP | 439696 Hypertensive heart and renal disease with (congestive) heart failure | narrowMatch (2) | INCLUDE |
| OP | SusOPConditionOccurrence | I420 | boundary | DIRECT_MAP | 4163710 Dilated cardiomyopathy | NOT_CHECKABLE | REVIEW |
| OP | SusOPConditionOccurrence | I500 | include | DIRECT_MAP | 319835 Congestive heart failure | narrowMatch (1) | INCLUDE |
| OP | SusOPConditionOccurrence | I509 | include | DIRECT_MAP | 316139 Heart failure | exactMatch (0) | INCLUDE |
| OP | SusOPConditionOccurrence | I50X | indeterminate | DIRECT_MAP | 316139 Heart failure | exactMatch (0) | REVIEW |

## CIS codes through the relation function

| Role | Code | Standard concept | Relation | Value set | Reason |
|---|---|---|---|---|---|
| boundary | I13.9 | 195556 Hypertensive heart AND renal disease | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I25.5 | 4110961 Generalized ischemic myocardial dysfunction | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I25.9 | 315286 Chronic ischemic heart disease | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 4141588 Primary eosinophilic endomyocardial restrictive cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 321319 Cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 316428 Hypertrophic obstructive cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 314370 Endocardial fibroelastosis | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 321319 Cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 35615148 Cardiomyopathy caused by drug | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 4124693 Hypertrophic cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 37164777 Alcoholic cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 321319 Cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 4163710 Dilated cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I42.x | 4190773 Restrictive cardiomyopathy | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| boundary | I51.9 | 321588 Heart disease | broadMatch (2) | BLOCK | BEYOND_GRANULARITY_TOLERANCE |
| boundary | J81 | 4078925 Pulmonary edema | NOT_CHECKABLE | REVIEW | NO_SHARED_HIERARCHY |
| include | I11.0 | 314378 Hypertensive heart disease with congestive heart failure | narrowMatch (2) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| include | I13.0 | 439696 Hypertensive heart and renal disease with (congestive) heart failure | narrowMatch (2) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| include | I13.2 | 439694 Hypertensive heart and renal disease with both (congestive) heart failure and renal failure | narrowMatch (2) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| include | I50.0 | 319835 Congestive heart failure | narrowMatch (1) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| include | I50.1 | 439846 Left ventricular failure | narrowMatch (1) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| include | I50.9 | 316139 Heart failure | exactMatch (0) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| include | 84114007 | 316139 Heart failure | exactMatch (0) | INCLUDE | ADMITTED_BY_CIS_POLICY |
| indeterminate | I50 | 316139 Heart failure | exactMatch (0) | REVIEW | INDETERMINATE_NOT_SUFFICIENT |

## Findings

- **Warning** INDETERMINATE_CODE (SusAPCConditionOccurrence, I50X): I50X is on the CIS's indeterminate list: a candidate to flag, not sufficient on its own.
- **Warning** UNLISTED_CODE_ADMITTED_BY_CONCEPT (SusAPCConditionOccurrence, P290): P290 is not in the CIS code lists, but its standard concept is admitted: a concept-based and a source-code cohort would differ here.
- **Warning** INDETERMINATE_CODE (SusOPConditionOccurrence, I50X): I50X is on the CIS's indeterminate list: a candidate to flag, not sufficient on its own.

Every 13-step trace is in provenance.json. Labels there: tested = observed in the run; read = read from a file; inferred = a judgement of the adapter.
