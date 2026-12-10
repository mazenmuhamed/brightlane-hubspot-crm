# 10 · Implementation Guide

[← 09 Testing](09-testing-and-qa.md) · [README](../README.md) · Next: [11 Limitations](11-limitations-and-future-improvements.md)

This is the summary. The step-by-step version, with exact values for every property, pipeline stage, list and workflow, is Section M of [`implementation-specification.md`](implementation-specification.md).

## 1. Phases and status

| Phase | Name                             | Effort    | Status                                                      |
| ----- | -------------------------------- | --------- | ----------------------------------------------------------- |
| 0     | Preparation and decisions        | 0.5 week  | ✅ decisions DEC-01 to DEC-14 recorded                      |
| 1     | Account foundation, users, teams | 0.5 week  | ⚠️ one user visible, nine-user team not evidenced           |
| 2     | Properties (14 custom)           | 1 week    | ✅ visible on the contact record                            |
| 3     | Pipelines                        | 0.5 week  | ✅ deal stages and ticket stages visible                    |
| 4     | Lists                            | 0.5 week  | ⚠️ L-01 to L-10 built, L-11 to L-14 not visible             |
| 5     | Forms and website                | 0.5 week  | ✅                                                          |
| 6     | Workflows                        | 1.5 weeks | ✅ WF-01 to WF-09 published, ⚠️ behaviour mostly unverified |
| 7     | Reports and dashboards           | 1 week    | ✅ two dashboards, 18 reports, ⚠️ 4 deviations              |
| 8     | Permissions                      | 0.5 week  | 📝 no evidence                                              |
| 9     | QA                               | 1 week    | 📝 no test log                                              |

Planning total about 8.5 weeks part-time. This is an assumption, not a measurement.

## 2. Recommended order, with the lessons applied

1. Create the sample team and set the account (time zone, currency).
2. Create all 14 custom properties.
3. Create the deal pipeline and ticket pipeline.
4. **Build L-14 (staff) first**, then the remaining lists. Check the active-list limit of the trial before building all 14.
5. Build the forms and test them on a staging page.
6. **Keep every workflow off** while importing the CSVs, in this order: companies, contacts, deals, tickets.
7. Activate workflows in the order in section G.10 of the specification, testing each one.
8. Build the reports, then the dashboards. Filter by owner or staff in the report if the list is unavailable.
9. Run the 69 tests and write the log.

## 3. Sample team

Nine sample users are specified (three reps, a manager, admin and others) using Gmail plus-addresses so one mailbox receives every invitation. Placeholder `YOURNAME+…@gmail.com` addresses in the CSVs must be replaced before import. See Section N.1 of the specification.

## 4. Import files

| File                             | Records | Notes                             |
| -------------------------------- | ------: | --------------------------------- |
| `01_companies.csv`               |      11 | import first                      |
| `02_contacts.csv`                |      14 | unique key is email               |
| `03_deals.csv`                   |       8 | associates by company name        |
| `04_tickets.csv`                 |       2 | associates by deal                |
| `05_contacts_duplicate_test.csv` |       1 | tests de-duplication on re-import |
