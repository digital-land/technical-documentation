---
title: Reporting Tasks
---

## Overview

We monitor data quality using a set of Python scripts from the [reporting-task](https://github.com/digital-land/reporting-task) GitHub repository, each of which builds a specific reporting dataset. A script typically pulls data from one or more sources (the platform's APIs, CSV feeds, or parquet files), checks or combines it in some way, and publishes the result as a CSV report.

These scripts run automatically every night as part of the build-digital-land-builder DAG on Airflow, so you shouldn't normally need to run them yourself. This page is a reference for what each script checks, what it outputs, and where to find the resulting report.

The CSV outputs also feed into wider reporting, including the [Planning Data Monitoring PowerBI dashboard](https://app.powerbi.com/links/1-vFwAcgXi?ctid=bf346810-9c7d-43de-a872-24a2ef3995a8&pbi_source=linkShare) and the Digital Planning weeknote.

Scripts are listed alphabetically below.

## Scripts

### check_deleted_entities.py

Identifies entities that have been removed from datasets but were previously expected to be present.

**What it does:**

- Fetches expectations data to identify datasets with deleted entities
- Extracts entity IDs from the expectation details
- Enriches entity data by looking up names and references from parquet files (one file per dataset)
- Merges with organisation information for context
- Outputs a CSV with all required reporting columns

**Output:** [`deleted_entities.csv`](https://files.planning.data.gov.uk/reporting/deleted_entities.csv)

---

### dataset_resource_vs_platform_report.py

Compares entity counts between the Platform and dataset_resource data for ODP datasets to identify potential data duplication.

**What it does:**

- Fetches reporting_historic_endpoints from Datasette (paginated JSON)
- Filters to 5 ODP datasets (article-4-direction-area, conservation-area, listed-building-outline, tree, tree-preservation-zone) and active endpoints, deduplicates on resource
- Fetches dataset_resource.csv for each dataset and merges on (dataset, resource)
- Aggregates entity/entry/line counts per LPA
- Fetches platform dataset CSVs and counts entities per organisation
- Compares platform entity counts against dataset_resource line counts via a ratio

**Outputs:**

- [`dataset_resource_odp_detailed_counts.csv`](https://files.planning.data.gov.uk/reporting/dataset_resource_odp_detailed_counts.csv)
- [`dataset_resource_vs_platform_odp_summary.csv`](https://files.planning.data.gov.uk/reporting/dataset_resource_vs_platform_odp_summary.csv)

---

### distant_geometry_facts.py

Lists geometry facts that are far from their entity's current geometry because of a redirect or lookup on our side, so the config can be fixed. Facts that are far away because of the publisher's own data, such as corrected coordinates or a reused reference, are left out.

**What it does:**

- Downloads each geography dataset's sqlite file in turn, skipping files over 2,500 MB. That currently leaves out flood-risk-zone, listed-building-outline, scheduled-monument, tree and tree-preservation-zone
- Flags a geometry or point fact as distant when its centroid is more than 2 km from the centroid of the entity's current geometry, and more than 10 times the size of that geometry (the square root of its area), so large shapes aren't flagged just because their boundary was redrawn
- Finds the source rows that supplied each distant fact, with the publisher, collection dates and endpoint from the collection's `resource.csv` and `endpoint.csv`
- Works out how each source record reached the entity from the collection's `lookup.csv` and `old-entity.csv`, resolving lookups the same way the pipeline does:
    - `redirect`: the record's lookup points at another entity, which is redirected to this one
    - `lookup-to-another-publishers-entity`: the lookup puts another publisher's record, with a clearly different name, straight onto this entity
- Gives one row per entity and source record, with a `suggested_action` naming the redirect or lookup row to check
- Sorts records that are still being published first, because they come back on every rebuild until the config is fixed

**Output:** [`distant_geometry_facts.csv`](https://files.planning.data.gov.uk/reporting/distant_geometry_facts.csv)

---

### documentation_url_tasks.py

Reports live endpoints that are no longer linked from their documentation page, with guidance that can be forwarded to the LPA.

**What it does:**

- Reads the task table and keeps tasks with a `task_source` of `documentation-url` (raised by the task pipeline in pyspark-jobs, which checks each live endpoint is still linked from its documentation page)
- Spreads each task's details into columns: documentation URLs, redirects, fetch errors, candidate links and any likely replacement URL
- Adds organisation names from the organisation dataset
- Writes guidance for each row, worded so it can be sent to the LPA
- Sorts the most actionable results first: `not-found` (the page no longer links to the endpoint), then `documentation-url-gone` (the page no longer exists), then `unreachable` (the page couldn't be opened)

**Output:** [`documentation_url_tasks.csv`](https://files.planning.data.gov.uk/reporting/documentation_url_tasks.csv)

---

### duplicate_geometry_expectations.py

Extracts and enriches duplicate-geometry entity matches flagged by expectation checks, with organisation and ODP context.

**What it does:**

- Fetches the expectations table and filters to `duplicate_geometry_check` operations
- Parses complete/single geometry matches out of the expectation details
- Enriches each matched entity pair (A/B) with name, dates, geometry and organisation from the relevant dataset's parquet file
- Looks up organisation references via each dataset's pipeline lookup file, and flags whether the two matched entities belong to the same organisation
- Flags whether entity B's organisation is part of the open-digital-planning (ODP) project

**Outputs:**

- [`duplicate_entity_expectation.csv`](https://files.planning.data.gov.uk/reporting/duplicate_entity_expectation.csv) (geometry columns dropped, for reporting)
- [`duplicate_entity_expectation_geographies.csv`](https://files.planning.data.gov.uk/reporting/duplicate_entity_expectation_geographies.csv) (geometry columns retained, for geospatial analysis)

---

### endpoint_dataset_issue_type_summary.py

Exports the full `endpoint_dataset_issue_type_summary` Datasette performance table as-is.

**What it does:**

- Streams the complete `endpoint_dataset_issue_type_summary` table from the performance Datasette database

**Output:** [`endpoint_dataset_issue_type_summary.csv`](https://files.planning.data.gov.uk/reporting/endpoint_dataset_issue_type_summary.csv)

---

### endpoints_missing_doc_urls.py

Reports on endpoints missing a documentation URL, with summary statistics printed to the console.

**What it does:**

- Fetches endpoint/source/organisation metadata via a paginated SQL query against Datasette
- Flags rows where `documentation_url` is blank, and whether the endpoint is active (no `end_date`)
- Prints summary stats to the console: total/percent missing, top affected pipelines, active vs ended counts, most recent missing entry
- Saves all endpoint rows, with the missing-documentation flag, to CSV

**Output:** [`all_endpoints_and_documentation_urls.csv`](https://files.planning.data.gov.uk/reporting/all_endpoints_and_documentation_urls.csv)

---

### entities_conflicting_organisations.py

Flags entities with facts from two or more active LPAs. These usually come from our own config rather than the LPAs' data, such as a source registered to the wrong organisation or a redirect joining two LPAs' entities.

**What it does:**

- Compares active LPAs only (anything with a `local_planning_authority` code, including national parks). Organisations with an `end_date` are ignored, so councils merged by local government reorganisation don't count
- Leaves out counties, combined authorities and the GLA, whose regional registers overlap LPA data by design, and government bodies such as Historic England, whose national data is expected to overlap
- Finds each LPA's files per dataset from `resource_organisation` and `resource_dataset`, for published datasets with two or more LPAs. Files registered to more than one active organisation are left out, because they can't show who supplied a fact
- Queries `fact_resource` for the entities each organisation has facts for. Redirects are already applied there, so entities that were redirected into one another are included
- For each conflicting entity, adds its name, reference and current organisation, each organisation's latest file and whether it's still current, any old entities redirected into it, and a `likely_cause` from the dataset's `lookup.csv`:
    - `redirect from another organisation's entity`
    - `file registered to an organisation with no lookup for this entity`
    - `each organisation has a lookup for this entity`

**Output:** [`entities_conflicting_organisations.csv`](https://files.planning.data.gov.uk/reporting/entities_conflicting_organisations.csv)

---

### flag_endpoints_no_provison.py

Identifies active endpoints that don't correspond to any expected dataset provision.

**What it does:**

- Fetches endpoint, source, organisation, resource and provision tables from Datasette
- Joins endpoints through source/resource to determine the dataset each endpoint supplies
- Compares against the provision table to find endpoint/organisation/dataset combinations with no matching provision
- Splits the missing rows into PDF and non-PDF endpoint URLs, saving both

**Outputs:**

- [`flag_endpoints_no_provision.csv`](https://files.planning.data.gov.uk/reporting/flag_endpoints_no_provision.csv) (all endpoints missing provision)
- [`flag_endpoints_pdf_only.csv`](https://files.planning.data.gov.uk/reporting/flag_endpoints_pdf_only.csv) (PDF-only subset)

---

### flagged_failed_resources.py

Classifies recently failed resource conversions by likely cause and flags candidates for endpoint retirement.

**What it does:**

- Queries the most recent 1000 failed `converted_resource` rows (active resources only) from Datasette
- Joins in endpoint, source and collection metadata
- Classifies each failure by inspecting the endpoint URL and exception text: zipped files, document formats (pdf/doc/xls etc., including a live Content-Type check), auth/token errors, and WFS `ServiceException` errors
- Applies a small manual override list for known PDF endpoints
- Recommends retirement for anything classified as an active document link

**Output:** [`flagged_failed_resources.csv`](https://files.planning.data.gov.uk/reporting/flagged_failed_resources.csv)

---

### generate_odp_conformance_csv.py

Calculates field-level conformance scores for ODP cohort organisations against the dataset specification.

**What it does:**

- Downloads the digital-land specification (`specification.csv`) into `--specification-dir` if not already present locally
- Retrieves expected provisions for ODP cohorts, endpoint/resource field-mapping summaries, and issue counts from Datasette (paginated)
- Filters mapped/unmapped fields and issues down to only those fields defined in the specification for each dataset
- Computes, per organisation/dataset/endpoint/resource: fields supplied, fields matched, and error-free fields (as counts and percentages)
- Filters output rows to ODP Track 1-4 cohorts only

**Output:** [`odp_conformance.csv`](https://files.planning.data.gov.uk/reporting/odp_conformance.csv)

---

### generate_odp_issues_csv.py

Generates a detailed issue-level CSV for ODP spatial and document datasets, joined against expected provisions.

**What it does:**

- Retrieves expected ODP provisions (organisation, cohort, cohort start date)
- Fetches `endpoint_dataset_issue_type_summary`, joined with endpoint status/exception details, paginated, across all ODP spatial and document datasets
- Inner-joins issues to provisions on organisation and cohort

**Output:** [`odp_issue.csv`](https://files.planning.data.gov.uk/reporting/odp_issue.csv)

---

### generate_odp_status_csv.py

Generates an ODP status CSV showing, per organisation and pipeline, whether an expected endpoint exists and its current status.

**What it does:**

- Retrieves expected ODP provisions and all endpoint reporting rows from `reporting_latest_endpoints` (paginated)
- For each provisioned organisation, checks every pipeline under the article-4-direction, conservation-area, listed-building and tree-preservation-order collections
- Emits one row per matching endpoint, or a `No endpoint added` row where none exists

**Output:** [`odp_status.csv`](https://files.planning.data.gov.uk/reporting/odp_status.csv)

---

### generate_plans_issues_csv.py

Generates a detailed issue-level CSV for Plans datasets, joining issue summaries with statutory provision data.

**What it does:**

- Retrieves all organisations with a statutory provision to provide plan datasets (where `specification = "local-plan"`)
- Fetches issue type summaries from `endpoint_dataset_issue_type_summary` for the five plan pipelines (paginated)
- Joins with `endpoint_dataset_summary` on both `endpoint` and `dataset` to retrieve endpoint status metadata
- Merges issues against provisions on `organisation`
- Outputs one row per organisation / pipeline / issue type / field combination

**Output:** [`plan_issue.csv`](https://files.planning.data.gov.uk/reporting/plan_issue.csv)

---

### generate_plans_status_csv.py

Generates a plan status CSV summarising endpoint presence against expected plan dataset provisions for the local-plan collection.

**What it does:**

- Retrieves all organisations with a statutory provision to provide plan datasets (where `specification = "local-plan"`)
- Fetches endpoint status from the `reporting_latest_endpoints` table (paginated)
- Checks five pipelines per organisation: `local-plan`, `minerals-plan`, `plan-timetable`, `supplementary-plan`, `waste-plan`
- Rows with no matching endpoint are marked as `No endpoint added`

**Output:** [`plan_status.csv`](https://files.planning.data.gov.uk/reporting/plan_status.csv)

---

### listed_building_end_date.py

Extracts listed building end dates associated with organisations.

**What it does:**

- Fetches listed-building and listed-building-outline datasets
- Merges them on the listed-building reference field to associate end dates with outlines
- Enriches with organisation names from the organisation dataset
- Outputs a CSV sorted by organisation name

**Output:** [`listed_building_end_date.csv`](https://files.planning.data.gov.uk/reporting/listed_building_end_date.csv) with columns: `reference`, `end-date`, `organisation-entity`, `organisation`

---

### logs_by_week.py

Summarises endpoint request status codes (200 vs failed) by week over the last 6 months.

**What it does:**

- Runs a SQL query against the `log` table in Datasette, grouping request counts by week and status (`200` vs `FAIL`)

**Output:** [`logs_by_week.csv`](https://files.planning.data.gov.uk/reporting/logs_by_week.csv)

---

### measure_odp_mandated_data_quality.py

Generates ODP and mandated dataset quality reporting outputs for provider and dataset coverage, as separate ODP and mandated CSV pairs.

**What it does:**

- Builds quality scores for each provider across ODP datasets and mandated datasets (statutory, or "encouraged" specifically for LPAs - computed live from `provision_rule` rather than hardcoded)
- Determines authoritative sourcing from each dataset's own entity-level `quality` signal (rather than a geospatial join)
- Combines authoritative status with issue severity into a 0-6 quality level (authoritative axis x rung axis), plus criteria pass/fail detail
- Produces an LPA-by-dataset quality summary table for ODP datasets (with `cohort`/`start_date` and a `ready_for_ODP_adoption` flag) and a separate one for mandated datasets (which have no cohort/provision concept)
- Produces a dataset quality criteria detail table by provider, again as separate ODP and mandated tables
- Writes all four reporting tables as CSV files

**Outputs:**

- [`quality_ODP_dataset_scores_by_LPA.csv`](https://files.planning.data.gov.uk/reporting/quality_ODP_dataset_scores_by_LPA.csv)
- [`quality_mandated_dataset_scores_by_LPA.csv`](https://files.planning.data.gov.uk/reporting/quality_mandated_dataset_scores_by_LPA.csv)
- [`quality_ODP_dataset_quality_detail.csv`](https://files.planning.data.gov.uk/reporting/quality_ODP_dataset_quality_detail.csv)
- [`quality_mandated_dataset_quality_detail.csv`](https://files.planning.data.gov.uk/reporting/quality_mandated_dataset_quality_detail.csv)

---

### measure_single_source_data_quality.py

Generates a data quality detail report for "single source" datasets - everything that isn't ODP-scoped or mandated (see measure_odp_mandated_data_quality.py, which covers those with slightly different checks).

**What it does:**

- Determines single-source pipelines as everything in `provision_rule` that isn't ODP or mandated
- Scores each provider's data on the same 0-6 scale (authoritative axis x rung axis) as the ODP/mandated report
- Applies a staleness cap specific to single-source datasets: data older than 365 days can't score above "usable", since these datasets have no alternative source to cross-check freshness against
- Produces a dataset quality criteria detail table by provider
- Writes the detail table as a CSV file

**Output:** [`quality_single_source_dataset_quality_detail.csv`](https://files.planning.data.gov.uk/reporting/quality_single_source_dataset_quality_detail.csv)

---

### monitoring_active_endpoints_ended_orgs.py

Flags active endpoints that belong to organisations which have since ended.

**What it does:**

- Fetches organisations with an `end_date` set (ended organisations)
- Fetches active endpoints (no `endpoint_end_date`) from `reporting_historic_endpoints`
- Merges the two on organisation code to find active endpoints still attached to ended organisations

**Output:** [`ended_orgs_active_endpoints.csv`](https://files.planning.data.gov.uk/reporting/ended_orgs_active_endpoints.csv)

---

### monitoring_entities_ended_orgs.py

Flags entities that belong to organisations which have since ended, across all registered datasets.

**What it does:**

- Discovers all registered dataset slugs, then probes and downloads each dataset's `entity.csv` where available
- Fetches organisations with an `end_date` set (ended organisations)
- Merges entities against ended organisations on `organisation_entity`

**Output:** [`entities_with_ended_orgs.csv`](https://files.planning.data.gov.uk/reporting/entities_with_ended_orgs.csv)

---

### operational_issues.py

Counts operational issues logged per day over the last 6 months.

**What it does:**

- Runs a SQL query against the `operational_issue` table in Datasette, grouping issue counts by entry date

**Output:** [`operational_issues.csv`](https://files.planning.data.gov.uk/reporting/operational_issues.csv)

**Note:** this script doesn't currently run as part of the nightly build, because its Makefile target is disabled until the script is fixed. The published CSV won't be up to date.

---

### plan_timetable_event_date_history.py

Builds an event-date history for every local plan's plan-timetable entities from authoritative data, so users can track slippage (dates moving later) and confirm which plan events have held steady. It also reports how long each plan is taking from Gateway 1 to adoption.

**What it does:**

- Fetches every `event-date` fact from authoritative resources (`fact_resource.priority = 2`, meaning the resource came from the organisation that owns the entity)
- Orders the facts by entry date and resource collection date, then replays them to find each entity's first event-date and every change since, including the direction and number of days moved
- Joins the `notes` and `actual-date` fields from the same line, so each version of the timetable carries its own context
- Includes authoritative entities that have no event-date yet (often optional stages that haven't been scheduled)
- Leaves out plan events owned by MHCLG (`government-organisation:D1342`), which it published on behalf of authorities
- Works out each plan's `plan_type` by looking up its reference in the `local-plan`, `minerals-plan`, `waste-plan` and `supplementary-plan` datasets
- Keeps local plans only. Plans found only in the minerals, waste or supplementary plan datasets, county councils, and a reviewed list of individual plans (such as development plan documents) are left out. Combined plans, core strategies and plans of unknown type are kept
- Adds the reference, organisation, ONS code, plan and plan-event for each entity. Joint planning groups get their members' ONS codes
- Writes the same history in two layouts, plus a plan-level duration report

**Outputs:**

- [`plan_timetable_event_date_history_long.csv`](https://files.planning.data.gov.uk/reporting/plan_timetable_event_date_history_long.csv) (one row for each entity's first recorded event-date, plus one row for each change)
- [`plan_timetable_event_date_history_wide.csv`](https://files.planning.data.gov.uk/reporting/plan_timetable_event_date_history_wide.csv) (one row per entity: the first event-date, then a `REVISION` column for each change)
- [`plan_timetable_plan_duration.csv`](https://files.planning.data.gov.uk/reporting/plan_timetable_plan_duration.csv) (one row per organisation and plan: days from when Gateway 1 actually happened, and from when it was first predicted, to the currently predicted adoption date, and whether each is within 30 months)

---

### runaway_resources.py

Flags endpoints producing an unusually high number of resources, indicating a possible "runaway" pipeline producing excess snapshots.

**What it does:**

- Fetches active endpoints (no `endpoint_end_date`) from `reporting_historic_endpoints`
- Counts resources per endpoint, keeping only endpoints with more than one resource
- Flags endpoints that have: a new resource every day for the last 7 days, more than 20 new resources in the last 30 days, and/or a stale resource end date (over 30 days old)

**Output:** [`runaway_resources.csv`](https://files.planning.data.gov.uk/reporting/runaway_resources.csv)

---

## Adding New Scripts

When creating a new reporting script, please add a brief description to this page in alphabetical order, following the format above. Include:

- What the script does
- Its output(s), linked to the corresponding `https://files.planning.data.gov.uk/reporting/<filename>.csv` address
