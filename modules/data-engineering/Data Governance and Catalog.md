---
title: "Data Governance and Catalog"
slug: "data-governance-catalog"
tags: "DATA-GOVERNANCE,DATA-CATALOG,DATA-LINEAGE,GDPR,ROW-LEVEL-SECURITY,DATA-MASKING"
description: "Learn practical data governance - catalogs, lineage, access control, masking, and GDPR right-to-erasure - built on top of reliable pipelines."
primaryKeyword: "data governance for data engineers"
---

## An Advanced Competency, Not a Gate You Must Pass First

Before anything else in this module: you do not need to master data governance to be a working data engineer. If you have built reliable pipelines, modeled data well, and validated data quality, you are already doing the job. Governance is the layer that gets built on top of that reliability, once it exists - it is not a prerequisite for calling yourself competent.

That distinction matters because governance content can otherwise feel intimidating and bureaucratic to a learner who is still building their first few pipelines. This module is here because a strong data engineer eventually needs it, not because you needed it yesterday.

* A new engineer joins a 200-person company and needs to find the "source of truth" orders table. There are eleven tables with "orders" in the name across three warehouses. Nobody remembers which one is authoritative anymore. That confusion, multiplied across every table in the company, is the exact problem governance exists to prevent.
* Governance is fundamentally about four questions asked of every dataset - who owns this, who can see it, how long do we keep it, and where did it come from. Every technique in this module is really just infrastructure for answering those four questions at scale.
* Data engineers are not usually the sole owners of governance policy - decisions about what counts as sensitive, how long something must legally be kept, and who is allowed to see what are typically shared across data engineering, security, privacy, legal, and the individual data owners. What a data engineer is responsible for is *implementing* those requirements correctly in the systems they build - the catalog entries, the access policies, the masking, the deletion pipelines.

> 📌 **Remember:** governance done well is nearly invisible - a new engineer finds the right table in thirty seconds, a customer's deletion request completes cleanly, an auditor's question gets answered from documentation instead of a scramble through Slack history. Governance done badly is invisible too, until the day it very much is not.

## Data Classification - Know What You Are Protecting Before You Protect It

Before any access policy, mask, or retention rule can be applied, you first need to know what kind of data a table actually contains. **Data classification** is the practice of labeling every dataset by sensitivity, so governance decisions can be made consistently instead of case by case.

| Classification | Example |
|:---|:---|
| Public | A public product catalog page |
| Internal | Internal operational metrics, not customer-identifying |
| Confidential | Revenue figures, business strategy data |
| Sensitive / PII | Email, phone number, PAN, bank account details |

> **Note:** classification is the first link in a chain, not an isolated checkbox. Once a table is classified `Sensitive / PII`, that single label is what should automatically trigger the rest of this module's practices - it gets an access policy, it gets masked in dev environments, it gets a defined retention period, and it becomes a target for right-to-erasure pipelines. Nothing else in this module can be applied consistently at scale until classification happens first.

You will see `PII: yes` or `PII: none` tags throughout the rest of this module - that tag *is* data classification in its simplest form, applied at the table level.

## Data Catalog - The Searchable Inventory of What You Have

A **data catalog** is a searchable inventory of every data asset in a company - every table, its owner, a description of what it contains, and where to find it. Think of it as the difference between a library with a working card catalog and a library where every book is shelved randomly and you find things only by asking around.

```text
Data Catalog Entry Example
---------------------------
Table:        fct_daily_orders
Owner:        data-platform-team@company.com
Description:  One row per restaurant per day. Grain: restaurant_id + order_date.
              Delivered orders only. Refreshed daily at 6 AM IST by Airflow DAG
              'daily_orders_mart'.
Tags:         PII: none | Domain: orders | Tier: gold
Last Updated: 2026-08-15 06:04 IST
Downstream:   3 dashboards, 1 ML feature pipeline
```

> **Note:** the single most valuable field in that example is not the description - it is the owner. A table without a clearly documented owner is a table nobody will confidently update, deprecate, or trust six months from now, when everyone who remembers building it has moved teams.

### Catalog approaches - documentation-first, dedicated platforms, or platform-native (Awareness Level)

* **Documentation-first** - consistent table and column descriptions inside dbt's own documentation, published with `dbt docs generate`. Zero additional infrastructure, and genuinely enough for most small-to-mid-size teams.
* **Dedicated catalog platforms** - open-source options like **Apache Atlas** and **DataHub**, or managed commercial platforms like **Collibra** and **Alation**. More setup and, for the commercial options, real licensing cost, but built specifically for search, discovery, and governance workflows at scale.
* **Platform-native governance** - many modern warehouses and lakehouse platforms now ship catalog, tagging, and access-control features directly built in, which can cover a meaningful chunk of this module's needs without adopting a separate tool at all. Check what your specific warehouse or lakehouse platform already offers before assuming a standalone catalog tool is required.

> 📌 **Engineering Decision:** for a small-to-mid-size data team just starting to formalise governance, documentation-first is genuinely the right starting point - it costs nothing extra and covers most of what a catalog needs to deliver early on. Reach for a dedicated catalog platform, or lean harder on your warehouse's native governance features, once the number of tables, teams, and warehouses has grown past what dbt docs alone can keep organized and discoverable - usually well into "large, multi-team organization" territory, not on day one. There is no single universal path here; the right choice depends on what your existing stack already gives you for free.

> 💡 **Practice:** pick three tables from any pipeline project you have already built in this roadmap and write a catalog entry for each, following the format above - owner, description with explicit grain, tags, and known downstream consumers.

## Data Lineage - Tracing Where Data Came From

**Data lineage** is the traceable path a piece of data takes from its original source, through every transformation, to wherever it finally lands. When a number on a dashboard looks wrong, lineage is what lets you walk backward and find exactly which upstream table, transformation, or pipeline run introduced the problem.

    orders (Postgres)
        |
        v
    raw_orders (S3, Bronze)
        |
        v
    stg_orders (dbt staging model)
        |
        v
    fct_daily_orders (dbt mart model)
        |
        v
    Revenue Dashboard (BI tool)

> **Note:** this kind of lineage - showing how tables and models depend on one another - is called **dataset-level lineage**, and it is what the diagram above demonstrates. **Column-level lineage** goes a level deeper, tracing an individual field through every transformation it passed through - for example, showing that a `revenue_usd` column was calculated from `amount` and `exchange_rate` specifically. Not every tool can infer column-level lineage automatically, so it is worth knowing the two are different claims, even though dataset-level lineage is usually the one you get for free.

> **Note:** within your dbt project, `ref()` and `source()` build this dependency graph automatically, and `dbt docs generate` turns it into a browsable graph - that gives you strong lineage for anything dbt manages. End-to-end lineage across your *entire* stack - a SaaS application, through Kafka, through a custom Python ingestion script, into S3, through Spark, and only then into dbt - is a bigger claim, and it typically requires additional integrations or a broader metadata platform to connect those non-dbt hops, since dbt has no visibility into what happened before data reached its own sources.

> 🔴 **Common Mistake:** treating lineage as something you will "add later" once a pipeline is working leads to gaps that are painful to reconstruct after the fact - once three engineers have left the team and the original context is gone, tracing an undocumented pipeline's history can take days instead of the seconds a working lineage graph would have taken. Wire up `ref()` and `source()` correctly in dbt from the very first model, and lineage documents itself as you go.

## Role-Based Access Control - Who Can See What

**Role-based access control (RBAC)** grants data access based on a person's role - "analyst," "finance," "data engineer" - rather than granting or revoking permissions for each individual person one at a time. This scales far better than manually managing access for every new hire and every departing employee.

```sql
-- Create a role and grant it access to a specific schema
CREATE ROLE analyst_role;
GRANT USAGE ON SCHEMA analytics TO analyst_role;
GRANT SELECT ON ALL TABLES IN SCHEMA analytics TO analyst_role;

-- Assign a real user to that role - access management stays centralised
GRANT analyst_role TO "priya.sharma@company.com";
```

### Row-level security and column-level access - finer control than a whole table

Sometimes access needs to be more precise than "can see this table" or "cannot see this table." **Row-level security** restricts which *rows* a role can see. **Column-level access** is a related but distinct idea worth separating into three layers:

* **Column-level access control** - can this role query this column at all, enforced natively by the database's own permission system
* **Dynamic data masking** - the role can query the column, but the value returned is transformed or hidden based on who is asking, often a native warehouse feature
* **View-based masking** - a secure view exposes different values per role using conditional logic, which is what the SQL example below demonstrates - it is a valid and common pattern, but it is application/query-level masking, not the same mechanism as your warehouse's native column-level security feature. Which mechanism is actually available depends on your specific platform.

```sql
-- Enable row-level security on the table first - policies do nothing until this runs
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Row-level security example - a regional manager only sees their own city's orders
-- The ", true" argument to current_setting makes this return NULL instead of erroring
-- if the session variable was never set, which fails safely closed rather than crashing open
CREATE POLICY city_manager_policy
ON orders
FOR SELECT
USING (
    city = current_setting('app.current_user_city', true)
);

-- View-based masking - customer service sees masked phone numbers, finance sees real ones
SELECT
    order_id,
    CASE
        WHEN current_role() = 'finance_role' THEN customer_phone
        ELSE CONCAT('XXXXX', RIGHT(customer_phone, 4))
    END AS customer_phone
FROM orders;
```

> ⚠️ **Security:** in production, the application layer must set `app.current_user_city` safely for each session or request, based on who is actually logged in - never let an untrusted client set this value directly, or a user could simply claim any city and bypass the policy entirely.

> 💡 **Practice:** design an access policy table on paper for a Zerodha-style trading platform with three roles - `support_agent`, `compliance_officer`, and `data_engineer` - listing which tables and which specific columns (for example, PAN number, bank account number) each role should and should not be able to see.

## Data Masking, Pseudonymisation, and Anonymisation - Protecting Data in Dev and Test Environments

Production data often ends up copied into a development or staging environment so engineers can test against realistic data - and that is exactly how a customer's real phone number, PAN number, or address ends up sitting unprotected on a junior engineer's laptop. **Data masking** replaces sensitive real values with realistic but fake ones before that data reaches a non-production environment.

```sql
-- Masking customer PII when copying production data into a dev environment
SELECT
    order_id,
    customer_id,
    CONCAT('customer_', customer_id, '@masked.dev') AS email,   -- deterministic fake email
    CONCAT('9', LPAD((customer_id % 900000000)::text, 9, '0')) AS phone,  -- fake but valid-shaped
    amount,
    order_date
FROM orders;
```

> **Note:** notice the masked email and phone are *deterministic* - the same `customer_id` always produces the same fake email. This principle matters more than this one example: deterministic masking is useful whenever the same source value must always map to the same masked value across multiple datasets, so that joins and referential relationships between tables keep working correctly on masked data - a developer testing a join between `orders` and `customers` needs the masked values to still match consistently across both tables, or the test data breaks in ways that have nothing to do with the actual bug being investigated.

> 🔴 **Common Mistake:** treating "masking," "pseudonymisation," and "anonymisation" as interchangeable terms is a common and costly imprecision. **Masking** hides a value from a particular viewer, often reversibly, and is what the dev-environment example above does. **Pseudonymisation** replaces an identifier with a token or hash, but re-identification may still be possible if someone has access to the mapping or enough auxiliary data - a hashed email is still personal data under most privacy frameworks. **Anonymisation** is a stronger standard: the goal is that the person can no longer reasonably be re-identified at all, even by combining the dataset with other available information.

> 📌 **Remember:** avoid putting real production PII into non-production environments whenever you genuinely can. In rough order of preference: synthetic data generated to look statistically realistic is the safest option where it is workable; anonymised data is appropriate for lower-risk analytical use once re-identification is no longer reasonably possible; deterministic masking or pseudonymisation is useful when a team genuinely needs realistic, joinable, production-like relationships preserved for testing; and strict access controls are what you fall back on for the cases where sensitive data cannot be avoided in a given environment at all. "The team is trusted" is not by itself a reason to skip these layers - trust does not prevent an accidental leak, a misconfigured export, or a laptop left in a cab.

Separately, masking a customer's name and email but leaving a unique identifier like PAN number or Aadhaar number untouched still allows the record to be re-identified, since a unique government ID is functionally as identifying as a name - whichever of the three techniques above you are applying, apply it to every field that could uniquely trace back to a person, not just the obviously personal-looking ones.

### Data minimisation and retention policies - deciding how long data lives before deciding how it dies

* **Data minimisation** means only collecting and storing the fields actually needed for a defined business purpose - not pulling every field an API happens to offer just because it is there.
* **Retention policies** define how long data is kept before automatic deletion - raw clickstream logs might be kept 90 days, while financial transaction records might legally require 7 years, and a pipeline's S3 lifecycle policies should reflect exactly these differences per data type, not one blanket setting for everything.

Retention comes before right-to-erasure in this module deliberately - the more disciplined a team is about not keeping data longer than it needs to in the first place, the smaller and simpler the right-to-erasure problem becomes, since there is simply less data scattered across fewer places by the time a deletion request ever arrives.

## GDPR Essentials for Data Engineers - Practical Implementation, Not a Legal Deep Dive

**GDPR (General Data Protection Regulation)** is a European data protection law, but its practical patterns have become the default expectation for any company handling personal data globally, including Indian companies serving international customers. This module covers the implementation patterns a data engineer builds, not the legal interpretation - that is a legal team's job, not yours.

### Right to erasure - deleting a customer's data on request, correctly

When a customer requests deletion, their data typically exists in many places - the source database, Bronze, Silver, and Gold layers in a lakehouse, cached exports, and backups. A right-to-erasure pipeline has to find and remove that customer's data everywhere it legitimately lives.

> 📌 **Remember:** right-to-erasure does not always mean blindly deleting every record everywhere the instant a request arrives. Some records may need to be retained despite a deletion request, because of legal, regulatory, accounting, or fraud-prevention obligations - a completed financial transaction, for example, may be legally required to stay in a ledger for years regardless of a later deletion request. In those cases, the correct engineering implementation is often to delete or anonymise the *personal* fields while retaining the minimum record legally required. Exactly which fields must stay and which must go is a policy decision defined together with legal and privacy teams, not something a data engineer decides alone - your job is to build a pipeline flexible enough to implement whatever that policy turns out to be.

```sql
-- The exact deletion syntax depends on your storage engine.
-- A plain DELETE is the simplest, most universal pattern most engines support:
DELETE FROM gold_customer_orders
WHERE customer_id = 'CUST04471';

-- Delta Lake and similar table formats also support MERGE-based deletes,
-- which are useful when a delete needs to run as part of a larger sync operation:
MERGE INTO gold_customer_orders AS target
USING (SELECT 'CUST04471' AS customer_id) AS source
ON target.customer_id = source.customer_id
WHEN MATCHED THEN DELETE;
```

> **Note:** deletion across a Medallion architecture is not a single operation - it has to run against Bronze, Silver, and Gold in turn, since each layer is a separate physical copy of the data. A right-to-erasure pipeline is usually built as its own small Airflow DAG, triggered by a deletion-request event, that walks through every layer and every known downstream export in sequence. Plain `DELETE` statements work across virtually every relational and warehouse engine; `MERGE`-based deletes are common specifically in Delta Lake and similar lakehouse table formats, and are worth reaching for when a delete is naturally part of a broader synchronisation step rather than a standalone operation.

> 📌 **Engineering Decision:** build right-to-erasure as an explicit, testable pipeline from the first time personal data enters your warehouse - not as a scramble the first time a real deletion request arrives. Retrofitting deletion logic onto years of accumulated Bronze, Silver, Gold, and downstream export tables after the fact is a dramatically bigger job than designing every ingestion pipeline, from day one, to know how to find and remove one customer's data cleanly.

> 💡 **Practice:** for the Medallion architecture lab you built in the Modern Warehousing module, write the deletion statements needed to remove one specific customer's records from your Bronze, Silver, and Gold tables, and confirm with a `SELECT` that no trace of that customer remains in any layer.

## Troubleshooting Scenario - Find and Fix the Governance Gap

A Flipkart-style company runs a right-to-erasure pipeline that successfully deletes a customer from the `gold_customer_orders` table whenever a deletion request comes in. Three months later, a data scientist building a churn model discovers that deleted customer's order history is still fully present in a feature table called `ml_customer_features_v2`.

> 💡 **Practice:** before reading further, think about where the actual gap is. The deletion pipeline works correctly for the table it targets - so what is missing?

The gap: the right-to-erasure pipeline was built to delete from the three Medallion layers, but nobody updated it when the ML team built a new downstream feature table that also stores customer order history. Lineage was never tracked for that new table, so the governance pipeline has no way of knowing it exists, let alone that it needs to be included.

```sql
-- The fix has two parts - a technical one and a process one

-- 1. Technical: add the new table to the erasure pipeline's target list
DELETE FROM ml_customer_features_v2
WHERE customer_id = 'CUST04471';
```

> **Note:** the real fix is not only the extra `DELETE` statement above - it is a process one. Any new table that stores personal data needs to be registered in the data catalog with a `PII: yes` tag and connected to lineage, so the right-to-erasure pipeline's target list can be generated automatically from the catalog instead of hardcoded and manually maintained. This is exactly why the catalog and lineage sections earlier in this module are not optional busywork - they are what makes governance actually maintainable as a company's tables multiply.
>
> In a real system, a bare `PII: yes` tag is usually not quite enough on its own - the governance metadata also needs to describe *how* the subject is identified in that specific table (which column holds the customer ID), and *what action* applies when an erasure request arrives for it (delete outright, or anonymise and retain, per the retention discussion above). The catalog entry is the trigger; a fuller metadata model is what tells the automated pipeline exactly what to do once triggered.

## Data Mesh Governance - A Forward Pointer

**Federated governance** is the data mesh approach to this whole module's problem, at a much larger organizational scale - instead of one central team enforcing catalog entries, access policies, and retention rules everywhere, each business domain owns governance for its own data products, within company-wide standards agreed on collectively. This is covered in full in the Specialisation step later in this roadmap; for now, it is enough to recognise that everything in this module - catalog entries, lineage, RBAC, masking - are exactly the practices a federated governance model still relies on, just with ownership spread across more teams instead of concentrated in one.

## The Governance Loop - One Diagram to Remember

Every technique in this module fits into one repeating cycle. New data enters the company, and this loop is what keeps it trustworthy for as long as it exists:

    ┌───────────────────────┐
    │  Classify the data    │   <- Public / Internal / Confidential / PII
    └───────────┬───────────┘
                v
    ┌───────────────────────┐
    │  Assign an owner      │   <- catalog entry, named accountability
    └───────────┬───────────┘
                v
    ┌───────────────────────┐
    │  Catalog + lineage    │   <- discoverable, traceable back to source
    └───────────┬───────────┘
                v
    ┌───────────────────────┐
    │  Control access       │   <- RBAC, row-level, column-level
    └───────────┬───────────┘
                v
    ┌───────────────────────┐
    │  Mask sensitive data  │   <- dev/test environments stay safe
    └───────────┬───────────┘
                v
    ┌───────────────────────┐
    │  Apply retention      │   <- do not keep it longer than needed
    └───────────┬───────────┘
                v
    ┌───────────────────────┐
    │  Delete or anonymise  │   <- apply erasure policy across every eligible copy
    └───────────────────────┘

> 📌 **Remember:** if you can only remember one thing from this module, remember this loop. Every governance question you will ever be asked - "is this table safe to give an intern access to," "can we delete this customer," "why does nobody know what this column means" - is really a question about which step in this loop was skipped.

## Hands-On Lab

1. Build a data catalog entry, in the format shown earlier in this module, for every table produced in your Required Project 1 (the end-to-end batch pipeline) - include owner, description with explicit grain, PII tags, and known downstream consumers.

```bash
## Store catalog entries as YAML files alongside your dbt project for version control
mkdir -p catalog
cat > catalog/fct_daily_orders.yml << 'EOF'
table: fct_daily_orders
owner: your-email@company.com
description: "One row per restaurant per day, delivered orders only."
grain: restaurant_id + order_date
classification: internal
pii: none
tier: gold
EOF
```
Expected output: a `catalog/` folder with one YAML file per table in your project.

2. Add `dbt docs` descriptions to every model and column in your Required Project 1 dbt project, run `dbt docs generate` and `dbt docs serve`, and confirm the lineage graph correctly shows the path from your raw source table through staging and intermediate models to the final mart.

```bash
dbt docs generate
dbt docs serve --port 8080
```
Expected output:
```text
Building catalog
Catalog written to ./target/catalog.json
Serving docs at 0.0.0.0:8080
```

3. Design and implement row-level security in PostgreSQL for a `support_tickets` table, so that a `regional_support_role` can only see tickets from their assigned city, while an `admin_role` can see every ticket. Verify by querying as each role and confirming the row counts differ correctly.

```bash
psql -d support_sample -c "SET ROLE regional_support_role; SELECT COUNT(*) FROM support_tickets;"
psql -d support_sample -c "SET ROLE admin_role; SELECT COUNT(*) FROM support_tickets;"
```
Expected output:
```text
 count
-------
   142        -- regional_support_role sees only their city's tickets

 count
-------
  3891        -- admin_role sees every ticket
```

4. Write a complete right-to-erasure pipeline as a Python script or Airflow DAG - given a `customer_id`, it should delete that customer's records from Bronze, Silver, and Gold tables in a Medallion architecture (reuse the lakehouse tables from the Modern Warehousing module), log every table it touched with a row count, and confirm with a final validation query that no trace of the customer remains anywhere. For this lab, assume no legal retention exceptions apply to any of the sample data - a real erasure pipeline would first check for exactly those exceptions before deleting, as covered earlier in this module.

```bash
python right_to_erasure.py --customer-id CUST04471
```
Expected output:
```text
2026-08-15 14:02:01 - INFO - Deleting CUST04471 from bronze_orders - 47 rows removed
2026-08-15 14:02:02 - INFO - Deleting CUST04471 from silver_orders - 47 rows removed
2026-08-15 14:02:02 - INFO - Deleting CUST04471 from gold_customer_orders - 1 row removed
2026-08-15 14:02:03 - INFO - Validation passed - 0 rows remain for CUST04471 across all layers
```

## Quick Reference

| Task | Tool / Pattern |
|:---|:---|
| Label a dataset's sensitivity | Data classification (Public/Internal/Confidential/PII) |
| Document a table's owner and purpose | Catalog entry (dbt docs, dedicated tool, or platform-native) |
| Trace where a column's value came from | Lineage graph (`ref()` chain in dbt) |
| Restrict table/schema access by role | `CREATE ROLE` + `GRANT` |
| Restrict specific rows within a table | Row-level security policy |
| Restrict or transform specific columns | Column-level access, dynamic masking, or a view-based `CASE WHEN` |
| Hide a value reversibly for a viewer | Masking |
| Replace an identifier, may still be re-identifiable | Pseudonymisation |
| Make re-identification no longer reasonably possible | Anonymisation |
| Delete a customer from a table | `DELETE FROM table WHERE customer_id = ...` |
| Delete as part of a sync/upsert flow (e.g. Delta Lake) | `MERGE ... WHEN MATCHED THEN DELETE` |
| Limit how long data is kept | S3/warehouse lifecycle and retention policy |

## Common Mistakes

Treating a data catalog as a one-time documentation project instead of a living practice means it is accurate on launch day and quietly wrong within a few months, once tables change and nobody updates the entries - catalog maintenance has to be part of the definition of "done" for shipping any new table, not a separate cleanup task.

Masking obviously personal fields like name and email while leaving a unique identifier such as PAN number or Aadhaar number untouched still allows re-identification, since any sufficiently unique value is functionally identifying on its own - mask every field that could uniquely trace back to a person, not just the ones that look personal at a glance.

Building right-to-erasure logic against only the tables you remember exist, instead of generating the target list from the data catalog's PII tags, means new tables silently fall outside the deletion pipeline's reach the moment anyone builds one without updating the erasure script by hand - drive erasure targets from catalog metadata, not a hardcoded list.

Granting broad access "temporarily" to unblock someone quickly and never revisiting it is one of the most common ways access control quietly erodes over time - a role-based system only stays trustworthy if role membership is reviewed periodically, not just granted and forgotten.

Applying one blanket retention period to every table regardless of what it contains either deletes financial records that are legally required to be kept for years, or keeps low-value logs far longer than needed and paying for the storage - retention policy should be set per data type based on its actual legal and business requirements, not copy-pasted across every table.

