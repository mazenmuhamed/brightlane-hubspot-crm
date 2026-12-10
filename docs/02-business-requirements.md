# 02 · Business Requirements

[← 01 Project overview](01-project-overview.md) · [README](../README.md) · Next: [03 Solution architecture](03-solution-architecture.md)

## 1. Problems and root causes

| # | Problem | Root cause | CRM component |
|---|---|---|---|
| 1 | Leads are scattered across sources | No single intake path | Forms F-01 and F-02, WF-01, one `lead_source` property |
| 2 | Qualification is inconsistent | No defined criteria | BANT-lite properties, WF-03 |
| 3 | Follow-ups are missed | No SLA, reminders or visibility | WF-04, WF-05, WF-06, lists L-02 and L-03 |
| 4 | Management cannot track the pipeline | Stages are not standardized | One pipeline, required stage data, Management dashboard |
| 5 | Handover to delivery is unstructured | No trigger or required data | WF-07, onboarding ticket, handover properties |
| 6 | Reporting is inconsistent | Property definitions differ per person | Property dictionary, report catalog |

## 2. Requirements

| ID | Requirement | Priority |
|---|---|---|
| REQ-01 | Capture website leads into one place with a recorded source | Must |
| REQ-02 | No duplicate contacts or companies | Must |
| REQ-03 | Every lead has an owner within minutes | Must |
| REQ-04 | A 4-hour first-contact SLA is measured and escalated | Must |
| REQ-05 | One qualification standard (BANT-lite, minimum $1,500 per month) | Must |
| REQ-06 | One deal per qualified lead, created only by the qualification workflow | Must |
| REQ-07 | One sales pipeline with stage tasks and required data | Must |
| REQ-08 | Open deals without activity for 7 days are reminded, at 14 days escalated | Should |
| REQ-09 | Won deals produce a structured handover to delivery | Must |
| REQ-10 | Lost deals record a reason and trigger a nurture or disqualification | Should |
| REQ-11 | Data quality is monitored | Should |
| REQ-12 | Staff contacts never enter workflows | Should |
| REQ-13 | Management can see pipeline, revenue and win rate | Must |
| REQ-14 | Sales operations can see what needs action today | Must |
| REQ-15 | Least-privilege access by role | Should |
| REQ-16 | Email and meetings are logged | Should |
| REQ-17 | Analytics data stays in a Google Sheet, not in HubSpot campaigns | Could |
| REQ-18 | Standard objects only, and no paid feature is assumed without a fallback | Must |

## 3. Traceability

Each requirement is traced to the component that satisfies it, where it is configured, the tests that cover it, and the **current evidence**.

| Req | Component | Configured in | Test cases | Evidence status |
|---|---|---|---|---|
| REQ-01 | F-01, F-02, WF-01 | [07](07-integrations.md), [06](06-workflows-and-automation.md) | T-F01-01, T-F02-01, T-INT-03, T-WF01-01 | 📝 forms not evidenced. ✅ `lead_source` populated on records |
| REQ-02 | Email and domain matching, L-12 | [04](04-data-model.md) | T-F01-02, T-F02-02, T-DASH-05 | ⚠️ duplicate pair imported, merge not evidenced |
| REQ-03 | WF-02 | [06](06-workflows-and-automation.md) | T-WF02-01 to T-WF02-04 | 🔎 owner assignment notifications seen, ⚠️ one owner only |
| REQ-04 | WF-04, `first_contact_sla_status`, L-03 | [06](06-workflows-and-automation.md) | T-WF04-01 to T-WF04-05 | 🔎 Breached state observed after the delay |
| REQ-05 | BANT-lite properties, WF-03 | [04](04-data-model.md), [06](06-workflows-and-automation.md) | T-WF03-01 to T-WF03-07 | ✅ WF-03 canvas matches design. 📝 no run results |
| REQ-06 | WF-03 deal creation and verification | [06](06-workflows-and-automation.md) | T-WF03-01, T-WF03-06, T-WF03-07 | ✅ canvas shows the deal-count check |
| REQ-07 | Agency Sales Pipeline, WF-05 | [05](05-crm-configuration.md) | T-WF05-01 to T-WF05-04 | ✅ pipeline stages visible. 📝 WF-05 not evidenced |
| REQ-08 | WF-06, list L-09, report R-14 | [06](06-workflows-and-automation.md) | T-WF06-01 to T-WF06-04 | ✅ L-09 built (size 0). 📝 WF-06 behaviour |
| REQ-09 | WF-07, Client Onboarding pipeline | [05](05-crm-configuration.md) | T-WF07-01 to T-WF07-05 | ✅ tickets in the pipeline. ⚠️ created by import |
| REQ-10 | `closed_lost_reason`, WF-08, R-10 | [06](06-workflows-and-automation.md) | T-WF08-01 to T-WF08-04 | ⚠️ WF-08 flagged "needs review". 🔎 R-10 matches |
| REQ-11 | WF-09, L-06, R-16 | [06](06-workflows-and-automation.md) | T-WF09-01 to T-WF09-05 | ✅ L-06 built (size 8, expected 2) |
| REQ-12 | L-14 suppression | [05](05-crm-configuration.md) | T-WF01-05, T-WF02-04 | ⚠️ L-14 not built (list limit) |
| REQ-13 | Management dashboard | [08](08-reporting-and-dashboards.md) | T-DASH-01, 03, 04, 06 | 🔎 most reports match |
| REQ-14 | Sales Operations dashboard | [08](08-reporting-and-dashboards.md) | T-DASH-01, 02, 05 | ✅ built, ⚠️ SLA report grouped differently |
| REQ-15 | Role permission matrix | [10](10-implementation-guide.md) | T-PERM-01 to T-PERM-06 | 📝 no evidence |
| REQ-16 | Gmail and Google Calendar | [07](07-integrations.md) | T-INT-01, T-INT-02 | 📝 no evidence |
| REQ-17 | Google Sheet | [07](07-integrations.md) | T-INT-05 | 📝 no evidence |
| REQ-18 | Whole design, tier tags, fallbacks | [implementation specification](implementation-specification.md) | Audit | ✅ standard objects only |

Test IDs refer to the [test plan](../test-data/test-plan.md).

## 4. Qualification rules (BANT-lite)

A lead is ready for a deal only when all five hard criteria are true. The two soft criteria create warnings but do not block conversion.

| Criterion | Property | Hard or soft | Rule |
|---|---|---|---|
| Budget | `monthly_budget_range` | Hard | At least `$1,500-$3,000`. Not "Under $1,500". |
| Authority | `decision_maker_status` | Hard | Decision Maker or Influencer |
| Need | `primary_service_interest` | Hard | One of the five services (not Not Sure Yet) |
| Timeline | `purchase_timeline` | Hard | Not Unknown |
| Account | Associated company | Hard | A company must be associated |
| Company size | `numberofemployees` | Soft | 5 to 200, otherwise a warning task |
| Next step | Next activity date | Soft | Known, otherwise a warning task |

The exact option values are in the [data model](04-data-model.md). The qualification logic is in WF-03 ([workflow specification](../workflows/workflow-specifications.md)).

## 5. Constraints that shaped the design

| Constraint | Consequence |
|---|---|
| Free trial of a Professional tier | No assumption that Enterprise features exist. Tier-gated items are tagged and have fallbacks |
| Marketing Hub out of scope | No campaign objects, no marketing automation |
| Website is custom-coded | Forms are embedded, with API submission documented as an alternative |
| Analytics data lives outside HubSpot | A Google Sheet holds it, updated manually |
| Single builder | Documentation and naming conventions carry more weight than they would in a team |
