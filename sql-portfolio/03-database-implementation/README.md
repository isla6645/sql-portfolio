# 03 — ClassSchedule: Database Implementation & ETL Pipeline

A T-SQL implementation of a university class scheduling database. **Group project** for CSCI 331 at CUNY Queens College; I served on the 3-person **Implementation Team** alongside Alexander Bulatao and Htoo Kaung Lynn.

The Design Team (Devak Mehta, Renzo Salazar Cueva, Bryan Sanchez) produced the ERD and table specifications; the Implementation Team translated those into the working T-SQL codebase below.

## What the database does

The system takes a raw semester course offerings file (a single denormalized table with columns like *Semester, Section, Course, Day, Time, Instructor, Location, Enrollment*) and decomposes it into a normalized relational schema with 14 tables across 7 schemas, then loads the data through a series of stored procedures.

## Schema overview

**7 schemas** organize the database by domain:

- `Uploadfile` — staging table for raw input
- `CollegeCatalog` — courses, departments, semesters
- `Faculty` — instructors and instructor-department mappings
- `Campus` — classrooms, locations, mode of instruction
- `ClassSession` — class meetings, schedules, day/time
- `DbSecurity` — user authorization tracking
- `Process` — workflow tracking and ETL procedures

**14 tables**, **25 foreign key relationships**, **50 constraints** (PK, FK, default, check).

## ETL pipeline

The `Process` schema implements a stored-procedure-driven workflow:

1. `usp_DropForeignKeys` — temporarily disable referential constraints for load
2. `usp_TruncateTables` — clear production tables
3. `usp_LoadSemester`, `usp_LoadDepartment`, `usp_LoadInstructor`, `usp_LoadCourse`, `usp_LoadLocation`, `usp_LoadSchedule`, `usp_LoadModeOfInstruction`, `usp_LoadClassroomLocation`, `usp_LoadInstructorDepartment`, `usp_LoadClass` — load each normalized table from staging
4. `usp_AddForeignKeys` — re-enable constraints after load
5. `usp_TrackWorkFlow` / `usp_ShowWorkflowSteps` — log and inspect each step

A `usp_LoadAllProductionTables` master procedure orchestrates the full pipeline. A table-valued function `tvf_SourceOfferings()` exposes the staging data to downstream procedures.

## Files

| File / Folder | Description |
|---|---|
| `FinalScript.sql` | Full database creation script (1,579 lines): schemas, tables, constraints, stored procedures, functions |
| `design_files/ERD_ClassSchedule.pdf` | Entity-relationship diagram (produced by the Design Team) |
| `design_files/ClassSchule Database - Tables, UDTs - Sheet.pdf` | Table and user-defined type specifications |
| `implementation_files/` | Working files used during implementation |
| `PRESENTATION_ClassSchedule.pptx` | Final project presentation |

## Skills demonstrated

- **T-SQL** (Microsoft SQL Server dialect)
- **DDL:** tables, constraints (PK/FK/CHECK/DEFAULT), schemas, user-defined types
- **DML & ETL:** stored procedures, table-valued functions, staged data loading
- **Foreign-key management:** drop / re-add pattern for bulk loads
- **Tooling:** SQL Server Management Studio (SSMS), Docker (for SQL Server container)

## Running the project

Open `FinalScript.sql` in SSMS and execute. The script creates the database from scratch, builds all tables, constraints, procedures, and functions.
