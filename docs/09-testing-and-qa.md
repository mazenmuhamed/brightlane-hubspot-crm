# 09 · Testing and QA

[← 08 Reporting](08-reporting-and-dashboards.md) · [README](../README.md) · Next: [10 Implementation guide](10-implementation-guide.md)

## 1. Honest status

| Question                                         | Answer                                                                                      |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Is a test plan written?                          | ✅ 69 test cases, IDs fixed in advance                                                      |
| Were test data files prepared?                   | ✅ five import-ready CSVs in [`test-data/`](../test-data/)                                  |
| Was the test data imported?                      | ✅ visible in the contact board, lists and reports                                          |
| Were expected values checked against the portal? | 🔎 Yes, for reports and lists (section 3). This is a reconciliation of data, not a test run |

The reconciliation in section 3 is useful evidence that the data model, imports and eight reports work. It is **not** the same as passing the plan, and this repository does not claim it is.

## 2. Test strategy

| Layer                |  Count | What it proves                                                  |
| -------------------- | -----: | --------------------------------------------------------------- |
| Forms (T-F)          |      9 | Capture, duplicate handling, validation                         |
| Workflows (T-WF)     |     43 | Triggers, enrollment, suppression, re-enrollment, failure paths |
| Integrations (T-INT) |      5 | Gmail and Calendar logging, form embedding                      |
| Dashboards (T-DASH)  |      6 | Reports reconcile with the fixture                              |
| Permissions (T-PERM) |      6 | Least privilege per role                                        |
| **Total**            | **69** |                                                                 |

Conventions: fixture emails use `.example.com`, companies and deals carry a `TEST ` prefix, and time-based workflows are tested on a `TEST COPY` clone with short delays instead of waiting hours. Full case list: [`test-data/test-plan.md`](../test-data/test-plan.md).

## 3. Reconciliation of what was observed

(Detail in [05 CRM configuration](05-crm-configuration.md).) The pattern fits one explanation: the workflows were already published while the CSVs were imported, so WF-02 assigned owners and WF-04 marked leads as breached. The specification says to import with workflows off. This is a plausible cause, not a confirmed one.

### 3.2 Reports

Eight reports match to the value and four deviate. See [08 Reporting](08-reporting-and-dashboards.md) section 3.

### 3.3 What the deviations teach

| Lesson                                           | Test design consequence                                                          |
| ------------------------------------------------ | -------------------------------------------------------------------------------- |
| Imports trigger live workflows                   | Turn all workflows off before importing, or import first                         |
| Imports do not record lifecycle stage dates      | Funnel reports cannot be tested with imported data. Create stage changes by hand |
| Imported deals have Create date after Close date | Sales-cycle reports cannot be tested with imported deals                         |
| A 10-list active limit stopped the list build    | Build the staff-exclusion list first (L-14), then the rest                       |
| SLA workflows act within hours                   | Use `TEST COPY` clones with short delays                                         |

## 4. Unproven areas

| Area                          | Why it is unproven                                                                                              |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Forms F-01, F-02              | No form, embed or submission evidence                                                                           |
| Round-robin across three reps | Every record is owned by one user, so rotation cannot have been observed                                        |
| WF-05 to WF-09 behaviour      | Published, but no task, escalation or handover evidence. The ticket in the pipeline appears to come from import |
| Gmail, Calendar, Sheet        | No evidence                                                                                                     |
| Permissions                   | No second user, no role test                                                                                    |

## 5. Exit criteria (from the plan)

1. No open Critical or High defect.
2. All 69 tests have a status, with a written reason for Blocked or Accepted exception.
3. Every `[Verify]` item has a result or an explicit decision to keep the fallback.
4. Dashboards D-01 and D-02 reconcile with the expected numbers.

Current position: criterion 1 has no defect log, criterion 2 is 0 of 69, criterion 4 is 8 of 12 reports reconciled. **Exit criteria are not met.**

## 6. Log templates

| Test log column              | Use                                     |
| ---------------------------- | --------------------------------------- |
| Test ID, date, tester        | Who ran it and when                     |
| Actual result                | What happened, with a screenshot name   |
| Status                       | Pass, Fail, Blocked, Accepted exception |
| Verification Register update | V-ID and result                         |

| Defect log column        | Use                         |
| ------------------------ | --------------------------- |
| Defect ID                | D-001 and up                |
| Test ID                  | The failing test            |
| Description and severity | Critical, High, Medium, Low |
| Fix and retest date      | What changed, retest result |
