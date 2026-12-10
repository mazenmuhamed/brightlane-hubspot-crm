# 03 · Solution Architecture

[← 02 Business requirements](02-business-requirements.md) · [README](../README.md) · Next: [04 Data model](04-data-model.md)

## 1. Principles

1. **Business process first.** The process was mapped before any object or property was chosen.
2. **Standard objects only.** Contacts, Companies, Deals, Tickets, and native activities.
3. **The smallest tool set that works.** HubSpot plus Gmail and Google Calendar in phase 1. Everything else is a documented future option.
4. **Deterministic automation.** No AI makes a business decision in this design.
5. **No unverified platform claims.** Every platform-dependent element carries a status tag: `Native`, `Native - Tier-gated`, `Workaround`, or `Verify`.

## 2. System architecture

```mermaid
flowchart TB
    subgraph SRC["Lead sources"]
        W[Website: F-01 General Inquiry and F-02 Service Inquiry]
        M[Manual entry by reps]
        I[CSV import]
    end
    subgraph HS["HubSpot portal"]
        direction TB
        C[(Contacts)]
        CO[(Companies)]
        D[(Deals)]
        T[(Tickets)]
        A[Activities]
        WF[Workflows WF-01 to WF-09]
        L[Lists L-01 to L-14]
        R[Reports R-01 to R-20 and 2 dashboards]
    end
    subgraph EXT["External, phase 1"]
        G[Gmail]
        CAL[Google Calendar]
        SH[Google Sheet: analytics]
    end
    W --> C
    M --> C
    I --> C
    C --- CO
    C --> D
    CO --> D
    D --> T
    G <--> A
    CAL <--> A
    A --> C
    WF --> C
    WF --> D
    WF --> T
    C --> L
    D --> L
    L --> WF
    C --> R
    D --> R
    T --> R
    R -. manual copy .-> SH
```

| Application     | Responsibility                                           | Integration                                               | Data direction           | Status |
| --------------- | -------------------------------------------------------- | --------------------------------------------------------- | ------------------------ | ------ |
| HubSpot         | System of record for contacts, companies, deals, tickets | n/a                                                       | n/a                      | ✅     |
| Website forms   | Capture leads                                            | Embedded HubSpot form (documented alternative: Forms API) | Website to HubSpot       | ✅     |
| Gmail           | Log email on the contact timeline                        | Native connection                                         | Two-way                  | ✅     |
| Google Calendar | Meetings and the meeting link                            | Native connection                                         | Two-way                  | 📝     |
| Google Sheet    | Analytics notes and lightweight reporting                | Manual copy from dashboards                               | HubSpot to Sheet by hand | ✅     |

## 3. Data flow from acquisition to handover

```mermaid
flowchart LR
    A[Contact created] --> B[WF-01 sets defaults]
    B --> C[WF-02 assigns owner]
    C --> D[WF-04 starts 4-hour SLA clock]
    D --> E{Rep contacts lead in time?}
    E -- Yes --> F[SLA Met]
    E -- No --> G[SLA Breached and escalation]
    F --> H[Rep sets Lead Status Qualified]
    G --> H
    H --> I[WF-03 validates and creates deal]
    I --> J[Deal in Discovery Scheduled]
    J --> K[Rep moves deal through stages, WF-05 creates tasks]
    K --> L{Outcome}
    L -- Won --> M[WF-07 creates onboarding ticket]
    L -- Lost --> N[WF-08 records reason, nurture or disqualify]
```

| Step | Event                                          | Result                                                     | Owner of the step |
| ---- | ---------------------------------------------- | ---------------------------------------------------------- | ----------------- |
| 1    | Form, manual entry or import creates a contact | A duplicate email updates the existing record              | System            |
| 2    | WF-01 normalizes                               | Lifecycle Lead, Lead Status New, defaults only where blank | System            |
| 3    | WF-02 assigns                                  | Owner set                                                  | System            |
| 4    | WF-04 monitors                                 | SLA Met or Breached recorded                               | System, rep       |
| 5    | The rep qualifies                              | Lead Status Qualified                                      | Rep               |
| 6    | WF-03 validates                                | Opportunity, one deal in Discovery Scheduled               | System            |
| 7    | The rep progresses the deal                    | Stages are set manually, WF-05 and WF-06 support follow-up | Rep               |
| 8    | Deal closed won                                | WF-07 creates the onboarding ticket                        | System            |
| 9    | Deal closed lost                               | WF-08 resets the contact                                   | System, rep       |

## 4. Lifecycle, lead status and deal stage

| Concept         | Answers the question                            | Values used                                                                                   |
| --------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Lifecycle stage | Where is the person in the whole journey?       | Lead, Sales Qualified Lead (transient), Opportunity, Customer, Other                          |
| Lead Status     | What is the rep doing with this lead now?       | New, Attempted to Contact, Connected, Qualified, Open Deal, Unqualified, Bad Timing           |
| Deal stage      | Where is this opportunity in the sales process? | Discovery Scheduled, Discovery Completed, Proposal Sent, Negotiation, Closed Won, Closed Lost |

Subscriber, Marketing Qualified Lead and Evangelist are not used. Lifecycle only moves forward through HubSpot tools. Moving a record backward requires clearing the value first, which WF-08 does explicitly.

## 5. Automation architecture

| Concern              | Design                                                                                                                  |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Triggers             | Event-driven: form submission, property change, deal stage change. Scheduled checks only in WF-09                       |
| Enrollment           | Every workflow states entry criteria, a suppression list (L-14, staff contacts), and a re-enrollment rule               |
| Duplicate prevention | WF-03 verifies the associated deal count after creation, and a contact that already has an open deal is not re-enrolled |
| Loop prevention      | A dependency analysis shows no circular chain. No workflow edits its own enrollment criteria                            |
| Failure handling     | A failure notification goes to the CRM Admin. WF-03 and WF-09 create a task for the human                               |
| Recovery             | A workflow is switched off, corrected, and re-run on the affected records. History is used to repair data               |

The dependency analysis is in the [workflow specifications](../workflows/workflow-specifications.md).

## 6. Security and governance (design)

| Area        | Design                                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Access      | Five roles, least privilege. Reps edit only their own contacts and deals. No export for reps. The CRM Admin approves manager exports |
| Data entry  | Naming conventions for people, companies, deals, tickets, workflows, lists, reports                                                  |
| Duplicates  | Email and domain matching, plus a monthly duplicate review                                                                           |
| Retention   | Planning defaults only, not legal advice                                                                                             |
| Credentials | None stored in this repository                                                                                                       |

Status: the permission matrix is 📝 designed only. The portal screenshots show a single owner on every record.

## 7. Key trade-offs

| Decision        | Chosen                                | Alternative rejected       | Why                                                    |
| --------------- | ------------------------------------- | -------------------------- | ------------------------------------------------------ |
| Deal creation   | Workflow after qualification          | Reps create deals manually | Guarantees the data checks and prevents duplicates     |
| Stale deals     | List filter                           | Property set by a workflow | A property edited by the workflow it feeds risks loops |
| Forms           | Never set defaults                    | Hidden default fields      | A returning customer's values would be overwritten     |
| Ticket creation | Workflow, with a manual fallback      | Manual only                | Saves a step when the tier allows it                   |
| Reporting       | HubSpot reports plus one manual Sheet | Marketing Hub analytics    | Marketing Hub is out of scope                          |
