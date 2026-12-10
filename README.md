# HubSpot CRM for a B2B Digital Marketing Agency

**A lead-to-handover CRM design and sandbox build on HubSpot, with documented workflows, reporting, a test plan, and an honest evidence log.**

![HubSpot](<https://img.shields.io/badge/HubSpot-Sales%20Hub%20Professional%20(trial)-FF7A59?logo=hubspot&logoColor=white>)
![Objects](https://img.shields.io/badge/objects-standard%20only-blue)
![Workflows](https://img.shields.io/badge/workflows-9%20published-2ea44f)
![Status](https://img.shields.io/badge/status-sandbox%20build%20%7C%20testing%20in%20progress-yellow)
![Data](https://img.shields.io/badge/data-fictional-lightgrey)

> **Read this first.** This is a **portfolio project** for a fictional agency (Brightlane Digital). It was built in a HubSpot **Professional free trial** with fictional sample data. It is **not** a client deployment, and no real business results are claimed. Every claim below is tagged by evidence level (see [Status legend](#status-legend)).

**Navigation:** [Overview](#overview) · [Status](#implementation-status) · [Architecture](#architecture) · [Data model](#crm-data-model) · [Automation](#automation) · [Testing](#testing-and-validation) · [Results](#results-and-business-value) · [Screenshots](#screenshots) · [Limitations](#limitations-and-future-improvements) · [Docs](#documentation-navigation)

---

## Overview

Brightlane Digital is a fictional agency that sells five services to small and medium-sized businesses: Performance Marketing, SEO, Social Media Management, Branding and Creative, and Website Development. Its team has nine people: a Sales Manager, three Sales Reps, a CRM Admin, an Account Manager, and three Delivery Specialists.

This project designs the agency's CRM around **one path**: lead capture, assignment, qualification, a single sales pipeline, handover to delivery, and reporting. It uses **standard HubSpot objects only** (Contacts, Companies, Deals, Tickets) and no custom objects.

**Who it serves:** the Sales Manager (pipeline visibility), Sales Reps (what to do next), the CRM Admin (data quality), and the Account Manager (a structured handover after a deal is won).

![Management dashboard](assets/videos/management-dashboard.gif)

## Business challenge

| #   | Problem                              | Root cause                             | CRM component that addresses it                           |
| --- | ------------------------------------ | -------------------------------------- | --------------------------------------------------------- |
| 1   | Leads are scattered across sources   | No single intake path                  | Two forms, WF-01, one `lead_source` property              |
| 2   | Qualification is inconsistent        | No defined criteria                    | BANT-lite properties and WF-03 validation                 |
| 3   | Follow-ups are missed                | No SLA, reminders or visibility        | WF-04, WF-05, WF-06 and lists L-02, L-03                  |
| 4   | Management cannot see the pipeline   | Stages are not standardized            | One pipeline and the Management dashboard                 |
| 5   | Handover to delivery is unstructured | No trigger or required data            | WF-07, an onboarding ticket pipeline, handover properties |
| 6   | Reporting is inconsistent            | Property definitions differ per person | A property dictionary and a report catalog                |

## Solution overview

- **Lead intake:** two website forms feed HubSpot. WF-01 sets default values only when a field is blank.
- **Assignment:** WF-02 rotates leads across the Sales Reps, with the Sales Manager as fallback.
- **Qualification:** a rep sets Lead Status to Qualified. WF-03 checks five hard criteria, then converts the contact to an Opportunity and creates one deal.
- **SLA and follow-up:** WF-04 tracks a 4-hour first-contact SLA. WF-05 and WF-06 create stage tasks and escalate quiet deals.
- **Handover and loss:** WF-07 hands won deals to an onboarding ticket pipeline. WF-08 records why deals were lost and parks the contact for nurture.
- **Data quality:** WF-09 catches records that missed intake, and 14 lists support daily work.
- **Reporting:** two dashboards (Management and Sales Operations) built from a catalog of 20 specified reports.

## Key features

| Feature                                      | Business value                               | Status                                                                                |
| -------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| Round-robin assignment with manager fallback | Every lead has an owner quickly              | ✅ Workflow published, ⚠️ rotation not yet proven (every record is owned by one user) |
| 4-hour first-contact SLA monitor             | Measures and escalates slow response         | ✅ Published, 🔎 Breached state observed                                              |
| Qualification gate before a deal exists      | Only complete leads reach the pipeline       | ✅ Published and inspected (WF-03)                                                    |
| One 6-stage deal pipeline with probabilities | Comparable, forecastable pipeline            | ✅ Built, 🔎 reports reconcile                                                        |
| Closed-won handover ticket pipeline          | Delivery starts with the scope that was sold | ✅ Pipeline built, ⚠️ WF-07 behaviour not evidenced                                   |
| Lost-reason capture and nurture task         | Learning from lost deals                     | ✅ Published, ⚠️ flagged "needs review"                                               |
| Management and Sales Operations dashboards   | One source of truth for managers and reps    | ✅ Built, 🔎 numbers match expected values                                            |

## Implementation status

### Status legend

| Mark                    | Meaning                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------- |
| ✅ Implemented          | Visible in the supplied screenshots or video                                           |
| 🔎 Verified             | A result was observed and it matches the documented expectation                        |
| ⚠️ Deviation or partial | Built differently from the design, or the observed result differs from the expectation |
| 📝 Designed only        | No evidence in the supplied materials                                                  |

### Status by area

| Area                                                     | Status                                          | Evidence                                                                                                                       |
| -------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Custom properties (contact and deal)                     | ✅                                              | [02](assets/screenshots/02-contact-record-customer.png), [10](assets/screenshots/10-management-revenue-and-sales-cycle.png)    |
| Agency Sales Pipeline (6 stages)                         | ✅                                              | [09](assets/screenshots/09-management-pipeline-and-leads.png), [11](assets/screenshots/11-management-win-rate-and-funnel.png)  |
| Client Onboarding ticket pipeline                        | ✅                                              | [02](assets/screenshots/02-contact-record-customer.png), [12](assets/screenshots/12-management-handover-and-qualified.png)     |
| Sample data import (companies, contacts, deals, tickets) | ✅                                              | [01](assets/screenshots/01-contacts-kanban.png), [08](assets/screenshots/08-management-dashboard-notifications.png)            |
| Lists                                                    | ⚠️ 10 of 14 built, active-list limit reached    | [03](assets/screenshots/03-segments-lists.png)                                                                                 |
| Workflows WF-01 to WF-09                                 | ✅ all 9 published                              | [04](assets/screenshots/04-workflows-published.png)                                                                            |
| WF-03 logic                                              | ✅ canvas matches the design                    | [05](assets/screenshots/05-wf03-canvas.png)                                                                                    |
| Workflow behaviour on data                               | 🔎 partial: owner assignment, tasks, SLA breach | [06](assets/screenshots/06-sales-operations-dashboard.png), [08](assets/screenshots/08-management-dashboard-notifications.png) |
| Dashboards and reports                                   | ✅ 2 dashboards, 18 reports in the library      | [06](assets/screenshots/06-sales-operations-dashboard.png), [07](assets/screenshots/07-reports-library.png)                    |
| Report numbers vs expected values                        | 🔎 8 reports match, ⚠️ 4 deviate                | [docs/09](docs/09-testing-and-qa.md)                                                                                           |
| Users, teams, permissions                                | 📝 (every record is owned by one user)          | [01](assets/screenshots/01-contacts-kanban.png)                                                                                |
| Measured business impact                                 | 📝 none (fictional data)                        | n/a                                                                                                                            |

The [implementation specification](docs/implementation-specification.md) holds the full design. **Everything in that file is design unless the table above says otherwise.**

## Architecture

```mermaid
flowchart LR
    subgraph Capture
        WF1[Website forms F-01 and F-02]
        MAN[Manual entry and CSV import]
    end
    subgraph HubSpot["HubSpot (Sales Hub Professional trial)"]
        CON[Contacts]
        COM[Companies]
        DEAL[Deals: Agency Sales Pipeline]
        TIC[Tickets: Client Onboarding]
        WFS[9 workflows]
        LST[Lists and segments]
        DASH[2 dashboards]
    end
    subgraph Google["Google Workspace (planned phase 1)"]
        GM[Gmail]
        GC[Google Calendar]
        GS[Google Sheet: analytics]
    end
    WF1 --> CON
    MAN --> CON
    CON <--> COM
    CON --> DEAL
    DEAL --> TIC
    WFS -. automate .-> CON
    WFS -. automate .-> DEAL
    WFS -. automate .-> TIC
    CON --> LST
    DEAL --> LST
    CON --> DASH
    DEAL --> DASH
    TIC --> DASH
    GM <--> CON
    GC <--> CON
    DASH -. manual copy .-> GS
```

Only the HubSpot box is evidenced. The Google Workspace connections and the website forms are designed but not shown in the supplied materials. See [solution architecture](docs/03-solution-architecture.md).

## CRM data model

| Object  | Role                                               | Custom properties |
| ------- | -------------------------------------------------- | ----------------- |
| Contact | The person, qualification data, SLA status         | 8                 |
| Company | Account, matched by domain                         | 0                 |
| Deal    | One sales opportunity in the Agency Sales Pipeline | 6                 |
| Ticket  | Onboarding handover to delivery                    | 0                 |

```mermaid
erDiagram
    COMPANY ||--o{ CONTACT : employs
    CONTACT }o--o{ DEAL : "participates in"
    COMPANY ||--o{ DEAL : "buys through"
    DEAL ||--o| TICKET : "hands over to"
    CONTACT ||--o{ TICKET : "is contact for"
```

**Pipelines**

| Agency Sales Pipeline | Probability |
| --------------------- | ----------- |
| Discovery Scheduled   | 10%         |
| Discovery Completed   | 25%         |
| Proposal Sent         | 50%         |
| Negotiation           | 75%         |
| Closed Won            | 100%        |
| Closed Lost           | 0%          |

The ticket pipeline **Client Onboarding** has four statuses: New Handover, Kickoff Scheduled, Setup in Progress, Live - Onboarding Complete. Probabilities are design recommendations, not benchmarks. Details: [data model](docs/04-data-model.md), [CRM configuration](docs/05-crm-configuration.md).

## Automation

| ID    | Workflow                                  | Object  | Purpose                                         |
| ----- | ----------------------------------------- | ------- | ----------------------------------------------- |
| WF-01 | Lead Intake and Normalization             | Contact | Set defaults only when a field is blank         |
| WF-02 | Lead Assignment - Round Robin             | Contact | Assign an owner, fall back to the Sales Manager |
| WF-03 | Lead Qualification - Validate and Convert | Contact | Check criteria, create one deal                 |
| WF-04 | First-Contact SLA Monitor                 | Contact | Measure the 4-hour SLA, escalate                |
| WF-05 | Deal Stage Task Builder                   | Deal    | One next-step task per stage                    |
| WF-06 | Deal Inactivity Escalation                | Deal    | Remind at 7 days, escalate at 14                |
| WF-07 | Closed-Won Handover                       | Deal    | Create the onboarding ticket                    |
| WF-08 | Closed-Lost Handling                      | Deal    | Record reason, nurture or disqualify            |
| WF-09 | Data Quality Guard                        | Contact | Catch records that missed intake                |

WF-03 is the core workflow. This is its logic, and the canvas matches it ([screenshot 05](assets/screenshots/05-wf03-canvas.png)):

```mermaid
flowchart TD
    A[Trigger: Lead Status set to Qualified] --> B{Contact has an owner?}
    B -- No --> B1[Set owner to fallback]
    B -- Yes --> C{All five hard checks pass?}
    C -- No --> C1[Lead Status back to Connected]
    C1 --> C2[Task and notification to the rep]
    C -- Yes --> D[Lifecycle stage to Opportunity]
    D --> E{Company size 5 to 200?}
    E -- Unknown or outside --> E1[Warning task]
    E -- Yes --> F{Next activity date set?}
    E1 --> F
    F -- No --> F1[Warning task]
    F -- Yes --> G[Create deal]
    F1 --> G
    G --> H[Wait 2 minutes]
    H --> I{Associated deals greater than 0?}
    I -- Yes --> J[Lead Status Open Deal, notify rep]
    I -- No --> K[Revert status, task and alert to CRM Admin]
```

Full specifications: [workflow specifications](workflows/workflow-specifications.md), [docs/06](docs/06-workflows-and-automation.md).

## Technology stack

| Technology                             | Role                                                | Why it was chosen                                                                          |
| -------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| HubSpot Sales Hub Professional (trial) | CRM, workflows, lists, reporting                    | Standard objects, native workflows and custom reports cover the whole process              |
| Ticket pipeline (tier to be confirmed) | Onboarding handover tickets                         | Workflow ticket creation may need Service Hub Professional, so WF-07 has a manual fallback |
| Gmail and Google Calendar              | Email logging and meetings (planned)                | The agency already uses them                                                               |
| Google Sheets                          | Analytics notes and lightweight reporting (planned) | Keeps analytics out of HubSpot campaigns                                                   |
| n8n, Slack, WhatsApp                   | Not used                                            | Deliberately deferred: no requirement justifies them in v1                                 |

Marketing Hub is out of scope, so no campaigns or marketing automation are used.

## Implementation highlights

- **Forms never write defaults.** A submission could overwrite a returning customer's values, so WF-01 sets defaults only where a field is blank (decision DEC-09).
- **Deals are created only at the first stage and only by WF-03.** That prevents duplicates and keeps stage data clean (DEC-04).
- **"Stale deal" is a list filter, not a property.** A workflow that edits its own enrollment criteria risks loops (DEC-08).
- **Every platform claim carries a tag** (`Native`, `Tier-gated`, `Workaround`, `Verify`) and a Verification Register, so unverified features are never presented as fact.
- **Tier-gated features have fallbacks.** Rotation needs paid seats and workflow ticket creation needs Service Hub Professional. Both have a documented manual alternative.
- **Challenges found while building:** the active-list limit stopped the list build at 10 of 14, and an AI-labelled Average Sales Cycle report exposed how HubSpot's "Days to Close" behaves. Both are documented in [limitations](docs/11-limitations-and-future-improvements.md).

## Testing and validation

The repository contains a **69-case test plan** and a fictional dataset with hand-calculated expected values. The supplied screenshots allow a partial reconciliation:

| Check                       | Expected                                                | Observed            | Result                                             |
| --------------------------- | ------------------------------------------------------- | ------------------- | -------------------------------------------------- |
| Leads by source             | Website Form 4, Direct 2, 7 others 1 each, 1 blank      | Same                | 🔎                                                 |
| Leads by service interest   | SEO 5, Perf. 3, Social 2, Branding 2, Web 1, Not Sure 1 | Same                | 🔎                                                 |
| Open pipeline by stage      | 24,000 / 9,500 / 36,000 / 22,000 (total 91,500)         | Same                | 🔎                                                 |
| Pipeline by service         | SEO 36,000, Perf. 24,000, Web 22,000, Branding 9,500    | Same                | 🔎                                                 |
| Closed-won revenue          | Nov 50,000 (MRR 8,000), Dec 12,000 (MRR 2,000)          | Same                | 🔎                                                 |
| Win rate                    | 50% (2 won, 2 lost)                                     | 50% (2 and 2)       | 🔎                                                 |
| Lost deals by reason        | Budget 1, Chose Competitor 1                            | Same                | 🔎                                                 |
| Handover tickets by stage   | New Handover 1, Setup in Progress 1                     | Same                | 🔎                                                 |
| New leads (excluding staff) | 14                                                      | 15                  | ⚠️ staff list L-14 not built                       |
| SLA Breached list (L-03)    | 4                                                       | Same                | 🔎                                                 |
| Average Sales Cycle         | Closed-won deals only                                   | Includes open deals | ⚠️ report definition and `Days to Close` behaviour |

**The 69 individual test cases have not been run with logged results.** Details and analysis: [testing and QA](docs/09-testing-and-qa.md).

## Results and business value

**No measured results exist.** The data is fictional, so there is nothing to measure.

Expected benefits, as design intent, are: faster and more consistent lead response, a single qualification standard, fewer lost deals through inactivity, a structured handover, and trusted management reporting. The KPI baselines and targets in the [project overview](docs/01-project-overview.md) are **planning assumptions**, not outcomes.

## Screenshots

| #   | File                                                                                                      | Shows                                                          |
| --- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 01  | [01-contacts-kanban.png](assets/screenshots/01-contacts-kanban.png)                                       | 15 imported contacts by lifecycle stage                        |
| 02  | [02-contact-record-customer.png](assets/screenshots/02-contact-record-customer.png)                       | Custom properties, closed-won deal, onboarding ticket, company |
| 03  | [03-segments-lists.png](assets/screenshots/03-segments-lists.png)                                         | 10 active lists and the list-limit warning                     |
| 04  | [04-workflows-published.png](assets/screenshots/04-workflows-published.png)                               | WF-01 to WF-09, all published                                  |
| 05  | [05-wf03-canvas.png](assets/screenshots/05-wf03-canvas.png)                                               | WF-03 qualification workflow canvas                            |
| 06  | [06-sales-operations-dashboard.png](assets/screenshots/06-sales-operations-dashboard.png)                 | Sales Operations dashboard                                     |
| 07  | [07-reports-library.png](assets/screenshots/07-reports-library.png)                                       | Report library (18 reports)                                    |
| 08  | [08-management-dashboard-notifications.png](assets/screenshots/08-management-dashboard-notifications.png) | Management dashboard and workflow and import notifications     |
| 09  | [09-management-pipeline-and-leads.png](assets/screenshots/09-management-pipeline-and-leads.png)           | Open pipeline value and lead reports                           |
| 10  | [10-management-revenue-and-sales-cycle.png](assets/screenshots/10-management-revenue-and-sales-cycle.png) | Closed-won revenue and the sales cycle report                  |
| 11  | [11-management-win-rate-and-funnel.png](assets/screenshots/11-management-win-rate-and-funnel.png)         | Win rate, pipeline by service, conversion funnel               |
| 12  | [12-management-handover-and-qualified.png](assets/screenshots/12-management-handover-and-qualified.png)   | Handover tickets and qualified leads                           |

## Project structure

```
hubspot-agency-crm/
├── README.md
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-business-requirements.md
│   ├── 03-solution-architecture.md
│   ├── 04-data-model.md
│   ├── 05-crm-configuration.md
│   ├── 06-workflows-and-automation.md
│   ├── 07-integrations.md
│   ├── 08-reporting-and-dashboards.md
│   ├── 09-testing-and-qa.md
│   ├── 10-implementation-guide.md
│   └── 11-limitations-and-future-improvements.md
├── workflows/
│   └── workflow-specifications.md
├── assets/screenshots/        12 evidence images
├── test-data/
│   ├── sample-records.md
│   ├── test-plan.md
│   └── 01 to 05 CSV files
└── LICENSE
```

## Limitations and future improvements

- Not a client project. No production use, no real data, no measured results.
- Lists L-11 to L-14 are not built because the active-list limit was reached, so staff contacts are not excluded from lead counts.
- Rotation, permissions, forms, and Google integrations are unproven in this portal.
- Several `Native – Tier-gated` features depend on a paid subscription, and the trial may not cover them after it ends.
- Next steps: run and log the 69 tests, fix the report and list deviations, build L-14 using static lists, add a second and third rep to prove rotation, and capture the missing screenshots.

Full list: [limitations and future improvements](docs/11-limitations-and-future-improvements.md).

## Documentation navigation

| Document                                                           | Content                                      |
| ------------------------------------------------------------------ | -------------------------------------------- |
| [01 Project overview](docs/01-project-overview.md)                 | Company, scope, KPIs, status                 |
| [02 Business requirements](docs/02-business-requirements.md)       | Requirements and traceability                |
| [03 Solution architecture](docs/03-solution-architecture.md)       | Systems, data flow, design decisions         |
| [04 Data model](docs/04-data-model.md)                             | Objects, properties, dependencies            |
| [05 CRM configuration](docs/05-crm-configuration.md)               | Lifecycle, pipelines, lists                  |
| [06 Workflows and automation](docs/06-workflows-and-automation.md) | Workflow logic, observed behaviour           |
| [07 Integrations](docs/07-integrations.md)                         | Forms, Gmail, Calendar, Sheets, future tools |
| [08 Reporting and dashboards](docs/08-reporting-and-dashboards.md) | Report catalog and observed results          |
| [09 Testing and QA](docs/09-testing-and-qa.md)                     | Test strategy and reconciliation             |
| [10 Implementation guide](docs/10-implementation-guide.md)         | Build phases and order                       |
| [11 Limitations](docs/11-limitations-and-future-improvements.md)   | Findings and next steps                      |
| [Workflow specifications](workflows/workflow-specifications.md)    | Full spec for all 9 workflows                |
| [Sample records](test-data/sample-records.md)                      | Fictional dataset and CSVs                   |
| [Test plan](test-data/test-plan.md)                                | 69 test cases and expected values            |

## License

MIT. See [LICENSE](LICENSE). All company, people, and data in this repository are fictional.
