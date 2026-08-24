```json
{
  "title": "Migrating Databases with Database Migration Service",
  "slug": "gcp-database-migration-service",
  "cluster": "gcp",
  "description": "Learn to migrate an existing MySQL or PostgreSQL database into Cloud SQL with minimal downtime using Database Migration Service.",
  "icon": "🏷️",
  "primaryKeyword": "gcp database migration service setup"
}
```

## Migrating Databases with Database Migration Service

### Overview and What You Will Learn
In this lab, you will set up a Database Migration Service job connecting a source database to a new Cloud SQL destination, understand the continuous replication phase that keeps both in sync, and see how the final cutover minimizes actual downtime during the switch.

### Why This Matters in Production
A team plans a weekend-long maintenance window to manually export and import a production database into Cloud SQL, only to discover the export itself takes twelve hours and the application needs to stay fully offline that entire time. Database Migration Service exists specifically to avoid this - it continuously replicates changes from the source database during the migration, so the actual downtime is limited to a brief final cutover rather than the entire transfer duration.

### Core Principles
Database Migration Service handles the full migration lifecycle - initial data transfer, then continuous replication of ongoing changes, then a final cutover - rather than a single one-time export-and-import operation that requires the source to be frozen for the entire duration.

    +------------------------------------------+
    | Source database (on-premises or another    |
    | cloud) - stays online and serving traffic   |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Database Migration Service                   |
    | Initial full data transfer, then continuous  |
    | replication of ongoing changes                |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Cloud SQL destination - stays in sync with   |
    | the source until the final cutover            |
    +------------------------------------------+
                        |
                        v
    +------------------------------------------+
    | Cutover: application traffic switches to     |
    | the new Cloud SQL instance                    |
    +------------------------------------------+

The source database remains fully operational and serving live traffic throughout almost the entire migration - only the final cutover step involves a brief window where writes need to pause momentarily to guarantee no data is lost in the switch.

### Detailed Step-by-Step Practical Lab

1. Create a project and enable the Database Migration API:

```bash
gcloud projects create gcp-dms-lab-2026 --name="Database Migration Lab"
gcloud config set project gcp-dms-lab-2026
gcloud services enable datamigration.googleapis.com sqladmin.googleapis.com
```

2. Create a connection profile representing the source database:

```bash
gcloud database-migration connection-profiles create mysql \
  source-mysql-profile \
  --region=asia-south1 \
  --host=YOUR_SOURCE_DB_IP \
  --port=3306 \
  --username=migration-user \
  --password=YOUR_SOURCE_DB_PASSWORD
```

3. Create the migration job, specifying the source profile and the destination Cloud SQL configuration:

```bash
gcloud database-migration migration-jobs create dms-job-orders-db \
  --region=asia-south1 \
  --type=CONTINUOUS \
  --source=source-mysql-profile \
  --destination-instance=orders-db-migrated \
  --destination-database-version=MYSQL_8_0
```

> **Note:** `--type=CONTINUOUS` specifically enables the ongoing replication behavior - a one-time migration type exists too, but continuous is what makes minimal-downtime migration possible, since it keeps the destination in sync with the source right up until cutover.

4. Start the migration job:

```bash
gcloud database-migration migration-jobs start dms-job-orders-db \
  --region=asia-south1
```

5. Monitor the migration's progress until it reaches the "running" state, indicating continuous replication is actively keeping the destination in sync:

```bash
gcloud database-migration migration-jobs describe dms-job-orders-db \
  --region=asia-south1 \
  --format="value(state,phase)"
```

6. Once ready to cut over, promote the destination - this is the step that briefly pauses writes on the source, confirms full synchronization, then makes the Cloud SQL instance the new primary:

```bash
gcloud database-migration migration-jobs promote dms-job-orders-db \
  --region=asia-south1
```

7. Verify the migration completed successfully and the destination is now standalone:

```bash
gcloud database-migration migration-jobs describe dms-job-orders-db \
  --region=asia-south1 \
  --format="value(state)"
```

8. Clean up:

```bash
gcloud database-migration migration-jobs delete dms-job-orders-db \
  --region=asia-south1 --quiet
gcloud projects delete gcp-dms-lab-2026 --quiet
```

### Production Best Practices & Common Pitfalls

> 🔴 **Common Mistake:** Planning a migration around a single long maintenance window assuming the entire data transfer must happen during that window. Database Migration Service's continuous replication means the actual application downtime can be limited to just the final cutover, often a matter of minutes, not the hours or days a full manual export-import would otherwise require.

> 💡 **Tip:** Test the promoted destination thoroughly against a copy of production traffic or a staging environment before actually promoting the real migration job. Promotion ends the connection to the source, making it a deliberate, one-way action rather than something easily reversed if an issue is discovered afterward.

* **The source database must remain reachable throughout the entire continuous replication phase.** If network connectivity between the source and Database Migration Service is interrupted for an extended period, replication can fall behind or fail, requiring investigation before the migration can safely proceed to cutover.
* **Schema changes on the source during an active migration need care.** A schema change on the source database mid-migration can require a corresponding update on the migration job's configuration - test this specific scenario if the source database is expected to have any schema changes during the migration window.

### Quick Reference & Troubleshooting Commands

| Command | Description |
| :--- | :--- |
| `gcloud database-migration connection-profiles create` | Define a source database connection |
| `gcloud database-migration migration-jobs create` | Create a new migration job |
| `gcloud database-migration migration-jobs start` | Begin the migration and replication process |
| `gcloud database-migration migration-jobs promote` | Cut over to the destination as the new primary |
