# 05 · CRM Configuration

[← 04 Data model](04-data-model.md) · [README](../README.md) · Next: [06 Workflows and automation](06-workflows-and-automation.md)

This document defines the configured lifecycle, lead status, pipelines and lists, and says which of them are evidenced in the portal.

## 1. Evidence summary

| Item | Status | Evidence |
|---|---|---|
| Lifecycle stages in use (Lead, SQL, Opportunity, Customer) | ✅ visible on the contact board | [01](../assets/screenshots/01-contacts-kanban.png) |
| Agency Sales Pipeline, 4 open stages named exactly | ✅ | [09](../assets/screenshots/09-management-pipeline-and-leads.png) |
| Closed Won and Closed Lost stages | ✅ | [11](../assets/screenshots/11-management-win-rate-and-funnel.png) |
| Client Onboarding ticket statuses (New Handover, Setup in Progress seen) | ✅ partial | [02](../assets/screenshots/02-contact-record-customer.png), [12](../assets/screenshots/12-management-handover-and-qualified.png) |
| Lists L-01 to L-10 | ✅ built, all Active | [03](../assets/screenshots/03-segments-lists.png) |
| Lists L-11 to L-14 | ⚠️ not visible. The portal reports **0 active lists remaining** | [03](../assets/screenshots/03-segments-lists.png) |

### Observation: the active-list limit
The Segments page shows 10 segments and a red bar reading "0 active lists remaining". The list build stopped at L-10. L-11 (customer companies) and L-14 (staff exclusion) are missing. L-12 and L-13 are static lists in the design, and static lists may not count against the active limit, but their existence is not evidenced either. The consequence is described in [11 Limitations](11-limitations-and-future-improvements.md).

## 2. Lifecycle stages

HubSpot supplies eight default lifecycle stages. This design uses five and leaves three unused.


| Stage | Used? | Definition | Entry criteria | Exit criteria | Updated by |
|---|---|---|---|---|---|
| Subscriber | Not used | Newsletter sign-ups. The agency sends no newsletter in v1. | — | — | — |
| **Lead** | Yes | A person who has asked for contact or been added as a prospect. Not yet qualified. | Created by form, manual entry, or import. WF-01 sets it. | Lead Status becomes Qualified and WF-03 validation passes. | System (WF-01) |
| Marketing Qualified Lead | Not used | Marketing Hub scoring is out of scope. | — | — | — |
| **Sales Qualified Lead** | Yes | Passed the BANT-lite checks (D.4). A deal is created immediately. | WF-03 validation passes. | Deal created. | System (WF-03) |
| **Opportunity** | Yes | Has an open deal. | A deal is associated and open. | Deal closes won or lost. | System (WF-03, plus the native association rule) |
| **Customer** | Yes | Has at least one closed-won deal. | Deal enters Closed Won. | None. Never moves backward. | System (native rule and WF-07) |
| Evangelist | Not used | Advocacy. Out of scope. | — | — | — |
| **Other** | Yes | Not a sales prospect: vendors, partners, staff, test records. | A rep or admin sets it manually. | Manual only. | Rep or CRM Admin |

Notes:
- SQL is a short checkpoint. It lasts only until the deal is created seconds later, then the contact becomes Opportunity. SQL is still counted for reporting by the "Became a Sales Qualified Lead Date" property (C.1).
- Disqualified or bad-timing leads stay at Lifecycle = **Lead** with a Lead Status. This avoids backward lifecycle moves, which need clear-then-set (V-05).
- `[Verify]` whether unused stages can be hidden. If not, leave them in place and exclude them in lists and reports.

### D.2 Lead statuses (Contacts only)

Lead Status applies while Lifecycle = Lead, plus the Qualified and Open Deal moments. HubSpot's defaults are New, Open, In Progress, Open Deal, Unqualified, Attempted to Contact, Connected, and Bad Timing (V-05).

| Lead Status | Definition | Entry criteria | Exit criteria | Set by |
|---|---|---|---|---|
| **New** | Not yet contacted | WF-01 sets it on creation. | Rep makes the first contact attempt. | System |
| **Attempted to Contact** | Rep tried to reach the lead (call, email, message) and no conversation has happened. | Rep logs the first attempt. | A two-way conversation happens. | Rep |
| **Connected** | A two-way conversation has taken place. | Rep spoke with or exchanged messages with the lead. | Rep qualifies, disqualifies, or parks the lead. | Rep |
| **Qualified** | The rep confirms BANT-lite is complete and a discovery meeting is booked. | Rep sets it after completing the qualification checklist. | WF-03 runs immediately. | Rep |
| **Open Deal** | A deal has been created in the pipeline. | WF-03 sets it after a successful validation. | Deal closes. WF-08 resets the status. | System |
| **Unqualified** | The lead will not be pursued. | Rep decides. A Disqualification Reason is required. | Manual re-open by a rep. | Rep |
| **Bad Timing** | Real prospect but not ready. | Rep decides, or WF-08 sets it after a lost deal. | Rep re-engages and sets Attempted to Contact. | Rep, System |

DEC-03: remove "Open" and "In Progress" (they overlap with Attempted to Contact and Connected) and add "Qualified". `[Verify]` U-08 before building.

### D.3 Deal stages

The six stages are defined in Section E.1. The pipeline and lifecycle line up like this:

| Contact Lifecycle | Contact Lead Status | Deal stage |
|---|---|---|
| Lead | New, Attempted to Contact, Connected | No deal |
| Lead | Qualified (momentary) | No deal yet. WF-03 runs. |
| SQL (momentary), then Opportunity | Open Deal | Discovery Scheduled, Discovery Completed, Proposal Sent, Negotiation |
| Customer | (blank) | Closed Won |
| Lead | Bad Timing or Unqualified | Closed Lost (reset by WF-08) |


## 3. Pipelines

> The pipeline tables below are the **design**. The stage names and the open-pipeline values by stage are confirmed in the portal. Required stage properties depend on the tier (U-09) and are not evidenced.

### E.1 Agency Sales Pipeline

All probabilities are design recommendations for this fictional agency, not benchmarks. The pipeline limit is not an issue on this tier (V-04).

| Pipeline | Stage | Probability | Entry Criteria | Exit Criteria | Required Data | Owner | Platform Status |
|---|---|---|---|---|---|---|---|
| Agency Sales | **Discovery Scheduled** | 10% | WF-03 created the deal after a Qualified lead. A discovery meeting is booked. | Discovery meeting is held. | Deal Name, Owner, associated Contact and Company (all set by WF-03) | Sales Rep | `[Native]`. Create-time required properties `[Verify]` |
| Agency Sales | **Discovery Completed** | 25% | Discovery meeting is logged as completed. | Needs, scope, and a price range are understood and a proposal is being prepared. | `primary_service`, `engagement_type` | Sales Rep | `[Native – Tier-gated]` required stage properties `[Verify]` (U-09) |
| Agency Sales | **Proposal Sent** | 50% | A proposal has been sent to the client. | The client responds with acceptance, objections, or negotiation requests. | `amount`, `closedate`, and for retainers `monthly_retainer_fee` and `contract_term_months` | Sales Rep | `[Native – Tier-gated]` `[Verify]` |
| Agency Sales | **Negotiation** | 75% | The client has responded and price, scope, or terms are being negotiated. | The client agrees to terms, or declines. | Updated `amount` and `closedate` | Sales Rep | `[Native]` |
| Agency Sales | **Closed Won** | 100% | Signed agreement or written confirmation received. | None. | `handover_scope_summary`, `kickoff_target_date`, final `amount` | Sales Rep | `[Native]`, required stage properties `[Verify]` |
| Agency Sales | **Closed Lost** | 0% | The client declines, goes silent after follow-ups, or the deal is stopped. | None. | `closed_lost_reason` | Sales Rep | `[Native]`, required stage properties `[Verify]` |

Stage order is exactly as listed. Closed Won and Closed Lost are the two closed stages. The pipeline setting that sets the close date automatically when a deal is closed should be left ON (HubSpot does this by default and it can be turned off, V-08 source). `[Verify]` where it is in pipeline settings.

### Tasks and activities expected at each stage

| Stage | Expected activities | Created by | Timing |
|---|---|---|---|
| Discovery Scheduled | Confirm the meeting. Prepare questions. | WF-05 task: "Prepare for discovery call" | Due 1 day after stage entry |
| Discovery Completed | Log call notes. Send proposal. | WF-05 task: "Send proposal" | Due 2 days after stage entry |
| Proposal Sent | Follow up on the proposal. | WF-05 task: "Follow up on proposal" | Due 3 days after stage entry |
| Negotiation | Confirm the decision date. | WF-05 task: "Confirm decision date and next steps" | Due 3 days after stage entry |
| Closed Won | Complete handover fields. Confirm kickoff. | WF-07 | On entering the stage |
| Closed Lost | Record reason. Decide on nurture. | WF-08 | On entering the stage |

### Conditions for moving a deal forward

| From → To | Condition |
|---|---|
| Discovery Scheduled → Discovery Completed | The meeting is logged in HubSpot as held, and Primary Service and Engagement Type are entered. |
| Discovery Completed → Proposal Sent | A proposal was sent (email logged in HubSpot) and Amount, Close Date, and (for retainers) Monthly Retainer Fee and Contract Term Months are entered. |
| Proposal Sent → Negotiation | A client reply with change requests is logged. |
| Negotiation → Closed Won | A signed agreement or written acceptance is attached or logged. |
| Any open stage → Closed Lost | A decline, or no response after at least 3 logged follow-up attempts over at least 14 days. |

### Closed Won requirements

All of these are required before the deal may be set to Closed Won.
1. `amount` equals the agreed total contract value.
2. `closedate` is the signing date.
3. `handover_scope_summary` is filled.
4. `kickoff_target_date` is filled.
5. At least one contact and the company are associated.

### Closed Lost requirements

`closed_lost_reason` must be one of the options below. The sales rep also adds a short note to the deal.

| Lost reason | When to use |
|---|---|
| Budget | The client cannot or will not pay the price. |
| Chose Competitor | The client signed with another agency. |
| No Response | The client stopped replying after at least 3 follow-ups over 14 days or more. |
| Bad Timing | The client postponed the decision or the project. |
| Not a Fit | The client's needs are outside the agency's services or target profile. |
| In-House | The client decided to do the work with its own team. |

### E.2 Client Onboarding ticket pipeline

| Pipeline | Stage (ticket status) | Entry Criteria | Exit Criteria | Required Data | Owner | Platform Status |
|---|---|---|---|---|---|---|
| Client Onboarding | **New Handover** | WF-07 created the ticket after Closed Won (or the rep created it manually, see DEC-05). | The Account Manager reviews the handover and schedules kickoff. | Ticket Name, Description, associated Deal, Company, Contact | Account Manager | `[Native – Tier-gated]` for workflow creation (V-03). Manual creation is `[Native]`. |
| Client Onboarding | **Kickoff Scheduled** | A kickoff meeting is booked with the client. | The kickoff meeting is held. | Meeting logged | Account Manager | `[Native]` |
| Client Onboarding | **Setup in Progress** | Kickoff held. Access, tracking, accounts, and initial deliverables are being set up. | All setup items complete and delivery is live. | None | Account Manager with Delivery Specialists | `[Native]` |
| Client Onboarding | **Live - Onboarding Complete** | Delivery is live. | None (closed stage). | Closed date (system) | Account Manager | `[Native]` |

Stage-level required ticket properties are not used. The handover data lives on the deal.

### DEC-05 fallback if Service Hub Professional is not available after the trial

If workflow ticket creation is not available (V-03), WF-07 does this instead:
1. Creates a task for the Account Manager: "Create onboarding ticket for <deal>".
2. Sends an internal notification to the Account Manager and the Sales Manager.
3. The Account Manager (or the CRM Admin) creates the ticket manually from the deal record, with the same naming convention.

All reports (R-17) and the lists continue to work because the ticket pipeline and manual ticket creation do not depend on that tier.

---



---


## 4. Lists and segments

# Section H — Lists and Segmentation

### H.0 Rules for every list

| Topic | Rule |
|---|---|
| Naming | `L-01 \| Active Leads`. The ID and exact name from the registry (C.8). |
| Filter logic | In HubSpot's list builder, filters inside one group are joined by AND. Separate groups are joined by OR. `[Verify]` the group wording in your list builder. "Group" below means one OR-branch. |
| Exclusion | HubSpot has no separate exclusion box. An exclusion is a filter such as "is not member of L-14" that must be repeated inside **every** OR group. |
| Option values | Filter values use the exact dropdown labels from Section C. |
| Active vs static | Active lists update as records change. Static lists are fixed snapshots. |
| Relative dates | Filters such as "is more than 14 days ago" depend on HubSpot re-evaluating date filters in lists. `[Verify]` (V-23). |
| Association filters | Filters such as "associated company is unknown" are `[Verify]` (V-24). |

### Part 3 additions to the Verification Register

| ID | Claim | Result | Impact |
|---|---|---|---|
| V-23 | List filters with relative dates ("more than N days ago") update automatically. | `[Verify]` | L-09, L-10 |
| V-24 | A contact list can filter on "associated company is unknown". | `[Verify]` | L-07, WF-03 and WF-09 association checks |
| V-25 | A contact import can add the imported records to a new list. | `[Verify]` | L-13 |
| V-26 | Gmail and Google Calendar connect per user from HubSpot's integration or connected-account settings. The exact menu path and the tier for each feature are not confirmed. | `[Verify]` | J.2 |
| V-27 | The meetings tool (booking links) works with Google Calendar on your tier, and what happens when a booker is an unknown contact. | `[Verify]` | SOP-03, J.2 |
| V-28 | Private app access tokens and scopes are the way to authenticate API calls from external tools. Scope names are not confirmed. | `[Verify]` in HubSpot's developer docs | J.5 (future) |
| V-29 | A native WhatsApp connection exists on your tier. | Not assumed. A pricing page mentions a WhatsApp integration for chat, with a monthly message cap, but the product and tier were not confirmed. | J.4 (future) |

### H.1 Contact lists

### L-01 | Active Leads

| Attribute | Specification |
|---|---|
| Purpose | Every lead a rep is currently working. Rep daily view and the denominator for workload checks. |
| Object | Contact |
| Type | Active |
| Inclusion | One group (AND): Lifecycle stage is Lead; Lead Status is any of New, Attempted to Contact, Connected; Contact owner is known. |
| Exclusion | In the same group: is not member of L-14. |
| Depends on it | Rep daily routine (SOP-05). D-02. |

### L-02 | Unassigned New Leads

| Attribute | Specification |
|---|---|
| Purpose | Leads without an owner. Should be empty. The Sales Manager checks it daily. |
| Object | Contact |
| Type | Active |
| Inclusion | One group (AND): Lifecycle stage is Lead; Lead Status is New; Contact owner is unknown. |
| Exclusion | Is not member of L-14. |
| Depends on it | WF-02 failure follow-up (SOP-04). D-02. |

### L-03 | SLA Breached Leads

| Attribute | Specification |
|---|---|
| Purpose | Leads whose 4-hour first-contact SLA was missed and who have still not been contacted. |
| Object | Contact |
| Type | Active |
| Inclusion | One group (AND): First Contact SLA Status is Breached; Lead Status is New. |
| Exclusion | Is not member of L-14. |
| Depends on it | WF-04 output. D-02. SOP-04. |

### L-04 | Nurture – Bad Timing

| Attribute | Specification |
|---|---|
| Purpose | Real prospects parked for later contact. Source for re-engagement. |
| Object | Contact |
| Type | Active |
| Inclusion | One group (AND): Lifecycle stage is Lead; Lead Status is Bad Timing. |
| Exclusion | Is not member of L-14. |
| Depends on it | WF-08 output. SOP-10. |

### L-05 | Unqualified Leads

| Attribute | Specification |
|---|---|
| Purpose | Leads dropped from the funnel. Audit that each has a reason. |
| Object | Contact |
| Type | Active |
| Inclusion | One group (AND): Lifecycle stage is Lead; Lead Status is Unqualified. |
| Exclusion | Is not member of L-14. |
| Depends on it | R-18 (the report filters on the property, not this list). WF-09 check 3. |

### L-06 | Contacts Missing Required Data

| Attribute | Specification |
|---|---|
| Purpose | Contacts that break the data standards. The CRM Admin clears it weekly. |
| Object | Contact |
| Type | Active |
| Inclusion | Four OR groups. Each group starts with: Lifecycle stage is any of Lead, Sales Qualified Lead, Opportunity. Group 1 adds: Lead Source is unknown. Group 2 adds: Contact owner is unknown. Group 3 adds: Primary Service Interest is unknown. Group 4 replaces the lifecycle filter with: Lead Status is Unqualified; and adds: Disqualification Reason is unknown. |
| Exclusion | Add "is not member of L-14" to every group. |
| Depends on it | R-16. WF-09 (same defects). |

### L-07 | Free-Email Leads – Company Review

| Attribute | Specification |
|---|---|
| Purpose | Leads with a free-email address and no company, which would fail WF-03's company check. |
| Object | Contact |
| Type | Active |
| Inclusion | Four OR groups, one per domain: Email contains `@gmail.com`; `@yahoo.com`; `@hotmail.com`; `@outlook.com`. Each group also has: Lifecycle stage is any of Lead, Sales Qualified Lead; Associated company is unknown `[Verify]` (V-24). |
| Exclusion | Add "is not member of L-14" to every group. |
| Depends on it | SOP-02. WF-03 hard check 5. Add domains to the list as you see them. |

### L-12 | Duplicate Review Queue

| Attribute | Specification |
|---|---|
| Purpose | Contacts suspected to be duplicates, waiting for the CRM Admin to merge. |
| Object | Contact |
| Type | **Static** (records are added by hand when suspected) |
| Inclusion | None. A rep or the CRM Admin adds records manually (Section L, duplicate management). |
| Exclusion | None. |
| Depends on it | Section L monthly routine. |

### L-13 | Test Data – Remove Before Go-Live

| Attribute | Specification |
|---|---|
| Purpose | Marks the sample records so you can delete them before real use. |
| Object | Contact |
| Type | **Static** |
| How it is filled | All sample contacts use an email ending `.example.com` (convention in Section N). Create the list from the import if the import offers it `[Verify]` (V-25). Otherwise filter the contact index with Email contains `.example.com`, select all, and add them to this list. |
| Exclusion | None. L-13 does not suppress workflows, because sample records must run through them. |
| Depends on it | Go-live checklist (Section P). Sample companies, deals, and tickets carry the name prefix `TEST ` so you can find and delete them in the same way. |

### L-14 | Internal Staff Contacts

| Attribute | Specification |
|---|---|
| Purpose | Staff mailboxes. Used only to **suppress** workflows so staff never get leads, tasks, or SLA timers. |
| Object | Contact |
| Type | Active |
| Inclusion | One group: Email contains `@<AGENCY_DOMAIN>`. |
| Exclusion | None. |
| Depends on it | Suppression in WF-01, WF-02, WF-03, WF-04, WF-09. Exclusion filter in L-01 to L-07. |

### H.2 Deal lists

### L-08 | Open Deals

| Attribute | Specification |
|---|---|
| Purpose | All open opportunities. |
| Object | Deal |
| Type | Active |
| Inclusion | One group (AND): Pipeline is Agency Sales Pipeline; Deal stage is any of Discovery Scheduled, Discovery Completed, Proposal Sent, Negotiation. |
| Exclusion | None. |
| Depends on it | D-01, D-02, SOP-07. |

### L-09 | Stale Deals – 14+ Days Inactive

| Attribute | Specification |
|---|---|
| Purpose | The definition of "stale" (DEC-08). Reviewed weekly by the Sales Manager. |
| Object | Deal |
| Type | Active |
| Inclusion | One group (AND): the same two filters as L-08; Last Activity Date is more than 14 days ago `[Verify]` (V-23). |
| Exclusion | None. |
| Depends on it | WF-06 (same condition). R-14. SOP in I.12. |

### L-10 | Closed-Won Deals – Last 90 Days

| Attribute | Specification |
|---|---|
| Purpose | Recent wins, used to audit that each has a handover ticket. |
| Object | Deal |
| Type | Active |
| Inclusion | One group (AND): Pipeline is Agency Sales Pipeline; Deal stage is Closed Won; Close Date is less than 90 days ago `[Verify]` (V-23). |
| Exclusion | None. |
| Depends on it | WF-07 audit (I.12). R-08. |

### H.3 Company lists

### L-11 | Customer Companies

| Attribute | Specification |
|---|---|
| Purpose | Current clients. |
| Object | Company |
| Type | Active |
| Inclusion | One group (AND): Lifecycle stage is Customer. |
| Exclusion | In the same group: Type is not any of Partner, Vendor, Reseller. |
| Depends on it | R-17 context. Section L reviews. |

### H.4 List dependency summary

| List | Used by workflows | Used by reports or dashboards | Used by SOPs |
|---|---|---|---|
| L-01 | none | D-02 | SOP-05 |
| L-02 | none | D-02 | SOP-04 |
| L-03 | none | D-02 | SOP-04 |
| L-04 | none | none | SOP-10 |
| L-05 | none | none | I.12 |
| L-06 | none | R-16 | I.12 |
| L-07 | none | none | SOP-02 |
| L-08 | none | D-01, D-02 | SOP-07 |
| L-09 | none (WF-06 uses the same condition) | R-14 | I.12 |
| L-10 | none | none | I.12 |
| L-11 | none | none | I.12 |
| L-12 | none | none | Section L |
| L-13 | none | none | Section P |
| L-14 | WF-01, WF-02, WF-03, WF-04, WF-09 (suppression) | none | none |

Only L-14 is a hard dependency of workflows. Create it first (Section M).

---


## 5. Observed list sizes against expected sizes

The fictional dataset has hand-calculated expected list sizes (see [test-data/test-plan.md](../test-data/test-plan.md)). The Segments page ([screenshot 03](../assets/screenshots/03-segments-lists.png)) shows the following.

| List | Expected | Observed | Result |
|---|---|---|---|
| L-01 Active Leads | 4 | 4 | 🔎 |
| L-02 Unassigned New Leads | 1 | 0 | ⚠️ the lead was assigned an owner after import |
| L-03 SLA Breached Leads | 1 | 4 | ⚠️ see note |
| L-04 Nurture - Bad Timing | 2 | 0 | ⚠️ lifecycle and status differ from the fixture |
| L-05 Unqualified Leads | 1 | 1 | 🔎 |
| L-06 Contacts Missing Required Data | 2 | 8 | ⚠️ see note |
| L-07 Free-Email Leads | 1 | 1 | 🔎 |
| L-08 Open Deals | 4 | 4 | 🔎 |
| L-09 Stale Deals | 0 | 0 | 🔎 (consistent: no activity logged yet) |
| L-10 Closed-Won Deals, Last 90 Days | 2 | 2 | 🔎 |

**Note on the deviations.** The notifications panel ([screenshot 08](../assets/screenshots/08-management-dashboard-notifications.png)) shows owner assignments, task assignments and "new contact has assigned" messages shortly after the imports. This indicates the workflows were already active when the CSV files were imported, which the test conventions told the tester to avoid. WF-02 assigned owners (so L-02 emptied) and WF-04 moved unattended leads to Breached after its delay (so L-03 grew). The contact board also shows lifecycle values (one Marketing Qualified Lead, two Sales Qualified Leads) that are not in the fixture. The cause of those lifecycle values is **not confirmed** from the evidence. The lesson is recorded in [09](09-testing-and-qa.md) and [11](11-limitations-and-future-improvements.md).
