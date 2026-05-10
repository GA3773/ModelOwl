# Pharma Domain Context for ModelOwl Development

This document provides pharmaceutical manufacturing domain knowledge that Claude Code should reference when making design decisions, writing prompts, or structuring data models.

## The Deviation Investigation Workflow (What ModelOwl Automates)

A deviation in pharma manufacturing is any departure from approved procedures, specifications, or established standards. When one occurs, the following workflow is triggered:

1. **Deviation Logged** — an operator or QA person documents the event (what happened, when, where, which batch, which equipment)
2. **Classification** — QA classifies severity: Critical (patient safety impact), Major (product quality impact), Minor (documentation/procedural)
3. **Investigation Initiated** — a senior QA person is assigned to investigate root cause
4. **Document Archaeology** — the investigator pulls: previous similar deviations, relevant SOPs, the batch's BMR, equipment maintenance logs, training records
5. **Root Cause Analysis** — using methods like 5-Why, Fishbone/Ishikawa, or Fault Tree Analysis
6. **Impact Assessment** — which batches, products, markets are affected?
7. **CAPA Defined** — Corrective actions (fix this instance) and Preventive actions (prevent recurrence)
8. **Investigation Report Written** — formal document with all findings, signed by investigator and QA head
9. **CAPA Executed and Verified** — actions taken, effectiveness confirmed
10. **Deviation Closed** — QA head signs off

Steps 4-7 are where ModelOwl adds value. The investigator currently does this manually, taking 8-40 hours per major deviation.

## What ModelOwl's RAG System Needs to Know

### Deviation Log Fields (typical)
- Deviation ID (e.g., DEV-2025-0342)
- Date/time of occurrence
- Date/time of discovery
- Plant/site
- Area/department
- Product name and batch number
- Equipment ID (if applicable)
- Description of deviation
- Immediate action taken
- Severity classification (Critical/Major/Minor)
- Assigned investigator
- Root cause category (Human Error, Equipment Failure, Process Deviation, Material Issue, Environmental, Procedural Gap)
- Root cause description
- CAPA number(s)
- Status (Open, Under Investigation, CAPA Pending, Closed)
- Closure date

### Investigation Report Structure (audit-ready, all 9 steps)

An FDA/MHRA/EDQM auditor expects to see ALL of these sections in a complete 
deviation investigation. Missing any section is a potential 483 observation.

1. **Deviation Summary** — what happened, when, where, which batch, equipment
2. **Immediate Containment Actions** — what was done right away (batch hold, line stop, area quarantine). Auditor checks: were containment actions adequate for the deviation type?
3. **Severity Classification** — Critical / Major / Minor with documented rationale. Determines investigation depth and timeline.
4. **Scope / Batch Extension Assessment** — THE MOST COMMONLY MISSED SECTION. Which other batches ran on the same equipment? Same material lot? Same operator? Were any affected batches already distributed? This section MUST include a rationale for every batch included or excluded from scope. FDA's #1 citation: "investigation did not extend to other batches."
5. **Timeline of Events** — chronological reconstruction from before the deviation through detection and containment
6. **Root Cause Investigation:**
   - **Should vs Did comparison** — what SOPs/specs required vs what BMR/logs show happened
   - **Gap identification** — each gap classified as root cause or contributing factor
   - **5-Why Analysis** — drilling from symptom to systemic root cause
   - **Fishbone / Ishikawa Diagram** — 6M categorization (Man, Machine, Material, Method, Measurement, Environment)
   - **Operator statement** — what the operator says happened (auditor expects evidence of interview)
   - CRITICAL: "Human error" is NEVER an acceptable final root cause. Always find the systemic cause.
7. **CQA/CPP Impact Assessment** — for each Critical Quality Attribute:
   - CQA name, specification, actual test result, impacted yes/no, rationale
   - If CQA results unavailable, flag as "requires additional testing"
   - Severity-Occurrence-Detection (SOD) risk assessment with Risk Priority Number
   - **Batch Disposition Recommendation** — Release / Reject / Hold for Testing, with evidence-based rationale. This is the primary deliverable of any investigation.
8. **CAPA Recommendations** — each CAPA must include:
   - Type: Corrective (fix this instance) or Preventive (prevent recurrence)
   - Specific action linked to a specific identified gap
   - Responsible person/role and target date
   - Effectiveness verification criteria (how to prove it worked)
   - Effectiveness check due date
9. **Trend and Recurrence Analysis:**
   - Count of similar deviations in last 6/12/24 months
   - Trend direction (increasing/decreasing/stable)
   - Was this deviation a repeat? If yes, what previous CAPAs claimed to address it?
   - CAPA effectiveness failure flag: if same root cause recurs after closed CAPA, this is a critical finding
10. **ALCOA+ Compliance Flags** — any data integrity issues found in the documents
11. **Regulatory Notification Assessment:**
    - Field Alert Report (FAR) required? (If distributed batches affected)
    - Recall assessment required?
    - Regulatory notification to MHRA/EDQM/Health Canada required?
12. **Evidence Gaps** — what the investigation could NOT determine due to missing data, with recommended follow-up actions
13. **Conclusion and Approvals** — summary, investigator signature, QA head approval, plant head acknowledgment (for Major/Critical)

### Investigation Timeline Requirements
- Critical deviation: investigation due within 15 working days
- Major deviation: investigation due within 30 working days
- Minor deviation: investigation due within 45 working days
- Extensions must be justified in writing and approved by QA head
- CAPA implementation timelines must be documented with target dates
- CAPA effectiveness verification typically due 30-90 days after implementation

### ALCOA+ Compliance Flags ModelOwl Should Check
- Missing or illegible signatures
- Timestamps out of sequence (discovery before occurrence, closure before investigation)
- Backdated entries
- Gaps in sequential numbering
- Root cause listed as "Human Error" without deeper 5-Why analysis (flag as Major)
- CAPA without specific responsible person or target date
- CAPA without effectiveness verification criteria
- Investigation duration exceeding policy limits (e.g., >30 days for Major)
- Missing impact assessment
- No reference to similar past deviations or trending data
- Incomplete or blank fields in required sections
- Scope/batch extension not performed or not documented (flag as Critical)
- Affected batches distributed but no regulatory notification assessment (flag as Critical)
- Batch disposition decision missing or not evidence-based
- CQA impact assessment missing for deviations affecting process parameters
- Operator interview/statement not documented
- Containment actions inadequate for deviation type
- CAPA effectiveness failure: same root cause recurring after closed CAPA (flag as Critical)
- Investigation closed without all CAPA actions verified as implemented
- Environmental monitoring data not reviewed for deviations during manufacturing

## Common Root Cause Categories in Formulation Manufacturing
- **Operator Error:** incorrect parameter entry, missed step, wrong material
- **Equipment Malfunction:** mechanical failure, calibration drift, wear
- **Process Deviation:** temperature excursion, mixing time variance, weight variation
- **Material Issue:** incoming material OOS, supplier change, storage condition failure
- **Environmental:** HVAC failure, humidity excursion, contamination
- **Procedural Gap:** SOP unclear or outdated, training not current
- **Documentation Error:** transcription mistake, missing entry, incorrect batch record

## Regulatory Bodies ModelOwl Customers Face
- **USFDA** — United States Food and Drug Administration (21 CFR Parts 210, 211)
- **MHRA** — UK Medicines and Healthcare products Regulatory Agency
- **EDQM** — European Directorate for the Quality of Medicines
- **Health Canada** — Canadian regulatory authority
- **TGA** — Therapeutic Goods Administration (Australia)
- **PMDA** — Pharmaceuticals and Medical Devices Agency (Japan)
- **ANVISA** — Brazilian Health Regulatory Agency
- **WHO-GMP** — World Health Organization Good Manufacturing Practice
