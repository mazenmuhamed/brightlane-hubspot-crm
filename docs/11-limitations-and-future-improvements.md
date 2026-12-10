# 11 · Limitations and Future Improvements

[← 10 Implementation guide](10-implementation-guide.md) · [README](../README.md)

## 1. Limits of this project

| Limit | Meaning |
|---|---|
| Design-first project | The specification is complete. The build is partial and the testing is not logged. |
| Fictional company | Brightlane Digital does not exist. KPIs are planning assumptions, not measured results. |
| Free trial | Sales Hub Professional trial. Trials end, and the portal may not persist. |
| Marketing Hub excluded | No marketing email, campaigns or ad attribution. |
| One person | All records are owned by one user. Rotation, permissions and handover are unproven. |
| Screenshots are a snapshot | They show one moment, 9 to 10 December 2026. |

## 2. Findings from the build

| Finding | Impact | Fix |
|---|---|---|
| The trial allowed only 10 active lists | L-11 to L-14 not built. Staff are not excluded from New Leads | Filter the report directly, or build L-14 first |
| Workflows were live during import | Owners assigned and SLA flags set before testing | Import with workflows off |
| Imports skip lifecycle-stage dates | Funnel report shows 0 Opportunity and 0 Customer | Move test contacts through stages by hand |
| Days to Close appears to count down to the Close Date for open deals (inference, V-34) | Sales cycle report built wrongly | Use a Create-to-Close property for closed-won deals |
| Donut for First-Contact SLA grouped by owner | Does not show Met against Breached | Regroup by SLA status |
| Some reports were generated with HubSpot's AI feature | Need review against the specification | Check each definition before relying on it |
| Notification "WF-08 needs review" | Unexplained | Open the workflow and read the message |

## 3. Open items from the audit

| ID | Item |
|---|---|
| AUD-03, AUD-04 | Open in the specification's final audit (see Section Q of the master file) |
| V-xx | Verification Register items still marked `[Verify]`, including V-34 |
| U-01 to U-13 | Unresolved decisions, marked rather than guessed |

## 4. Next steps in priority order

1. Check why WF-08 is flagged and fix it.
2. Capture the four missing screenshots (README, "still to capture").
3. Run the 69 tests, starting with forms and WF-01 to WF-04, and keep a log.
4. Build or replace L-14, then repair R-01, R-12 and R-13.
5. Test permissions with real sample users.
6. Connect Gmail and Calendar and record the evidence.

## 5. Future improvements (design only, v1 excludes them)

WhatsApp, n8n, Slack, an analytics Google Sheet, AI lead summaries and Marketing Hub. Each has a design in [07 Integrations](07-integrations.md), marked 📝 and not built.
