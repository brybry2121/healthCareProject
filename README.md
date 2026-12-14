# 🏥 Comprehensive SQL Solutions for Duna Health Care Insurance

![SQL Server](https://img.shields.io/badge/SQL_Server-Database-red)
![T-SQL](https://img.shields.io/badge/T--SQL-Programming-blue)
![SSMS](https://img.shields.io/badge/SSMS-Database_Management-green)
![Data Engineering](https://img.shields.io/badge/Data_Engineering-ETL-orange)
![Tableau](https://img.shields.io/badge/Tableau-Visual_Analytics-blue)
![Healthcare](https://img.shields.io/badge/Industry-Healthcare_Insurance-purple)
![Project Status](https://img.shields.io/badge/Status-Portfolio_Project-brightgreen)

An end-to-end SQL Server and Tableau Public portfolio project demonstrating healthcare insurance database design, schema evolution, business logic automation, analytics, and dashboard reporting.

> **Portfolio note:** This educational project uses sample information and is not a production-ready healthcare system or a claim of regulatory compliance.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives and Requirements](#objectives-and-requirements)
- [Tools and Technologies](#tools-and-technologies)
- [Database Architecture](#database-architecture)
- [Data Model Implementation](#data-model-implementation)
- [Sample Data and Verification](#sample-data-and-verification)
- [Schema Evolution](#schema-evolution)
- [Views and Joins](#views-and-joins)
- [Stored Procedures](#stored-procedures)
- [Triggers and Event Logging](#triggers-and-event-logging)
- [Advanced SQL Analytics](#advanced-sql-analytics)
- [ETL and Reporting Workflow](#etl-and-reporting-workflow)
- [Tableau Worksheets](#tableau-worksheets)
- [Tableau Dashboards](#tableau-dashboards)
- [Challenges and Solutions](#challenges-and-solutions)
- [Getting Started](#getting-started)
- [Key Learning Outcomes](#key-learning-outcomes)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Project Overview

Inspired by **Dunatek Data Intelligence**, this project explores how a relational database can support insurance member management, policy administration, medical claims, healthcare providers, and billing. The work extends from SQL Server design and data verification to a Tableau Public reporting layer.

```text
Business requirements → SQL Server database → Data population and verification
        → Schema changes → Views, procedures and triggers → SQL analytics
        → Reporting view → CSV export → Tableau worksheets and dashboards
```

The project's detailed walkthrough and additional screenshots are available in [index.html](index.html).

## Objectives and Requirements

- Store user demographics and contact information, with unique identifiers, emails, and contact numbers.
- Manage insurance policies with dates, premiums, deductibles, and coverage limits.
- Associate reimbursement claims with users and policies, and track their status.
- Store provider details and link invoices to providers and claims.
- Use keys, constraints, and validation to protect data integrity.
- Evolve the schema while preserving existing records.
- Simplify reporting with views and demonstrate business rules using procedures and triggers.
- Compare SQL analytics techniques and prepare data for Tableau Public.

Security, role-based access, performance, scalability, and integration with external systems are additional design requirements. The examples below do not implement every requirement.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Microsoft SQL Server and T-SQL | Relational storage, database programming, and analytics |
| SQL Server Management Studio (SSMS) | Database development and verification |
| SQL Server Import and Export Wizard | Exporting the reporting dataset |
| CSV | Transferring data to Tableau Public |
| Tableau Public | Worksheets and dashboards |
| GitHub | Project documentation and version control |

## Database Architecture

**Database:** `DunaHealthCareInsurance`

| Entity | Purpose | Key fields |
| --- | --- | --- |
| Users | Member demographics, address, and contact details | `user_id`, name, date of birth, email |
| Insurance policy | Coverage and financial information | `policy_id`, `user_id`, dates, premium, deductible, coverage limit |
| Claim | Reimbursement requests | `claim_id`, `user_id`, `policy_id`, date, amount, status |
| Provider | Hospitals and healthcare providers | `provider_id`, name, address, contact details |
| Invoice | Provider billing linked to claims | `invoice_id`, `provider_id`, `claim_id`, date, total |
| EventLog | Policy-operation logging | identity, operation, table, timestamps |

```text
Users ──< Insurance Policies ──< Claims ──< Invoices >── Providers
  └──────────────────────────────< Claims
```

One user may have multiple policies and claims. A policy may have multiple claims; an invoice references a claim and a provider.

> **Names across project phases:** Initial examples use `Users`, `InsurancePolicy`, `Claim`, and `Provider`. Later reporting examples use `Users`, `InsurancePolicy1`, `Claim2`, and `Provider1`, with `status_Status` for claim status. Check the actual schema before running a query.

## Data Model Implementation

The following is an **initial sample schema**, intended for a new test database:

```sql
CREATE DATABASE DunaHealthCareInsurance;
GO
USE DunaHealthCareInsurance;
GO

CREATE TABLE dbo.Users (
    user_id INT IDENTITY(1,1) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    date_of_birth DATE NOT NULL,
    gender VARCHAR(20) NOT NULL,
    address VARCHAR(255) NOT NULL,
    contact_number VARCHAR(20) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_date DATETIME NOT NULL DEFAULT GETDATE()
);

CREATE TABLE dbo.InsurancePolicy (
    policy_id INT IDENTITY(1,1) PRIMARY KEY,
    policy_number VARCHAR(20) NOT NULL,
    user_id INT NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    premium_amount MONEY NOT NULL,
    deductible_amount MONEY NOT NULL,
    coverage_limit MONEY NOT NULL,
    CONSTRAINT FK_Policy_User FOREIGN KEY (user_id)
        REFERENCES dbo.Users(user_id),
    CONSTRAINT CHK_PolicyDates CHECK (end_date >= start_date),
    CONSTRAINT CHK_Premium CHECK (premium_amount >= 0)
);

CREATE TABLE dbo.Claim (
    claim_id INT IDENTITY(1,1) PRIMARY KEY,
    user_id INT NOT NULL,
    policy_id INT NOT NULL,
    claim_date DATE NOT NULL,
    claim_amount MONEY NOT NULL,
    status VARCHAR(20) NOT NULL,
    CONSTRAINT FK_Claim_User FOREIGN KEY (user_id)
        REFERENCES dbo.Users(user_id),
    CONSTRAINT FK_Claim_Policy FOREIGN KEY (policy_id)
        REFERENCES dbo.InsurancePolicy(policy_id)
);

CREATE TABLE dbo.Provider (
    provider_id INT IDENTITY(1,1) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    address VARCHAR(255) NOT NULL,
    contact_number VARCHAR(20) NOT NULL,
    email VARCHAR(100) NOT NULL
);

CREATE TABLE dbo.Invoice (
    invoice_id INT IDENTITY(1,1) PRIMARY KEY,
    provider_id INT NOT NULL,
    claim_id INT NOT NULL,
    invoice_date DATE NOT NULL,
    total_amount MONEY NOT NULL,
    CONSTRAINT FK_Invoice_Provider FOREIGN KEY (provider_id)
        REFERENCES dbo.Provider(provider_id),
    CONSTRAINT FK_Invoice_Claim FOREIGN KEY (claim_id)
        REFERENCES dbo.Claim(claim_id)
);
```

This baseline does not enforce every requirement. In particular, minimum age and the rule that a claim's user owns its policy require additional implementation and tests.

## Sample Data and Verification

The initial exercise loads five records into each core table: **25 records total**. The following sample assumes a new, empty database with identities starting at `1`.

```sql
INSERT INTO dbo.Users (name, date_of_birth, gender, address, contact_number, email)
VALUES
    ('John Smith', '1980-05-15', 'Male', '123 Main St, City A', '555-123-4567', 'john.smith@email.com'),
    ('Jane Doe', '1975-12-10', 'Female', '456 Elm St, City B', '555-987-6543', 'jane.doe@email.com'),
    ('Michael Lee', '1992-08-22', 'Male', '789 Oak St, City C', '555-789-1234', 'michael.lee@email.com'),
    ('Sarah Adams', '1988-03-27', 'Female', '321 Pine St, City D', '555-456-7890', 'sarah.adams@email.com'),
    ('David Chen', '1995-11-08', 'Male', '987 Cedar St, City E', '555-321-9876', 'david.chen@email.com');

INSERT INTO dbo.InsurancePolicy
    (policy_number, user_id, start_date, end_date, premium_amount, deductible_amount, coverage_limit)
VALUES
    ('POL001', 1, '2023-01-01', '2023-12-31', 1000, 500, 50000),
    ('POL002', 2, '2023-04-01', '2024-03-31', 1200, 600, 60000),
    ('POL003', 3, '2023-02-15', '2024-02-14', 900, 450, 40000),
    ('POL004', 4, '2023-03-01', '2024-02-28', 1500, 750, 75000),
    ('POL005', 5, '2023-06-01', '2024-05-31', 800, 400, 30000);

INSERT INTO dbo.Claim (user_id, policy_id, claim_date, claim_amount, status)
VALUES
    (1, 1, '2023-05-20', 750, 'Approved'),
    (2, 2, '2023-07-10', 900, 'Pending'),
    (3, 3, '2023-06-05', 400, 'Approved'),
    (4, 4, '2023-08-15', 1200, 'Pending'),
    (5, 5, '2023-09-01', 600, 'Approved');

INSERT INTO dbo.Provider (name, address, contact_number, email)
VALUES
    ('City Hospital', '123 Medical Ave, City A', '555-111-2222', 'info@cityhospital.com'),
    ('Central Clinic', '456 Health St, City B', '555-222-3333', 'info@centralclinic.com'),
    ('Care Medical Group', '789 Wellness Blvd, City C', '555-333-4444', 'info@caremedicalgroup.com'),
    ('Global Healthcare', '321 Healing St, City D', '555-444-5555', 'info@globalhealthcare.com'),
    ('Wellness Center', '987 Fitness Ave, City E', '555-555-6666', 'info@wellnesscenter.com');

INSERT INTO dbo.Invoice (provider_id, claim_id, invoice_date, total_amount)
VALUES
    (1, 1, '2023-05-30', 750), (2, 2, '2023-07-15', 900),
    (3, 3, '2023-06-10', 400), (4, 4, '2023-08-20', 1200),
    (5, 5, '2023-09-05', 600);
```

Inspect the records and verify counts:

```sql
SELECT * FROM dbo.Users;
SELECT * FROM dbo.InsurancePolicy;
SELECT * FROM dbo.Claim;
SELECT * FROM dbo.Provider;
SELECT * FROM dbo.Invoice;

SELECT 'Users' AS table_name, COUNT(*) AS total_records FROM dbo.Users
UNION ALL SELECT 'InsurancePolicy', COUNT(*) FROM dbo.InsurancePolicy
UNION ALL SELECT 'Claim', COUNT(*) FROM dbo.Claim
UNION ALL SELECT 'Provider', COUNT(*) FROM dbo.Provider
UNION ALL SELECT 'Invoice', COUNT(*) FROM dbo.Invoice;
```

Each count should be five immediately after loading the initial sample. Also inspect constraint metadata and test invalid inputs: a successful query alone does not establish that all business rules are enforced.

## Schema Evolution

### User address expansion

The revised design separates the original address into `address_line1`, `address_line2`, `city`, `state`, `postal_code`, `country`, and `address_type`. Existing user records are updated rather than deleted.

A safe migration adds the new fields, populates and validates existing records, resolves missing values, applies constraints, and only then removes the old field. The supplied sample has blank postal codes despite the proposed `NOT NULL` requirement; resolve that conflict before enforcing it.

### Claims, identity, and foreign keys

The exercise explores identity reconstruction and rebuilding dependent primary and foreign keys. A referenced parent column needs a primary key or suitable unique constraint, and existing child rows must satisfy the relationship.

**Do not drop and recreate a populated identity column without a tested migration.** New IDs may break invoice-to-claim links; preserve or explicitly map identifiers and dependencies.

### Audit timestamps

The later `Claim2` example adds a `last_updated` column with `GETDATE()` as a default and backfills missing values. A default applies when an insert omits the column; it does **not** update automatically on later changes. Backfilled values record the backfill time, not the original historical event time.

## Views and Joins

Views provide reusable reporting queries. These examples target the **initial schema**.

```sql
CREATE VIEW dbo.vw_user_policy_summary AS
SELECT u.name AS user_name, p.policy_number, p.start_date, p.end_date,
       p.premium_amount, p.deductible_amount, p.coverage_limit
FROM dbo.Users AS u
JOIN dbo.InsurancePolicy AS p ON u.user_id = p.user_id;
GO

CREATE VIEW dbo.vw_claim_invoice_summary AS
SELECT u.name AS user_name, c.claim_id, c.claim_date, c.claim_amount,
       c.status AS claim_status, i.invoice_id, i.invoice_date, i.total_amount
FROM dbo.Users AS u
JOIN dbo.Claim AS c ON u.user_id = c.user_id
LEFT JOIN dbo.Invoice AS i ON c.claim_id = i.claim_id;
GO
```

The `LEFT JOIN` retains claims without invoices. A claim appears more than once if it has multiple invoices.

## Stored Procedures

| Procedure | Demonstrated purpose |
| --- | --- |
| `usp_initiate_claim` | Check user-policy association and coverage, assign a status based on the deductible, and insert a claim |
| `usp_update_policy_status` | Mark a policy expired when its end date has passed; otherwise mark it active |
| `usp_generate_invoice` | Generate an invoice for an approved claim using the claim amount |

Example calls, **after creating procedures compatible with your schema**, are:

```sql
EXEC dbo.usp_initiate_claim @user_id = 1, @policy_id = 1, @claim_amount = 700.00;
EXEC dbo.usp_update_policy_status @policy_id = 1;
EXEC dbo.usp_generate_invoice @claim_id = 1, @provider_id = 1;
```

These calls modify data and are for a test database. The project examples need additional production safeguards: active-policy date validation, payment-due and lapse rules, explicit missing-record errors, duplicate-invoice handling, authorization, transactions, and input validation. The sample policy dates are historical.

## Triggers and Event Logging

An `EventLog` table with an identity key, operation type, table name, and timestamps supports the policy audit exercise. An `AFTER INSERT, UPDATE, DELETE` trigger uses SQL Server's `inserted` and `deleted` tables to classify the operation and write an event.

The demonstrated trigger records an operation at the **statement level**, not a complete per-row change history. It is not by itself an immutable audit trail. The walkthrough includes examples for both `InsurancePolicy` and `InsurancePolicy1`; use the name matching your schema.

## Advanced SQL Analytics

The project compares **table variables**, **common table expressions (CTEs)**, and **derived tables** for claim and policy analysis. The right choice depends on the workload; measure performance rather than assuming it.

### Total claims by user and policy

```sql
-- CTE
WITH ClaimAmountByUserPolicy AS (
    SELECT user_id, policy_id, SUM(claim_amount) AS total_claim_amount
    FROM dbo.Claim
    GROUP BY user_id, policy_id
)
SELECT * FROM ClaimAmountByUserPolicy;

-- Derived table
SELECT *
FROM (
    SELECT user_id, policy_id, SUM(claim_amount) AS total_claim_amount
    FROM dbo.Claim
    GROUP BY user_id, policy_id
) AS ClaimAmountByUserPolicy;

-- Table variable
DECLARE @ClaimAmountByUserPolicy TABLE (
    user_id INT, policy_id INT, total_claim_amount DECIMAL(19,4)
);
INSERT INTO @ClaimAmountByUserPolicy (user_id, policy_id, total_claim_amount)
SELECT user_id, policy_id, SUM(claim_amount)
FROM dbo.Claim
GROUP BY user_id, policy_id;
SELECT * FROM @ClaimAmountByUserPolicy;
```

### Users with multiple policies

```sql
SELECT user_id, COUNT(*) AS policy_count
FROM dbo.InsurancePolicy
GROUP BY user_id
HAVING COUNT(*) > 1
ORDER BY policy_count DESC, user_id;
```

The initial sample has one policy per user, so this returns no rows until additional policies are added.

### Claim totals and coverage

The exercise also compares claim totals with policy coverage limits. Its supplied calculation caps an **aggregated total**, then applies `AVG` to that grouped value. This is not an average individual claim; a true average needs a clearly defined per-claim or per-policy rule.

## ETL and Reporting Workflow

The reporting extension expands the dataset, verifies relationships, prepares a master SQL view, exports a CSV, and imports it into Tableau Public.

| Reporting table | Reported rows | Purpose |
| --- | ---: | --- |
| `Users` | 20 | Member and demographic analysis |
| `InsurancePolicy1` | 27 | Policy and coverage analysis |
| `Claim2` | 21 | Claim and reimbursement analysis |
| `Provider1` | 20 | Provider analysis |
| `Invoice` | 23 | Billing and financial reporting |

Counts describe the reporting dataset and may differ in another environment.

### Tableau master reporting view

This view requires the **later reporting schema**, including `policy_status`, `status_Status`, and the expanded address fields.

```sql
CREATE OR ALTER VIEW dbo.vw_tableau_healthcare_report AS
SELECT
    u.user_id, u.name AS user_name, u.gender, u.city, u.state,
    p.policy_number, p.premium_amount, p.coverage_limit, p.policy_status,
    c.claim_id, c.claim_date, c.claim_amount, c.status_Status AS claim_status,
    pr.name AS provider_name, i.invoice_id, i.total_amount
FROM dbo.Users AS u
LEFT JOIN dbo.InsurancePolicy1 AS p ON u.user_id = p.user_id
LEFT JOIN dbo.Claim2 AS c ON p.policy_id = c.policy_id AND u.user_id = c.user_id
LEFT JOIN dbo.Invoice AS i ON c.claim_id = i.claim_id
LEFT JOIN dbo.Provider1 AS pr ON i.provider_id = pr.provider_id;
GO
```

### SQL Server to Tableau Public via CSV

The installed Tableau Public edition used for this project did not provide the required direct SQL Server connection.

1. In SSMS, right-click the database and select **Tasks → Export Data**.
2. Select **Flat File Destination**, specify a CSV path, and choose to write a query.
3. Use `SELECT * FROM dbo.vw_tableau_healthcare_report;`, validate it, and preview the results.
4. Configure CSV delimiters and column headers, then run the export.
5. In Tableau Public, connect through **Text file**, review field types, and build worksheets.

The CSV is a snapshot; export and reload it when source data changes.

**Reporting accuracy:** Joining policies to multiple claims or invoices can repeat premiums, coverage limits, and claim amounts. Aggregate at the correct entity grain and reconcile dashboard totals with the source tables. Use month-and-year dates for trends across multiple years.

**Privacy:** Never publish real patient, member, or financial information to a public repository or Tableau Public. Use synthetic or appropriately de-identified data and review exports before sharing.

## Tableau Worksheets

| # | Worksheet | Purpose |
| --- | --- | --- |
| 1 | Total Claim Amount by User | Compare claim totals by member |
| 2 | Claim Status Distribution | Compare claims by status |
| 3 | Provider Billing Summary | Compare provider billing totals |
| 4 | Claims Trend Over Time | Review monthly claim activity |
| 5 | Claims by State | Compare claim amounts geographically |
| 6 | Premium Amount by Policy | Compare policy premiums |
| 7 | Coverage Limit by Policy | Compare coverage limits |
| 8 | Invoice Amount by Provider | Compare provider invoice totals |
| 9 | Claim Amount by Gender | Explore aggregate demographic patterns |
| 10 | Policy Status Summary | Compare policy counts by status |

Demographic comparisons are descriptive and should not be interpreted as causal conclusions.

## Tableau Dashboards

### Dashboard 1: Claims and Policy Performance

Combines claim status distribution, provider billing, premiums, and coverage limits for an operational and financial overview.

![Claims and Policy Performance dashboard](images/excel-step0079.png)

### Dashboard 2: Provider and Financial Reporting

Combines claims trends, invoice amounts by provider, and policy status for financial and operational monitoring.

![Provider and Financial Reporting dashboard](images/excel-step0080.png)

### Dashboard 3: Trends and Demographic Analysis

Combines claims trends, claims by state, and claim amounts by gender for temporal, geographic, and demographic analysis.

![Trends and Demographic Analysis dashboard](images/excel-step0081.png)

## Challenges and Solutions

| Challenge | Approach |
| --- | --- |
| Expanding addresses without losing data | Add fields, update existing rows, validate values, then enforce constraints |
| Identity changes blocked by dependencies | Identify keys and use a tested migration that preserves or maps identifiers |
| Missing audit timestamps | Backfill missing values while distinguishing backfill time from historical event time |
| Tableau Public connection limitations | Export the SQL reporting dataset to CSV |
| Inflated totals from one-to-many joins | Aggregate at the appropriate grain and reconcile with source tables |

## Getting Started

**Prerequisites:** SQL Server, SSMS or a compatible SQL client, permission to create a test database, synthetic data, and Tableau Public for the visualization workflow.

1. Run the initial database and table creation examples in [Data Model Implementation](#data-model-implementation).
2. Insert the sample data and run the [verification queries](#sample-data-and-verification).
3. Create the initial-schema views and try the analytics examples.
4. Review the [project walkthrough](index.html) for the later migration, procedures, trigger, and reporting implementation.
5. Apply reviewed migration scripts before using examples that depend on the later schema.
6. Create the reporting view, export the CSV, and import it into Tableau Public.

The repository currently provides the HTML walkthrough and images, rather than a complete versioned SQL migration, stored-procedure package, or Tableau workbook. Review the examples and adapt them to your environment before execution.

## Key Learning Outcomes

- Model healthcare insurance relationships and use DDL, DML, and constraints.
- Plan data-preserving schema changes and manage dependencies.
- Build reporting views and explore procedures, triggers, and audit timestamps.
- Compare table variables, CTEs, and derived tables.
- Transform SQL data into Tableau worksheets and dashboards.
- Recognize the effects of join grain on reporting accuracy.

## Limitations and Future Improvements

- Add complete, versioned schema and migration scripts and standardize object names.
- Implement and test age validation, policy ownership, and active-policy dates for claims.
- Add payment data and payment-due and lapse rules.
- Improve procedure validation, error handling, transactions, and invoice duplicate handling.
- Implement reliable update timestamps and detailed audit history.
- Add automated tests for constraints, procedures, triggers, and reporting totals.
- Evaluate indexing and performance with realistic workloads.
- Implement access controls, encryption, and other security measures appropriate to deployment.
- Explore automated reporting refresh and future Power BI integration.

## Author

**Birhanu Bizuwork** — Data Engineering & ETL Specialist

Open to remote work, freelance opportunities, and project-based collaboration involving SQL development, ETL/SSIS, SSRS, Tableau, Power BI, and related data solutions.

## Acknowledgments

This educational project was inspired by **Dunatek Data Intelligence** and its SQL developer exercises.
