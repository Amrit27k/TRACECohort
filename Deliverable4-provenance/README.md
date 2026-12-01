# TRACE provenance record template (D2.2)

Template version 0.2.1, 1 December 2026 (0.2.0 and 0.1.0: 1 December and 30 November 2026). Written by the TRACE engine (0.3.0 and later) on every run.

## What a record is

One record covers one CIS, one trust bundle and one mapper run, and holds only what is in scope for that CIS. For every verdict it gives the evidence behind it,
down to the source columns, and states which human declarations it relied on. A reviewer can start at a requirement
verdict and follow ids to the exact rule, staging column, source column and vocabulary step that produced it.

## Architecture

The record follows W3C PROV (https://www.w3.org/TR/prov-overview/): **entities** are things, **activities** produce
them, **agents** are responsible. TRACE adds the assessment layer on top.

```
 agents          AGT-MAPPER      AGT-ADAPTER       AGT-ENGINE        people or roles (from declarations)
                    |                |                 |
 activities   ACT-MAPPER-RUN  ACT-ADAPTER-BUILD  ACT-RUN-EXPORT  ACT-CIS-EXPORT  ACT-ASSESSMENT
                    |                |                 |               |              |
 entities     ENT-SNAPSHOT     ENT-BUNDLE        ENT-RUN-EXPORT  ENT-CIS-EXPORT  ENT-OUTPUT
              ENT-CIS   ENT-RUN-MANIFEST   ENT-RELEASE   ENT-MAPPING-DECISIONS (adapter, ACT-MAPPING-DECISIONS)

 declarations   DECL-RELEASE (accepted vocabulary release), CC-nnn (closure completeness): DECLARED or PROPOSED

 assessment     REQ-nn  --refs-->  CAP-*, CA-*, MD-*, EG-*, PS-*, ENT-*, DECL-*
                CAP-*   --refs-->  EG-*
                value set entry  -->  CA-R*
 evidence       CA-*  code assessment: 13 relation steps, closure basis, findings  --refs-->  MD-*, CC-*
                MDC-* v0.4 mapping decision: one rule applied to one code in one context (dataset, coded_id, position)  --refs-->  MD-*
                MD-*  mapping rule: transform x OMOP column -> staging column -> source columns (each tested/read/inferred), run check  --refs-->  EG-*, PS-*
                EG-*  evidence gap      PS-*  preparation step
```

Every `refs` value is the id of an object in the same record. The engine refuses (exit 1) a record that breaks the
schema or has a reference that does not resolve.

## Sections

| Section | Holds |
|---|---|
| header | `record_type`, `template_version`, `record_id` (hash of the input hashes: same inputs, same id), `generated_on`, `stage`, synthetic-data `label`, `subject` (CIS, version, site, run) |
| `entities` | Inputs and outputs with type, version, location and SHA-256 where it is a file or folder |
| `activities` | What used and generated which entities, with which software |
| `agents` | Software with versions; people or roles named in declarations |
| `declarations` | Human decisions the verdicts depend on. A declaration without who and when is PROPOSED and has no effect on closure |
| `assessment` | Requirements (PASS, FAIL, NEEDS_REVIEW, NOT_CHECKABLE), capabilities, value set; each cites its evidence. The value set gives `out_of_scope_rows`: codes the run wrote that the CIS neither lists nor links to its anchor, counted but not recorded |
| `mapping_decisions` | Each cited v0.4 mapping decision (toolkit STG-02): rule, route, dataset, coded_id, position, raw code, target concept, decision rule, release. Id `MDC-` + hash(etl_rule_id, etl_rule_version, dataset_id, coded_id, ordinal, source_code_raw) |
| `mapping_rules` | Each cited mapping rule (`MD-`, transform x OMOP column) with its staging and source chain and the check against the run. A rule is not a decision |
| `code_assessments` | Each code through the relation function: `CA-R*` codes the run wrote that are in scope (citing their decisions and rule), `CA-C*` codes the CIS lists |
| `evidence_items` | Cited evidence gaps and preparation steps |
| `open_items` | CIS fields still undecided |

Evidence labels are those of the adapter: tested, read, inferred.

## Files

| File | What |
|---|---|
| `provenance_record.schema.json` | The template (JSON Schema). Uses only type, required, properties, items, minItems, minLength, enum, pattern, so the engine checks it without extra packages (`trace_engine_lib/schema_check.py`) |
| `examples/hf_run1_provenance.json` | Record PR-9e5190471c9b850a for CIS-HF-GEN-001 v1.2-draft on R0B Run 1 (synthetic): 15 mapping decisions, 9 mapping rules, 15 run code assessments (26 out-of-scope rows counted) |
| `examples/hf_run1_provenance_prov.json` | The same record in PROV-JSON |
| `provenance_record_template.yaml` | Blank record in YAML, every field commented (what it holds, required, allowed values). Same form as the CIS template |
| `provenance_record.schema.yaml` | The schema in YAML |
| `examples/hf_run1_provenance.yaml` | The HF Run 1 record in YAML |

The JSON schema is the source. The YAML files are generated from it by `python make_provenance_yaml.py` (from
`trace\engine`); rerun it after any change to the schema. A test fails if they differ.

Each engine run writes `provenance.json` and `provenance_prov.json` into its output folder.

## Checking a record yourself

From `trace\engine`:

```powershell
python -c "import json,sys; sys.path.insert(0,'.'); from trace_engine_lib import schema_check, provenance; r=json.load(open('out/hf_run1/provenance.json')); s=json.load(open('provenance/provenance_record.schema.json')); print(schema_check.check(r,s) + provenance.dangling(r) or 'valid')"
```

## Not yet in the template

- Mapper run start and end times, and a hash of the snapshot (large; its location is recorded).
- Signatures. A record is identified by its hash, not signed.

## Version 0.2.0 (1 December 2026)

Mapping decisions follow the v0.4 definition (per rule and code), produced by the adapter (`make_items.py`,
`items/mapping_decision.csv`); the former per-rule entries move to `mapping_rules`. `coded_id` and `ordinal` in the
decision key follow the synthetic workbook's Match file (`<dataset>.<role>`; diagnosis and procedure carry an ordinal,
specialty and treatment function do not).

## Version 0.2.1 (1 December 2026)

The record holds only what is in scope for its CIS. Codes the run wrote that the CIS neither lists nor links to its
anchor are left out of `code_assessments`, the value set entries and `mapping_decisions`, and counted in
`assessment.valueset.out_of_scope_rows`. For HF Run 1 this removes 26 rows (lymphoma and other unrelated codes) and the
26 decisions and 2 rules that only they cited. Paths in `entities` are relative to the engine folder.
