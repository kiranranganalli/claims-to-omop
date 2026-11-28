# claims-to-omop

Moving healthcare claims data (X12 EDI 837/835/834) into the OMOP Common Data Model, CDM v5.4.

## Why
Academic medical centres and research networks (OHDSI) run OMOP. Claims arrive as X12 EDI.
This repo documents and implements that move.

## Status
- [x] Field mapping: 837/835 -> `cost`
- [ ] Field mapping: 834 -> `payer_plan_period`
- [ ] DDL: create OMOP tables in Postgres
- [ ] ETL: Synthea synthetic claims -> OMOP
- [ ] Data quality: DataQualityDashboard run clean

## Docs
- [837/835 -> cost](docs/01-cost-mapping.md)
