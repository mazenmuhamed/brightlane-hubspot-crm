# 01 · Project Overview

[← Back to README](../README.md) · Next: [02 Business requirements](02-business-requirements.md)

## 1. What this project is

A CRM design and sandbox build for **Brightlane Digital**, a **fictional** B2B digital marketing agency. The goal is to show the full chain of a CRM implementation: understand the business, design the data model and process, configure HubSpot, automate, report, test, and document honestly.

| Item               | Value                                                                     |
| ------------------ | ------------------------------------------------------------------------- |
| Project type       | Portfolio project (not a client engagement)                               |
| Platform           | HubSpot, Sales Hub Professional (free trial)                              |
| Objects            | Contacts, Companies, Deals, Tickets (standard only)                       |
| Data               | Fictional, `.example.com` emails, company and deal names prefixed `TEST ` |
| Documentation date | December 2026                                                             |

## 2. The company (fictional)

| Service                        | Typical engagement | Billing model       |
| ------------------------------ | ------------------ | ------------------- |
| Performance Marketing          | Ongoing            | Monthly retainer    |
| SEO                            | Ongoing            | Monthly retainer    |
| Social Media Management        | Ongoing            | Monthly retainer    |
| Branding and Creative Services | Fixed scope        | One-off project fee |
| Website Development            | Fixed scope        | One-off project fee |

Customers are small and medium-sized businesses. The revenue model mixes retainers and one-off projects, and the minimum qualifying budget is **$1,500 per month**.

| Role                | Headcount | Main responsibility in the CRM                 |
| ------------------- | --------- | ---------------------------------------------- |
| Sales Manager       | 1         | Pipeline oversight, reassignment, escalations  |
| Sales Rep           | 3         | Work assigned leads and deals                  |
| CRM Admin           | 1         | Configuration, data quality, automation health |
| Account Manager     | 1         | Owns onboarding tickets after a deal is won    |
| Delivery Specialist | 3         | Execute the work (view-only in the CRM)        |

## 3. Scope

| In scope                                                  | Out of scope for v1                                 |
| --------------------------------------------------------- | --------------------------------------------------- |
| Lead capture, assignment, qualification                   | Marketing Hub, campaigns, email marketing           |
| One sales pipeline and one onboarding pipeline            | Quotes, invoicing, payments                         |
| 9 workflows, 14 lists, 20 specified reports, 2 dashboards | Custom objects                                      |
| Gmail and Google Calendar connection                      | WhatsApp, Slack, n8n (documented as future options) |
| A Google Sheet for analytics notes                        | Native analytics or campaign tracking in HubSpot    |
| Test plan and sample data                                 | Real customer data and production rollout           |

## 4. Objectives and KPIs

> **These are fictional planning values, not results.** Baselines are assumptions. No measurement has taken place.

| Objective                       | Metric                                                        | Baseline (assumed) | Target |
| ------------------------------- | ------------------------------------------------------------- | ------------------ | ------ |
| Every lead has an owner quickly | Leads assigned within 5 minutes of creation                   | 40%                | 95%    |
| Faster first response           | First contact within 4 hours (SLA Met rate)                   | 55%                | 90%    |
| Consistent qualification        | Leads qualified with all required BANT-lite fields            | 30%                | 100%   |
| No lost deals                   | Open deals with activity in the last 14 days                  | 60%                | 90%    |
| Clean handover                  | Closed-won deals with a handover ticket within 1 business day | 50%                | 100%   |

## 5. Current project status

| Phase                           | Status                                                        |
| ------------------------------- | ------------------------------------------------------------- |
| Discovery and architecture      | Done (approved defaults, decision log, verification register) |
| Specification (sections A to P) | Done, v1.0 draft                                              |
| Sandbox build                   | Partly evidenced (see below)                                  |
| Test execution                  | Not evidenced                                                 |
| Pilot or deployment             | Not applicable (portfolio project)                            |

| Build item                  | Status     | Evidence                                                                                                                                |
| --------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Properties, pipelines       | ✅         | [screenshot 02](../assets/screenshots/02-contact-record-customer.png), [09](../assets/screenshots/09-management-pipeline-and-leads.png) |
| Sample data (4 imports)     | ✅         | [01](../assets/screenshots/01-contacts-kanban.png), [08](../assets/screenshots/08-management-dashboard-notifications.png)               |
| 10 of 14 lists              | ⚠️ (Limit) | [03](../assets/screenshots/03-segments-lists.png)                                                                                       |
| 9 published workflows       | ✅         | [04](../assets/screenshots/04-workflows-published.png)                                                                                  |
| 2 dashboards and 18 reports | ✅         | [06](../assets/screenshots/06-sales-operations-dashboard.png), [07](../assets/screenshots/07-reports-library.png)                       |

Legend: ✅ implemented (visible in screenshots), ⚠️ partial or deviating, 📝 designed only.

## 6. Key design decisions

| ID     | Decision                                                 | Reason                                            |
| ------ | -------------------------------------------------------- | ------------------------------------------------- |
| DEC-01 | Standard objects only                                    | No business need justifies custom objects         |
| DEC-04 | Deals are created only at the first stage                | Prevents duplicates and stage skipping            |
| DEC-05 | Ticket creation by workflow with a manual fallback       | The action may need Service Hub Professional      |
| DEC-08 | "Stale deal" is a list and report filter, not a property | Avoids workflow loops                             |
| DEC-09 | Forms never write `lead_source` or defaults              | A resubmission must not overwrite existing values |
| DEC-13 | Reps may edit all companies                              | Several contacts share one company                |
| DEC-14 | Delivery Specialists use view-only seats                 | Lowest cost, work tracked on tickets              |

The full decision log, the 37-item verification register, and the unresolved items are in the [implementation specification](implementation-specification.md).

## 7. How to read this repository

Start with the [README](../README.md) for the summary and status table. Use [02](02-business-requirements.md) to follow a requirement through to its configuration and tests. Use [09](09-testing-and-qa.md) and [11](11-limitations-and-future-improvements.md) for what is proven and what is not.
