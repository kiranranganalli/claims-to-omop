# claims-to-omop

Moving healthcare claims data (X12 EDI 837/835/834) into the OMOP Common Data Model, CDM v5.4.

## Why
Academic medical centres and research networks (OHDSI) run OMOP. Claims arrive as X12 EDI.
This repo documents and implements that move.

## Status
- [x] Field mapping: 837/835 -> `cost`
- [ ] Field mapping: 834 -> `payer_plan_period`
- [x] DDL: create OMOP tables in Postgres (39 tables, `cdm` schema)
- [ ] ETL: Synthea synthetic claims -> OMOP
- [ ] Data quality: DataQualityDashboard run clean

## Docs
- [837/835 -> cost](docs/01-cost-mapping.md)

## Setup

Postgres 16 or 17.

```bash
git clone https://github.com/OHDSI/CommonDataModel.git
createdb omop
psql -d omop -c "CREATE SCHEMA cdm;"
sed 's/@cdmDatabaseSchema/cdm/g' \
  CommonDataModel/inst/ddl/5.4/postgresql/OMOPCDM_postgresql_5.4_ddl.sql \
  > sql/01_omop_ddl_postgres.sql
psql -d omop -f sql/01_omop_ddl_postgres.sql
```

Expect 39 tables in the `cdm` schema. Primary keys, indices and constraints come
after the data loads, not before.

## Setup

Postgres 16 or 17.

```bash
git clone https://github.com/OHDSI/CommonDataModel.git
createdb omop
psql -d omop -c "CREATE SCHEMA cdm;"
sed 's/@cdmDatabaseSchema/cdm/g' \
  CommonDataModel/inst/ddl/5.4/postgresql/OMOPCDM_postgresql_5.4_ddl.sql \
  > sql/01_omop_ddl_postgres.sql
psql -d omop -f sql/01_omop_ddl_postgres.sql
```

Expect 39 tables in the `cdm` schema. Primary keys, indices and constraints come
after the data loads, not before.
