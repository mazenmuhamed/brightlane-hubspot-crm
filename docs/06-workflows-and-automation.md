# 06 · Workflows and Automation

[← 05 CRM configuration](05-crm-configuration.md) · [README](../README.md) · Next: [07 Integrations](07-integrations.md)

The full 21-row specification of each workflow is in [workflows/workflow-specifications.md](../workflows/workflow-specifications.md). This document explains the automation design, shows the key logic, and separates what is evidenced from what is not.

## 1. Evidence

| Evidence | What it shows | File |
|---|---|---|
| Workflow list | WF-01 to WF-09 exist, all **Published**, built in HubSpot's current workflow builder, with descriptions | [04](../assets/screenshots/04-workflows-published.png) |
| WF-03 canvas | The branch structure matches the design (see section 4) | [05](../assets/screenshots/05-wf03-canvas.png) |
| Notifications | Owner assignment, task assignment, a "WF-08 needs review" notice | [08](../assets/screenshots/08-management-dashboard-notifications.png) |
| Sales Operations dashboard | Leads in the Breached SLA state | [06](../assets/screenshots/06-sales-operations-dashboard.png) |

Only WF-03's internal logic is visible. The other eight workflows are confirmed only as published workflows with descriptions.

## 2. Workflow inventory

| ID | Name | Object | Trigger (design) | Platform status in the design | Observed |
|---|---|---|---|---|---|
| WF-01 | Lead Intake and Normalization | Contact | Form submission, or created on or after go-live | Native | ✅ published |
| WF-02 | Lead Assignment - Round Robin | Contact | Lifecycle Lead, Lead Status New, no owner | Native, tier-gated seats | ✅ published, 🔎 assignments happened |
| WF-03 | Lead Qualification - Validate and Convert | Contact | Lead Status set to Qualified | Native | ✅ published, canvas inspected |
| WF-04 | First-Contact SLA Monitor | Contact | Owner assigned and SLA status Pending | Native | ✅ published, 🔎 Breached state seen |
| WF-05 | Deal Stage Task Builder | Deal | Entering each open stage | Native | ✅ published |
| WF-06 | Deal Inactivity Escalation | Deal | Open deal, last activity older than 7 days | Native, trigger needs verification | ✅ published |
| WF-07 | Closed-Won Handover | Deal | Deal enters Closed Won | Ticket creation tier-gated | ✅ published |
| WF-08 | Closed-Lost Handling | Deal | Deal enters Closed Lost | Native | ✅ published, ⚠️ "needs review" notice |
| WF-09 | Data Quality Guard | Contact | Created, with checks after a delay | Native | ✅ published |

Activation order (design): WF-01, WF-02, WF-04, WF-09, WF-03, WF-05, WF-06, WF-07, WF-08. Every workflow is activated with "do not enroll existing records".

## 3. Dependencies and loop analysis

```mermaid
flowchart LR
    WF01[WF-01 sets Lead and New] --> WF02[WF-02 sets owner]
    WF02 --> WF04[WF-04 SLA monitor]
    WF04 --> REP[Rep qualifies]
    REP --> WF03[WF-03 creates deal]
    WF03 --> WF05[WF-05 stage tasks]
    WF05 --> WF06[WF-06 inactivity]
    WF06 --> WF07[WF-07 handover]
    WF06 --> WF08[WF-08 lost handling]
    WF01 --> WF09[WF-09 safety net]
    WF02 --> WF09
    WF03 --> WF09
```

| Rule | How it is applied |
|---|---|
| No circular chain | Each workflow writes properties that only later workflows read |
| No self-referencing criteria | Stale-deal status is a list filter, not a property the workflow sets |
| Suppression | Staff contacts (L-14) are excluded from the contact workflows |
| Re-enrollment | Off by default. On only where a repeat event must repeat the action (WF-01 resubmission, WF-05 stage entries) |
| Failure handling | The CRM Admin receives failure notifications. WF-03 and WF-09 also create tasks |

⚠️ **Gap:** the staff list L-14 is not built in the portal ([screenshot 03](../assets/screenshots/03-segments-lists.png)). The suppression rule therefore cannot be applied as designed.

## 4. WF-03 in detail: Lead Qualification

This is the most important workflow and the only one whose canvas is evidenced.

```mermaid
flowchart TD
    T[Trigger: Qualified Lead Ready for Deal] --> P{Pre-check: contact owner known?}
    P -- No --> P1[Edit record: Contact owner]
    P -- Yes --> H{Run all five hard qualification checks}
    H -- No --> H1[Edit record: Lead Status]
    H1 --> H2[Create task]
    H2 --> H3[In-app notification]
    H -- Yes --> L[Edit record: Lifecycle stage]
    L --> S{Company number of employees}
    S -- Unknown or outside 5 to 200 --> S1[Create task]
    S -- Within range --> N{Next activity date}
    S1 --> N
    N -- Unknown --> N1[Create task]
    N -- Known --> C[Create record: deal]
    N1 --> C
    C --> W[2-minute delay]
    W --> V{Associated deals greater than 0?}
    V -- Yes --> Y1[Edit record: Lead Status]
    Y1 --> Y2[Edit record: Lifecycle stage]
    Y2 --> Y3[In-app notification]
    Y3 --> Y4[Internal email notification]
    V -- No --> X1[Edit record: Lead Status]
    X1 --> X2[Create task]
    X2 --> X3[Notify admin in-app]
    X3 --> X4[Notify admin by email]
```

The labels above are read from the canvas in [screenshot 05](../assets/screenshots/05-wf03-canvas.png). The canvas is viewed at 30 percent zoom, so the exact criteria inside each branch are **not legible** in the image. The criteria are those in the [workflow specification](../workflows/workflow-specifications.md).

| Design element | Why it exists | Seen on the canvas |
|---|---|---|
| Hard checks before conversion | Stops incomplete leads from becoming deals | ✅ "Run All Five Hard Qualification Checks" |
| Soft warnings (size, next activity) | Flag missing context without blocking | ✅ two branches that create tasks |
| 2-minute delay then deal count | The create action can fail silently, so the result is verified | ✅ "2-minute delay" and "Number of Associated Deals greater than 0" |
| Failure branch with admin alert | A human is told when automation fails | ✅ admin in-app and email notification |

## 5. Observed behaviour on the sample data

| Observation | Source | Interpretation |
|---|---|---|
| Owner assignment notifications for several contacts shortly after import | [08](../assets/screenshots/08-management-dashboard-notifications.png) | WF-02 was active at import and assigned owners |
| "You've been assigned 3 Tasks" and "Contact new lea..." task | [08](../assets/screenshots/08-management-dashboard-notifications.png) | WF-04 created its first-contact task |
| Four leads in the Breached state, all owned by one user | [06](../assets/screenshots/06-sales-operations-dashboard.png) | WF-04 set Breached after its delay, since nobody acted |
| "WF-08 needs review" notification | [08](../assets/screenshots/08-management-dashboard-notifications.png) | Reason not visible. Needs investigation |
| All records owned by one user | [01](../assets/screenshots/01-contacts-kanban.png) | Rotation across three reps is not demonstrated |

These are **observations**, not test results. None of them is mapped to a numbered test case yet. They show that WF-02 and WF-04 ran on real records, but they do not prove the full designed behaviour (for example that the three reps would be rotated, or that Met is set when a rep acts in time).

## 6. Design lessons already visible

1. **Import with workflows off.** Fixtures were meant to be loaded with workflows disabled. Loading them with workflows on changed owners and SLA states, so the expected list sizes did not match.
2. **Time-based workflows run in real time.** The 4-hour SLA fired on its own once enough time had passed. That is useful evidence, and it is also why shortened `TEST COPY` workflows are the planned way to test delays.
3. **A published workflow can need review.** HubSpot flagged WF-08. Checking each workflow's status after changes belongs in the weekly maintenance routine.
