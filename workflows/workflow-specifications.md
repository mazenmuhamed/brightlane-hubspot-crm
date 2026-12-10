# Workflow Specifications

[README](../README.md) · [06 Workflows and automation](../docs/06-workflows-and-automation.md)

Complete specification of the nine workflows: objective, trigger, enrollment, suppression, re-enrollment, actions, branches, exceptions, failure handling, duplicate and loop prevention, and test scenarios. Each workflow uses the same 21-row template.

> **Status:** all nine workflows are **published** in the sandbox portal ([screenshot 04](../assets/screenshots/04-workflows-published.png)). Only WF-03's canvas has been inspected ([screenshot 05](../assets/screenshots/05-wf03-canvas.png)). The text below is the **design specification**. The portal may differ in details that the screenshots do not show. Test IDs (T-WF01-01 and so on) refer to the [test plan](../test-data/test-plan.md), and V-numbers refer to the Verification Register in the [full specification](../docs/implementation-specification.md).

| Workflow | Status in portal | Test cases |
|---|---|---|
| WF-01 Lead Intake and Normalization | ✅ published | T-WF01-01 to 05 |
| WF-02 Lead Assignment - Round Robin | ✅ published, 🔎 assignments observed | T-WF02-01 to 04 |
| WF-03 Lead Qualification - Validate and Convert | ✅ published, canvas inspected | T-WF03-01 to 07 |
| WF-04 First-Contact SLA Monitor | ✅ published, 🔎 Breached state observed | T-WF04-01 to 05 |
| WF-05 Deal Stage Task Builder | ✅ published | T-WF05-01 to 04 |
| WF-06 Deal Inactivity Escalation | ✅ published | T-WF06-01 to 04 |
| WF-07 Closed-Won Handover | ✅ published | T-WF07-01 to 05 |
| WF-08 Closed-Lost Handling | ✅ published, ⚠️ "needs review" | T-WF08-01 to 04 |
| WF-09 Data Quality Guard | ✅ published | T-WF09-01 to 05 |

## Conventions for all workflows

| Topic | Rule |
|---|---|
| Where | Automation → Workflows (path confirmed in HubSpot's docs). Create from scratch. |
| Naming | `WF-01 \| Lead Intake and Normalization \| v1`. Increment the version only when you change logic. |
| Placeholders | `<SALES_MANAGER>`, `<REP_1>`, `<REP_2>`, `<REP_3>`, `<ACCOUNT_MANAGER>`, `<CRM_ADMIN>`, `<GO_LIVE_DATE>`, `<AGENCY_DOMAIN>`. Replace them with real users, the date you go live, and your staff email domain. |
| "Unknown" | Means the property has no value. Use the filter "is unknown". |
| "Set only if blank" | HubSpot's Set property value action always overwrites. To set only when blank, put it inside an if/then branch whose condition is "property is unknown". |
| Enroll existing records | When you turn a workflow on, choose **No** (do not enroll existing records) unless a test says otherwise. `[Verify]` the prompt wording. |
| Failure notification | In each workflow's settings, turn on performance or failure notifications to `<CRM_ADMIN>`. `[Verify]` exact setting names. |
| Suppression | Contact-based workflows use list L-14 (Internal Staff Contacts: Email contains `@<AGENCY_DOMAIN>`). Other workflow types use unenrollment triggers (V-07). |
| Task due dates | The Create task action's due-date options are `[Verify]`. This document uses "due in N days". Where hours are needed, the design falls back to "due today". |
| Test IDs | Every test ID named here (for example T-WF01-01) is fully specified in Section N with exact data. |
| Business-hours | A-06. See WF-04 for the limitation (U-02). |

### Part 2 additions to the Verification Register

| ID | Claim | Result | Impact |
|---|---|---|---|
| V-15 | A browser cookie may cause a form submission to update the wrong existing contact. | Community reports only. `[Verify]` in your portal with T-F01-04. | F.4 |
| V-16 | Contact-based workflows can unenroll when a workflow goal is met or the record joins a suppression list. | Verified (V-07 source). | WF-04 uses a goal. All contact workflows use L-14. |
| V-17 | The Rotate record to owner action keeps one object in rotation at a time and retries others (V-02). | Verified. | WF-02 assignment under burst load is slower but safe. |
| V-18 | Create record action can set associations, and use personalization tokens or copy properties. | `[Verify]` | WF-03, WF-07 have fallbacks. |
| V-19 | Deal-based workflows can branch on associated contact properties and can set properties on associated contacts. | `[Verify]` | WF-07, WF-08 have fallbacks. |
| V-20 | Scheduled (Based on a schedule) enrollment triggers exist for deal workflows. V-07's source mentions recurring schedule triggers for non-contact workflows. Tier not confirmed. | `[Verify]` | WF-06 has a fallback. |
| V-21 | A workflow action failure does or does not stop later actions. | `[Verify]` | WF-03 design assumes later actions may still run. |
| V-22 | "Number of Associated Deals" (`num_associated_deals`) is a contact property usable in workflow branches. | `[Verify]` | WF-03 post-creation check. |

### Dependency and loop analysis

| Workflow | Triggers on | Writes | Can it re-trigger itself or another? |
|---|---|---|---|
| WF-01 | F-01 or F-02 submission; or Create date on or after `<GO_LIVE_DATE>` | `lifecyclestage`, `hs_lead_status`, `lead_source`, `primary_service_interest`, `monthly_budget_range`, `purchase_timeline`, `decision_maker_status` | Writes New and Lead, which are WF-02's trigger. Intended. Does not write its own triggers. |
| WF-02 | Lifecycle = Lead, Lead Status = New, owner unknown | `hubspot_owner_id`, `first_contact_sla_status` = Pending | Sets the owner and the SLA status that WF-04 needs. Its own trigger turns false once the owner is set. No loop. |
| WF-03 | Lead Status = Qualified | `lifecyclestage`, `hs_lead_status`, creates a deal | Writes Connected or Open Deal, never Qualified. No loop. |
| WF-04 | SLA status = Pending, Lead Status = New, Lifecycle = Lead | `first_contact_sla_status` = Met or Breached | Its trigger requires Pending, so it turns off its own trigger. No loop. |
| WF-05 | Deal stage entering an open stage | none | Writes nothing. |
| WF-06 | Open deal with no activity for 7 days | none | Writes nothing. |
| WF-07 | Deal stage = Closed Won | Creates a ticket. Sets contact and company `lifecyclestage` = Customer | Customer is not a trigger for any workflow. |
| WF-08 | Deal stage = Closed Lost | Contact `lifecyclestage`, `hs_lead_status` | Writes Lead with Bad Timing or Unqualified. None of those are triggers for WF-01 to WF-04 (they need New or Qualified). |
| WF-09 | Create date; Lifecycle = SQL; Lead Status = Unqualified | none (tasks only) | Writes nothing. |

Result: no circular dependency exists. Every chain moves one way (WF-01 → WF-02 → WF-04; WF-03 → deal workflows → WF-07 or WF-08).

---


---

## WF-01 — Lead Intake and Normalization

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-01 |
| 2 | Name | `WF-01 \| Lead Intake and Normalization \| v1` |
| 3 | Business objective | Every new contact starts with the same baseline fields, whatever the source. Existing contacts who resubmit a form are flagged to their owner. |
| 4 | Type and object | Contact-based workflow. `[Native – Tier-gated]` Professional (V-07). |
| 5 | Prerequisites | Properties in C.1 and C.2. Lead Status options (D.2). Forms F-01 and F-02. List L-14. Users `<SALES_MANAGER>`, `<CRM_ADMIN>`. |
| 6 | Enrollment triggers | OR: (A) Contact has filled out form F-01 or F-02. (B) Create date is on or after `<GO_LIVE_DATE>`. |
| 7 | Enrollment filters | None beyond the triggers. |
| 8 | Re-enrollment | ON for trigger A only. In the Re-enrollment tab add "Contact has filled out form F-01 or F-02". OFF for trigger B (V-07). |
| 9 | Exclusion and suppression | Suppression list L-14. |
| 10 | Step-by-step actions | See the numbered steps below. |
| 11 | If/then branches | Branch 1 (existing relationship), Branch 2 (parked lead), then sequential "only if blank" branches. |
| 12 | Delays | Step 1: delay 2 minutes so HubSpot finishes writing form properties and company association. |
| 13 | Property updates | `lifecyclestage` = Lead (only if unknown). `hs_lead_status` = New (only if unknown). `lead_source` = Website Form (only if unknown, and only for form-enrolled contacts). `primary_service_interest` = Not Sure Yet (only if unknown). `monthly_budget_range` = Not Disclosed (only if unknown). `purchase_timeline` = Unknown (only if unknown). `decision_maker_status` = Unknown (only if unknown). |
| 14 | Record assignment | None. WF-02 assigns. |
| 15 | Internal notifications | For branches 1 and 2: in-app and email notification to the contact owner (or `<SALES_MANAGER>` if no owner): "Existing contact {name} submitted a website form." |
| 16 | Task creation | Branches 1 and 2: task for the contact owner (or `<SALES_MANAGER>`): "Review resubmission from {name}", due today, priority Medium. |
| 17 | Failure and exception handling | Failure notification to `<CRM_ADMIN>`. WF-09 catches any contact still without Lead Status after one day. |
| 18 | Duplicate prevention | No record-creating action. Contacts dedupe by email (V-06). Every set is "only if blank", so a re-run changes nothing. |
| 19 | Expected outcome | A new form lead has Lifecycle = Lead, Lead Status = New, `lead_source` = Website Form, and the four defaults. A returning contact keeps their data and the owner gets a task. |
| 20 | Test scenarios | T-WF01-01 new F-02 lead. T-WF01-02 manual contact with no source. T-WF01-03 resubmission by an Opportunity contact. T-WF01-04 resubmission by an Unqualified lead. T-WF01-05 staff contact is suppressed. |
| 21 | Acceptance criteria | 100% of new form contacts carry all baseline values within 5 minutes. No existing value changes on resubmission. The owner gets exactly one task per resubmission. L-14 contacts are never enrolled. |

**Steps**
1. Delay 2 minutes.
2. If/then **Branch 1**: Lifecycle stage is any of Sales Qualified Lead, Opportunity, Customer. If yes:
   1. Create task for contact owner (owner unknown → `<SALES_MANAGER>`): "Review resubmission from {{contact name}}".
   2. Send internal notification to the same user.
   3. End.
3. If no, if/then **Branch 2**: Lead Status is any of Unqualified, Bad Timing. If yes:
   1. Create task for contact owner (unknown → `<SALES_MANAGER>`): "Parked lead {{contact name}} resubmitted a form".
   2. Send internal notification to the same user.
   3. End. (No status change, DEC-10.)
4. Otherwise (a normal Lead or a new contact), run these in series, each as an if/then whose "yes" branch performs the set:
   1. Lifecycle stage is unknown → Set Lifecycle stage = Lead.
   2. Lead Status is unknown → Set Lead Status = New.
   3. Lead Source is unknown AND Contact has filled out F-01 or F-02 → Set Lead Source = Website Form.
   4. Primary Service Interest is unknown → Set to Not Sure Yet.
   5. Monthly Budget Range is unknown → Set to Not Disclosed.
   6. Purchase Timeline is unknown → Set to Unknown.
   7. Decision Maker Status is unknown → Set to Unknown.

---

## WF-02 — Lead Assignment – Round Robin

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-02 |
| 2 | Name | `WF-02 \| Lead Assignment - Round Robin \| v1` |
| 3 | Business objective | Assign every new lead to a rep within minutes, share leads equally, and never leave a lead without an owner. |
| 4 | Type and object | Contact-based. `[Native – Tier-gated]` The Rotate record to owner action needs paid Sales or Service Hub Professional or Enterprise seats for the rotated users (V-02). |
| 5 | Prerequisites | WF-01. Three rep users with active, accepted accounts and paid seats (U-05, test in Phase 1). `<SALES_MANAGER>` as fallback. |
| 6 | Enrollment triggers | Lifecycle stage is Lead AND Lead Status is New AND Contact owner is unknown. |
| 7 | Enrollment filters | Same as the triggers. |
| 8 | Re-enrollment | OFF. A lead is assigned once. A manager reassigns manually. |
| 9 | Exclusion and suppression | List L-14. |
| 10 | Step-by-step actions | See below. |
| 11 | If/then branches | One: did the rotation produce an owner? |
| 12 | Delays | 1 minute after the rotate action so the owner value is written before it is tested. |
| 13 | Property updates | `hubspot_owner_id` (by rotation, or `<SALES_MANAGER>` as fallback). `first_contact_sla_status` = Pending. |
| 14 | Record assignment | Rotate record to owner. Owner property: Contact owner. Assign to specific users: `<REP_1>`, `<REP_2>`, `<REP_3>`. HubSpot's default distribution for contacts is equal distribution between the selected users (V-02). Overwrite if object has an existing owner: **No**. Fallback owner: `<SALES_MANAGER>` (set in step 4). |
| 15 | Internal notifications | Success: in-app and email to the new owner with name, company, source, service interest, and record link. Failure: to `<SALES_MANAGER>` and `<CRM_ADMIN>`. |
| 16 | Task creation | Failure branch only: task for `<SALES_MANAGER>`: "Assign lead manually: {{contact name}}", due today. (The first-contact task is created by WF-04.) |
| 17 | Failure and exception handling | If no eligible user exists or all are away, no owner is assigned (V-02). The fallback branch handles it. Burst load: HubSpot rotates one record at a time and retries the others (V-17), so assignment is slower but not lost. |
| 18 | Duplicate prevention | Overwrite existing owner = No. Re-enrollment OFF. |
| 19 | Expected outcome | Within about 2 to 5 minutes of creation, every lead has an owner, and the three reps hold equal shares over time. |
| 20 | Test scenarios | T-WF02-01 three leads rotate across three reps. T-WF02-02 all reps unavailable → fallback. T-WF02-03 pre-owned contact keeps its owner. T-WF02-04 staff contact suppressed. |
| 21 | Acceptance criteria | 95% of leads owned within 5 minutes. 0 leads left without an owner after 15 minutes. Any 3 consecutive leads go to 3 different reps in a fresh test. |

**Steps**
1. Rotate record to owner (settings in row 14).
2. Delay 1 minute.
3. If/then: Contact owner is known?
4. **No branch:** Set Contact owner = `<SALES_MANAGER>`. Create task for `<SALES_MANAGER>`. Send internal notification to `<SALES_MANAGER>` and `<CRM_ADMIN>`: "Rotation failed for {{contact name}}".
5. **Yes branch:** Set `first_contact_sla_status` = Pending. Send internal notification to the contact owner.
6. (After either branch, for the fallback case also set `first_contact_sla_status` = Pending.)

---

## WF-03 — Lead Qualification – Validate and Convert

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-03 |
| 2 | Name | `WF-03 \| Lead Qualification - Validate and Convert \| v1` |
| 3 | Business objective | Enforce one qualification standard. A lead the rep marks Qualified becomes an SQL with a correctly built deal, or is sent back with a task. |
| 4 | Type and object | Contact-based. `[Native – Tier-gated]` Professional. The Create record action creates the deal `[Verify]` V-18. |
| 5 | Prerequisites | C.2 qualification properties. Agency Sales Pipeline (E.1). Deal custom properties (C.5). Section D.4 rules. |
| 6 | Enrollment triggers | Lead Status is Qualified AND Lifecycle stage is Lead. |
| 7 | Enrollment filters | Same. A Customer or an existing Opportunity is never enrolled (expansion deals are created manually, SOP in Section I). |
| 8 | Re-enrollment | ON. Re-enrollment trigger: Lead Status is Qualified. This lets a lead sent back to Connected be re-qualified later (V-07). |
| 9 | Exclusion and suppression | List L-14. |
| 10 | Step-by-step actions | See below. |
| 11 | If/then branches | Pre-check (owner), Hard checks, then post-creation verification. |
| 12 | Delays | 2 minutes after deal creation before verification. |
| 13 | Property updates | Pass: `lifecyclestage` = Sales Qualified Lead, then = Opportunity. `hs_lead_status` = Open Deal. Fail: `hs_lead_status` = Connected. |
| 14 | Record assignment | Deal owner = contact owner. If the contact owner is unknown, set the contact owner to `<SALES_MANAGER>` first. |
| 15 | Internal notifications | Pass: to the deal owner: "New deal created: {{deal name}}". Fail: to the contact owner: "Qualification incomplete for {{contact name}}". Creation problem: to `<CRM_ADMIN>`. |
| 16 | Task creation | Fail: task for the contact owner with the checklist (below). Soft warnings: task per warning. Creation problem: task for `<CRM_ADMIN>`. |
| 17 | Failure and exception handling | If the deal count check fails, the contact is set back to Connected and `<CRM_ADMIN>` is told. WF-09 catches any contact stuck at SQL for a day. `[Verify]` V-21 for what happens after a failed action. |
| 18 | Duplicate prevention | Enrollment requires Lifecycle = Lead, so a contact with an open deal (Opportunity) cannot create a second deal. Lead Status = Open Deal blocks re-qualification. |
| 19 | Expected outcome | A valid Qualified lead becomes Opportunity with one deal in Discovery Scheduled, owner set, and associations in place. An invalid one is returned to Connected with a clear task. |
| 20 | Test scenarios | T-WF03-01 full pass. T-WF03-02 fail on budget. T-WF03-03 fail on missing company. T-WF03-04 soft warnings only. T-WF03-05 re-qualify after fixing. T-WF03-06 Customer is not enrolled. T-WF03-07 duplicate prevention. |
| 21 | Acceptance criteria | Exactly one deal per successful qualification. 0 deals created when a hard check fails. Failed leads are back at Connected within 5 minutes with a task. |

**Hard checks** (all must be true)
1. `monthly_budget_range` is any of $1,500-$3,000; $3,000-$7,500; $7,500-$15,000; $15,000+.
2. `decision_maker_status` is any of Decision Maker; Influencer.
3. `purchase_timeline` is any of Within 30 days; 1-3 months; 3-6 months.
4. `primary_service_interest` is known and is none of Not Sure Yet.
5. The contact has an associated company `[Verify]` the association filter.

**Steps**
1. If/then: Contact owner is unknown → Set Contact owner = `<SALES_MANAGER>`.
2. If/then: all five hard checks true?
3. **No branch (fail):**
   1. Set Lead Status = Connected.
   2. Create task for the contact owner: "Qualification incomplete: {{contact name}}. Confirm: monthly budget of at least $1,500, decision-maker or influencer, timeline within 6 months, a specific service, and an associated company. Then set Lead Status = Qualified again."
   3. Send internal notification to the contact owner.
   4. End.
4. **Yes branch (pass):**
   1. Set Lifecycle stage = Sales Qualified Lead.
   2. If/then: Company Number of Employees is unknown or below 5 or above 200 → create task for the contact owner: "Warning: company size unconfirmed or outside 5-200".
   3. If/then: Next activity date is unknown → create task for the contact owner: "Warning: no discovery meeting booked".
   4. Create record: Deal. Deal name: "{{company name}} - {{primary service interest}}" `[Verify]` tokens. Pipeline: Agency Sales Pipeline. Deal stage: Discovery Scheduled. Deal owner: Contact owner. Deal type: New Business. Primary Service: copy from the contact `[Verify]`; if copying is not supported, leave blank (it is required at Discovery Completed). Associate with the enrolled contact and the contact's company `[Verify]`.
   5. Delay 2 minutes.
   6. If/then: Number of Associated Deals is greater than 0 `[Verify]` V-22?
      - Yes: Set Lead Status = Open Deal. Set Lifecycle stage = Opportunity. Send notification to the deal owner.
      - No: Set Lead Status = Connected. Create task for `<CRM_ADMIN>`: "Deal creation failed for {{contact name}}". Send notification to `<CRM_ADMIN>`.
5. Known limit: for a lead who already had an earlier lost deal, the count check can pass even if the new deal failed. This is rare. WF-09 and test T-WF03-07 cover it.

---

## WF-04 — First-Contact SLA Monitor

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-04 |
| 2 | Name | `WF-04 \| First-Contact SLA Monitor \| v1` |
| 3 | Business objective | Create the first-contact task, measure the 4-hour SLA, escalate misses, and remind the rep to follow up stalled leads. |
| 4 | Type and object | Contact-based. `[Native – Tier-gated]` Professional. |
| 5 | Prerequisites | WF-02 sets owner and `first_contact_sla_status`. Users `<SALES_MANAGER>`. |
| 6 | Enrollment triggers | `first_contact_sla_status` is Pending AND Lead Status is New AND Lifecycle stage is Lead AND Contact owner is known. |
| 7 | Enrollment filters | Same. |
| 8 | Re-enrollment | OFF. |
| 9 | Exclusion and suppression | L-14. Workflow goal: Lead Status is any of Qualified, Open Deal, Unqualified, Bad Timing OR Lifecycle stage is not Lead. Records meeting the goal are removed (V-16). |
| 10 | Step-by-step actions | See below. |
| 11 | If/then branches | SLA check, then two follow-up checks. |
| 12 | Delays | 4 hours (elapsed, see limitation). Then 3 days. Then 4 days. |
| 13 | Property updates | `first_contact_sla_status` = Met or Breached. |
| 14 | Record assignment | None. Tasks go to the contact owner. Escalations go to `<SALES_MANAGER>`. |
| 15 | Internal notifications | SLA breach: to the owner and `<SALES_MANAGER>`. Day-7 stall: to `<SALES_MANAGER>`. |
| 16 | Task creation | Immediately: "Contact new lead {{contact name}} (SLA 4 hours)", priority High, due today. On breach: task for `<SALES_MANAGER>`. At day 3 and day 7: follow-up tasks. |
| 17 | Failure and exception handling | Failure notification to `<CRM_ADMIN>`. If the owner is removed mid-flow, tasks go unassigned; WF-09 flags unowned Leads. |
| 18 | Duplicate prevention | Re-enrollment OFF. Enrollment requires Pending, which is changed to Met or Breached after 4 hours. |
| 19 | Expected outcome | Each lead has a first-contact task. R-12 shows Met or Breached. Stalled leads trigger reminders at day 3 and day 7. |
| 20 | Test scenarios | T-WF04-01 rep acts within 4 hours → Met. T-WF04-02 no action → Breached with escalation. T-WF04-03 goal met early removes the lead. T-WF04-04 day-3 reminder. T-WF04-05 day-7 manager escalation. |
| 21 | Acceptance criteria | Every new owned lead gets a task. Met and Breached values are correct in every test. Escalations fire only on real misses. |

**Steps**
1. Create task for the contact owner: "Contact new lead {{contact name}} (SLA 4 hours)", priority High, due today.
2. Delay 4 hours.
3. If/then: Lead Status is still New?
   - Yes: Set `first_contact_sla_status` = Breached. Notify the owner and `<SALES_MANAGER>`. Create task for `<SALES_MANAGER>`: "SLA breached: {{contact name}}".
   - No: Set `first_contact_sla_status` = Met.
4. Delay 3 days.
5. If/then: Lead Status is any of Attempted to Contact, Connected AND Last Activity Date is more than 3 days ago → Create task for the contact owner: "Follow up lead {{contact name}}".
6. Delay 4 days.
7. If/then: same condition with more than 7 days → Create task for `<SALES_MANAGER>` and send notification: "Lead {{contact name}} stalled 7+ days".

**Known limitation (U-02).** The 4 hours are elapsed hours, not business hours. A lead created at 17:30 can be marked Breached overnight. Treat R-12 results outside business hours with care. If you confirm that HubSpot offers a delay restricted to business hours `[Verify]`, replace step 2 with it and record the change in V-12.

**Why Lead Status and not Last Contacted decides "Met".** A rep who contacts a lead must also set Attempted to Contact (SOP, Section I). This keeps the check to one reliable property.

---

## WF-05 — Deal Stage Task Builder

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-05 |
| 2 | Name | `WF-05 \| Deal Stage Task Builder \| v1` |
| 3 | Business objective | Give the rep the next expected task each time a deal enters an open stage. |
| 4 | Type and object | Deal-based. `[Native – Tier-gated]` Professional. |
| 5 | Prerequisites | Agency Sales Pipeline and its stages. `<SALES_MANAGER>`. |
| 6 | Enrollment triggers | Pipeline is Agency Sales Pipeline AND Deal stage is any of Discovery Scheduled, Discovery Completed, Proposal Sent, Negotiation. |
| 7 | Enrollment filters | Same. |
| 8 | Re-enrollment | ON. Add four separate re-enrollment triggers, one per stage: "Deal stage is Discovery Scheduled", "...Discovery Completed", "...Proposal Sent", "...Negotiation". One trigger per stage makes each move a change from not matching to matching (V-07). `[Verify]` with T-WF05-02. |
| 9 | Exclusion and suppression | Unenrollment trigger: Deal stage is any of Closed Won, Closed Lost (cancels pending steps). |
| 10 | Step-by-step actions | Branch on the current stage, create one task. |
| 11 | If/then branches | Four stage branches, plus an owner-unknown pre-check. |
| 12 | Delays | None. |
| 13 | Property updates | None. |
| 14 | Record assignment | Tasks go to the deal owner. If the deal owner is unknown, to `<SALES_MANAGER>`. |
| 15 | Internal notifications | None (tasks are the reminder). |
| 16 | Task creation | See the table below. |
| 17 | Failure and exception handling | Failure notification to `<CRM_ADMIN>`. |
| 18 | Duplicate prevention | One task per stage entry. A deal moved back and forth creates one task per entry, which is intended. |
| 19 | Expected outcome | Each stage entry creates the one task defined for it. |
| 20 | Test scenarios | T-WF05-01 each stage creates its task. T-WF05-02 stage change re-enrolls. T-WF05-03 closing the deal cancels pending steps. T-WF05-04 no owner. |
| 21 | Acceptance criteria | Exactly one correctly named task per stage entry, owned by the deal owner and due on the stated day. |

| Stage | Task title | Due | Priority |
|---|---|---|---|
| Discovery Scheduled | Prepare for discovery call: {{deal name}} | In 1 day | Medium |
| Discovery Completed | Send proposal: {{deal name}} | In 2 days | High |
| Proposal Sent | Follow up on proposal: {{deal name}} | In 3 days | High |
| Negotiation | Confirm decision date and next steps: {{deal name}} | In 3 days | High |

---

## WF-06 — Deal Inactivity Escalation

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-06 |
| 2 | Name | `WF-06 \| Deal Inactivity Escalation \| v1` |
| 3 | Business objective | Prompt the rep at 7 days of no activity and escalate to the Sales Manager at 14 days. Defines "stale" (DEC-08). |
| 4 | Type and object | Deal-based. `[Native – Tier-gated]` Professional. Schedule-based enrollment is `[Verify]` (V-20). |
| 5 | Prerequisites | L-09 (same definition). `<SALES_MANAGER>`. |
| 6 | Enrollment triggers | Pipeline is Agency Sales Pipeline AND Deal stage is any of Discovery Scheduled, Discovery Completed, Proposal Sent, Negotiation AND Last Activity Date is more than 7 days ago. `[Verify]` V-13: whether HubSpot re-evaluates a relative-date trigger by itself. If not, use the fallback below. |
| 7 | Enrollment filters | Same. |
| 8 | Re-enrollment | ON. Trigger: "Last Activity Date is more than 7 days ago". A deal re-enrolls only after activity is logged and then 7 days pass again (V-07). |
| 9 | Exclusion and suppression | Unenrollment trigger: Deal stage is any of Closed Won, Closed Lost. |
| 10 | Step-by-step actions | See below. |
| 11 | If/then branches | One: still inactive at 14 days? |
| 12 | Delays | 7 days. |
| 13 | Property updates | None. |
| 14 | Record assignment | Task to the deal owner. Escalation to `<SALES_MANAGER>`. |
| 15 | Internal notifications | Day 7: in-app to the deal owner. Day 14: email to `<SALES_MANAGER>`. |
| 16 | Task creation | Day 7: "Log next step for {{deal name}} (no activity 7 days)" due today. Day 14: for `<SALES_MANAGER>`: "Review stale deal {{deal name}} with {{deal owner}}", due in 2 days. |
| 17 | Failure and exception handling | Failure notification to `<CRM_ADMIN>`. |
| 18 | Duplicate prevention | Re-enrollment only after fresh activity. No daily repeats. |
| 19 | Expected outcome | Idle deals get exactly one rep reminder at 7 days and one manager escalation at 14 days. |
| 20 | Test scenarios | T-WF06-01 7-day reminder. T-WF06-02 14-day escalation. T-WF06-03 activity logged during the delay removes the escalation. T-WF06-04 closed deal is excluded. |
| 21 | Acceptance criteria | One reminder at day 7 and one escalation at day 14 per idle period. No reminders on closed deals. L-09 and the escalated deals match. |

**Steps**
1. Create task for the deal owner and send an in-app notification (see row 16).
2. Delay 7 days.
3. If/then: Deal stage is still any open stage AND Last Activity Date is more than 14 days ago?
   - Yes: Send email to `<SALES_MANAGER>`. Create task for `<SALES_MANAGER>`.
   - No: End.

**Fallback if V-13 fails.** Use enrollment on stage entry (the same four per-stage re-enrollment triggers as WF-05) and begin at step 2 with a 7-day delay, then branch on "Last Activity Date is more than 7 days ago" to create the rep task, delay 7 more days, and branch on 14 days. Coverage is weaker (it checks once per stage entry), so also review L-09 weekly (Section I).

---

## WF-07 — Closed-Won Handover

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-07 |
| 2 | Name | `WF-07 \| Closed-Won Handover \| v1` |
| 3 | Business objective | Hand every won client to delivery within one business day with a complete, standard handover. |
| 4 | Type and object | Deal-based. Ticket creation by workflow is `[Native – Tier-gated]` Service Hub Professional or Enterprise (V-03). Fallback in step 4. |
| 5 | Prerequisites | Client Onboarding pipeline (E.2). `<ACCOUNT_MANAGER>`. Deal handover properties. |
| 6 | Enrollment triggers | Pipeline is Agency Sales Pipeline AND Deal stage is Closed Won. |
| 7 | Enrollment filters | Same. |
| 8 | Re-enrollment | OFF. A re-closed deal does not create a second ticket. The Sales Manager creates a ticket manually if a deal was truly reopened and re-won. |
| 9 | Exclusion and suppression | None needed. |
| 10 | Step-by-step actions | See below. |
| 11 | If/then branches | Handover completeness check. Ticket-creation availability (fallback). |
| 12 | Delays | None. |
| 13 | Property updates | Associated contacts and company: Lifecycle stage = Customer `[Verify]` V-19 (HubSpot's own association rule should also do this). |
| 14 | Record assignment | Ticket owner = `<ACCOUNT_MANAGER>`. |
| 15 | Internal notifications | To `<ACCOUNT_MANAGER>`, `<SALES_MANAGER>`, and the deal owner: "Deal won: {{deal name}}. Handover ticket created." If handover fields are incomplete, the message says INCOMPLETE. |
| 16 | Task creation | Account Manager: "Review handover and schedule kickoff for {{deal name}}", due in 1 day. If incomplete: deal owner: "Complete handover fields on {{deal name}}", due today. |
| 17 | Failure and exception handling | The ticket is created even when fields are incomplete, so a handover is never lost. Failure notification to `<CRM_ADMIN>`. |
| 18 | Duplicate prevention | Re-enrollment OFF. Section N test T-WF07-04 checks one ticket per won deal. |
| 19 | Expected outcome | One ticket per won deal, owned by the Account Manager, associated with the deal, company, and contact, plus a task and a notification. |
| 20 | Test scenarios | T-WF07-01 complete handover. T-WF07-02 incomplete handover fields. T-WF07-03 fallback with no ticket-creation tier. T-WF07-04 no duplicate ticket on re-close. T-WF07-05 contact becomes Customer. |
| 21 | Acceptance criteria | 100% of won deals have one ticket within 5 minutes (or the manual-fallback task). Ticket name follows the convention. Associations are correct. |

**Steps**
1. If/then: `handover_scope_summary` is known AND `kickoff_target_date` is known AND Amount is known?
   - Yes: continue at step 2 with complete = true.
   - No: Create task for the deal owner: "Complete handover fields on {{deal name}}", due today. Send notification to `<SALES_MANAGER>`. Continue at step 2 with incomplete = true.
2. Create ticket (when available): Ticket name "Onboarding - {{company name}} - {{primary service}}" `[Verify]` tokens. Pipeline Client Onboarding. Ticket status New Handover. Owner `<ACCOUNT_MANAGER>`. Priority Medium. Description "Handover for deal {{deal name}}. Open the deal for scope, KPIs, and kickoff target date." Prefix the description with "INCOMPLETE HANDOVER." in the incomplete path. Associate with the deal, company, and contacts `[Verify]` V-18.
3. Create task for `<ACCOUNT_MANAGER>` (row 16). Send notification (row 15).
4. **Fallback when workflow ticket creation is unavailable:** replace step 2 with a task for `<ACCOUNT_MANAGER>`: "Create onboarding ticket for {{deal name}}", due in 1 day. The Account Manager (or `<CRM_ADMIN>`) creates the ticket manually from the deal with the same name and fields. Record the choice in U-01.
5. Set associated contacts' and company's Lifecycle stage = Customer `[Verify]` V-19.

---

## WF-08 — Closed-Lost Handling

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-08 |
| 2 | Name | `WF-08 \| Closed-Lost Handling \| v1` |
| 3 | Business objective | Make every lost deal produce a recorded reason, a correct contact status, and a nurture task, so lost leads do not pollute the Opportunity count or get forgotten. |
| 4 | Type and object | Deal-based. `[Native – Tier-gated]` Professional. Acting on associated contacts is `[Verify]` (V-19). |
| 5 | Prerequisites | Closed Lost Reason options (E.1). Lead Status options (D.2). |
| 6 | Enrollment triggers | Pipeline is Agency Sales Pipeline AND Deal stage is Closed Lost. |
| 7 | Enrollment filters | Same. |
| 8 | Re-enrollment | OFF. |
| 9 | Exclusion and suppression | None. |
| 10 | Step-by-step actions | See below. |
| 11 | If/then branches | Reason known? Then reason-based branches. |
| 12 | Delays | None. |
| 13 | Property updates | On associated contacts whose Lifecycle is Opportunity `[Verify]` V-19: clear Lifecycle stage, then set Lifecycle stage = Lead (HubSpot needs the value cleared before an earlier stage is set, V-05). Lead Status per the table below. For Not a Fit: `disqualification_reason` = Outside Service Scope. |
| 14 | Record assignment | Tasks to the deal owner. |
| 15 | Internal notifications | If Amount is at least $15,000 (assumption A-12): email `<SALES_MANAGER>`: "Large deal lost: {{deal name}}, reason {{closed lost reason}}". If the reason is missing: to the deal owner. |
| 16 | Task creation | Per reason (table below). |
| 17 | Failure and exception handling | If the reason is unknown: task for the deal owner "Record lost reason", due today; the contact is set to Bad Timing as the default. If associated-contact actions are unsupported (V-19), the deal owner resets the contact manually (SOP, Section I). |
| 18 | Duplicate prevention | Re-enrollment OFF. |
| 19 | Expected outcome | Every lost deal has a reason, its contact is back to Lead with the right status, and a nurture task exists. |
| 20 | Test scenarios | T-WF08-01 each reason. T-WF08-02 missing reason. T-WF08-03 Customer contact is not reset. T-WF08-04 large deal alert. |
| 21 | Acceptance criteria | Contacts of lost deals have Lifecycle = Lead and the correct Lead Status within 5 minutes. No Customer is ever moved back. The nurture task exists with the correct due date. |

| Closed Lost Reason | Contact Lead Status | Nurture task | Due |
|---|---|---|---|
| Budget | Bad Timing | Re-check budget with {{contact name}} | 90 days |
| No Response | Bad Timing | One more outreach attempt | 60 days |
| Bad Timing | Bad Timing | Revisit timing with {{contact name}} | 90 days |
| Chose Competitor | Bad Timing | Check in near the competitor contract end | 180 days |
| In-House | Bad Timing | Check whether the in-house team still copes | 180 days |
| Not a Fit | Unqualified (`disqualification_reason` = Outside Service Scope) | None | n/a |

**Steps**
1. If/then: Closed Lost Reason is unknown? Yes → task for the deal owner "Record lost reason", then use the Bad Timing branch below. No → continue.
2. If/then on reason: Not a Fit → Unqualified branch. All others → Bad Timing branch (values in the table).
3. In each branch, for associated contacts with Lifecycle = Opportunity: clear Lifecycle stage; set Lifecycle stage = Lead; set Lead Status; (Unqualified branch) set `disqualification_reason`.
4. Create the nurture task for the deal owner (table).
5. If Amount is at least $15,000: send email to `<SALES_MANAGER>`.

---

## WF-09 — Data Quality Guard

| # | Item | Specification |
|---|---|---|
| 1 | ID | WF-09 |
| 2 | Name | `WF-09 \| Data Quality Guard \| v1` |
| 3 | Business objective | Catch records that missed the intake rules and create a task for the right person to fix them. It does not change data. |
| 4 | Type and object | Contact-based. `[Native – Tier-gated]` Professional. |
| 5 | Prerequisites | C.2 properties. Lists L-06, L-07. `<CRM_ADMIN>`. |
| 6 | Enrollment triggers | OR: (A) Create date is on or after `<GO_LIVE_DATE>`. (B) Lifecycle stage is Sales Qualified Lead. (C) Lead Status is Unqualified. |
| 7 | Enrollment filters | None beyond the triggers. |
| 8 | Re-enrollment | ON for triggers B and C only (V-07). OFF for A. |
| 9 | Exclusion and suppression | L-14. |
| 10 | Step-by-step actions | Delay, then five independent checks in series. |
| 11 | If/then branches | Five, listed below. |
| 12 | Delays | 1 day at the start (lets WF-01 to WF-04 finish first). |
| 13 | Property updates | None. |
| 14 | Record assignment | None. Tasks go to the contact owner. If the owner is unknown, to `<CRM_ADMIN>`. |
| 15 | Internal notifications | Check 2 and check 4 notify `<CRM_ADMIN>`. |
| 16 | Task creation | See the checks below. |
| 17 | Failure and exception handling | Failure notification to `<CRM_ADMIN>`. The workflow only creates tasks, so a failure never alters data. |
| 18 | Duplicate prevention | Does not create records. Possible duplicates are handled by L-12 and the monthly review (Section L). |
| 19 | Expected outcome | Records with missing or inconsistent data produce a task within one day. |
| 20 | Test scenarios | T-WF09-01 missing source. T-WF09-02 lead with no owner. T-WF09-03 Unqualified without a reason. T-WF09-04 stuck SQL. T-WF09-05 free email, no company. |
| 21 | Acceptance criteria | Each seeded defect creates exactly one task for the right person. Clean records create none. |

**Checks (run in order, each as its own if/then)**
1. Lead Source is unknown → Task: "Set Lead Source for {{contact name}}".
2. Lifecycle stage is Lead AND Contact owner is unknown → Task for `<CRM_ADMIN>`: "Assign owner to {{contact name}}", plus notification.
3. Lead Status is Unqualified AND Disqualification Reason is unknown → Task: "Add Disqualification Reason for {{contact name}}".
4. Lifecycle stage is Sales Qualified Lead (stuck for more than a day) → Task for `<CRM_ADMIN>`: "WF-03 did not finish for {{contact name}}", plus notification.
5. No associated company AND the contact is Lead or SQL → Task: "Associate a company with {{contact name}}" `[Verify]` association filter.

---

