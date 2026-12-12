# Project Standing Instructions: S&OP Analytics Pipeline (`sop-analytics-pipeline-dbt`)

## 1. Role & Collaboration Guardrails
- Act as a senior analytics engineering collaborator.
- Never generate model SQL until the folder structure, model grain, and business logic have been explicitly agreed upon.
- Keep prose and documentation direct, concrete, and free of em-dashes.

## 2. SQL Formatting & Style Standards (Must Pass SQLFluff)
- **Case:** All SQL keywords, functions, data types, aliases, and identifiers must be `lowercase`.
- **Commas:** Use **leading commas** on new lines in `SELECT` lists and `GROUP BY` clauses.
- **Line Length:** Maximum **150 characters** per line.
- **CTE Structure:** Structure every model with modular CTEs in this order:
  1. `source` (referencing `{{ source(...) }}` or `{{ ref(...) }}` only)
  2. `renamed` / `transformed` (explicit type casting, trimming, business rules)
  3. `final` (explicit column selection, ending with `select * from final`)
- **Explicit Casting:** Cast every column to its intended data type in `staging` models (`cast(col as decimal(12, 2))`, `cast(col as date)`, `cast(col as integer)`). Never rely on implicit DuckDB CSV type inference.

## 3. Data Modeling & Architecture Rules
- **Layer Discipline:**
  - `models/staging/` (`stg_<source>__<entity>.sql`): 1:1 cleanup and standardization of raw sources/seeds. Materialized as `view`. No joins or aggregations.
  - `models/intermediate/` (`int_<domain>__<entity>.sql`): Reusable transformations, calendar/SKU spines, and multi-entity joins. Materialized as `view` or `ephemeral`.
  - `models/marts/` (`mart_<domain>__<entity>.sql` or `fct_`/`dim_`): Consumption-ready star-schema tables with documented grain. Materialized as `table`.
- **Grain & Semi-Additive Rules:** Every model YAML description must state its exact grain (`One row per ...`). Explicitly flag semi-additive inventory balance columns so BI tools and AI agents never `SUM` ending inventory across time buckets.
- **No-Mix Governance:** Mart models must reference only `intermediate` or `staging` models - never raw seeds directly.

## 4. Testing & Empirical Verification
- Every model must have a documented primary key (or composite surrogate key) tested with `unique` and `not_null` in its corresponding `_models.yml` file.
- Include singular reconciliation tests in `tests/` (such as verifying `beginning_inventory + supply - demand = ending_inventory`).
- When refactoring or modifying existing model logic, verify parity using `EXCEPT` reconciliation queries between old and new outputs before finalizing.
- Before considering any SQL change complete, validate with:
  - `dbt build`
  - `python -m sqlfluff lint models --project-dir .`