# 02 — PrestigeCars: Database Design

Normalized relational database design for a luxury car sales business. **Group project** for CSCI 331 at CUNY Queens College; I served on the 3-person **Design Team** alongside Alexander Bulatao and Htoo Kaung Lynn.

The Implementation Team (Devak Mehta, Renzo Salazar Cueva, Bryan Sanchez) took this design and wrote the T-SQL — that code is not in this folder, but is hosted on the team lead's repository at [rnzsalazar/CSCI331_Group5](https://github.com/rnzsalazar/CSCI331_Group5).

## What the Design Team did

Started from a denormalized source database (a flat `Data.*` schema with repeated values, missing constraints, wrong data types, and missing relationships) and produced a fully normalized design.

**Design responsibilities:**

1. **Data audit** — reviewed each source table (`Data.Customer`, `Data.Country`, `Data.Make`, `Data.Model`, `Data.Sales`, `Data.SalesDetails`, `Data.Stock`, `Data.PivotTable`) and identified data type issues, repeated columns, missing NOT NULL constraints, and missing relationships
2. **Schema organization** — proposed splitting tables across business-domain schemas: `HumanResources`, `Sales`, `ProductInformation`, `ReferenceData`, `Process`
3. **Normalization** — identified lookup tables to extract (Country, SalesRegion, Make, Model) and parent-child relationships
4. **Constraint and UDT specification** — defined which columns should be UDTs (e.g., price, name, ISO codes), required NOT NULL, default values, and CHECK constraints
5. **ERD production** — produced the entity-relationship diagram in draw.io/Lucidchart

## Resulting schema

The normalized design organizes the database into 5 schemas:

- **`ReferenceData`** — `Country` (with `CountryISO2`, `CountryISO3`), `SalesRegion`
- **`HumanResources`** — `Customer`, `Staff` (with self-referencing `ManagerId`)
- **`Sales`** — `SalesOrder`, `SalesOrderDetail`
- **`ProductInformation`** — `Vehicle` (with `VIN`, `ModelId`)
- **`Process`** — `WorkflowSteps`

## Files

- `Project 3 ERD.pdf` — final entity-relationship diagram showing tables, columns, primary keys, foreign keys, and relationships
- `ERD Reference Data.pdf` — detailed table-by-table reference: column names, data types, UDTs, constraints, and NULL rules
- `PRESENTATION_PROJECT3.pptx` — final project presentation slides

## Skills demonstrated

- **Database design:** identifying normalization opportunities, decomposing denormalized tables, designing lookup tables
- **Schema organization:** dividing a database by business domain
- **ERD modeling:** producing readable entity-relationship diagrams
- **UDT and constraint specification:** identifying which columns belong as user-defined types and what constraints they need
