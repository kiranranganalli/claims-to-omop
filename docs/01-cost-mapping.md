# 837/835 -> OMOP `cost` (CDM v5.4)

Scope: claim-level money fields.

| OMOP field | Source | Segment |
|---|---|---|
| cost_id | generated surrogate key | - |
| cost_event_id | visit_occurrence_id | - |
| cost_domain_id | 'Visit' | - |
| cost_type_concept_id | TODO look up in Athena | - |
| currency_concept_id | TODO look up in Athena (USD) | - |
| total_charge | Total claim charge amount | 837 CLM02 |
| total_paid | Total claim payment amount | 835 CLP04 |
| paid_by_patient | Patient responsibility amount | 835 CLP05 |
| paid_patient_deductible | Adjustment, group PR, reason 1 | 835 CAS |
| paid_patient_coinsurance | Adjustment, group PR, reason 2 | 835 CAS |
| paid_patient_copay | Adjustment, group PR, reason 3 | 835 CAS |
| amount_allowed | Allowed amount | 835 AMT B6 |
| drg_source_value | DRG code | 837 HI |
| revenue_code_source_value | Revenue code | 837 SV201 |

## Notes
- 837 is the submitted claim. 835 is the payment. Charges come from the 837, payments from the 835.
- They join on claim number: 837 CLM01 = 835 CLP01.
- `total_paid` is calculated: paid_by_payer + paid_by_patient + paid_by_primary.
- Concept IDs are not guessed in this repo. Every one gets looked up at athena.ohdsi.org.
