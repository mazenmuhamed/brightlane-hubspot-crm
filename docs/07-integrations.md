# 07 · Integrations

[← 06 Workflows and automation](06-workflows-and-automation.md) · [README](../README.md) · Next: [08 Reporting and dashboards](08-reporting-and-dashboards.md)

## 1. Status

| Integration                  | Phase             | Direction                     | Status                            |
| ---------------------------- | ----------------- | ----------------------------- | --------------------------------- |
| Website forms to HubSpot     | Initial, required | Website to HubSpot            | ✅                                |
| Gmail to HubSpot             | Initial, required | Two-way logging               | ✅                                |
| Google Calendar and meetings | Initial, required | Two-way                       | 📝 designed, no evidence supplied |
| Google Sheet for analytics   | Initial, optional | Manual copy, HubSpot to Sheet | ✅                                |
| WhatsApp                     | Future            | n/a                           | 📝 not in v1                      |
| n8n                          | Future            | n/a                           | 📝 not in v1                      |
| Slack                        | Future            | n/a                           | 📝 not in v1                      |

**No integration is evidenced in the supplied screenshots.** The documentation below is the design, and the status stays "designed only" until a screenshot of a working connection and a passing test exist (see the screenshot list in the [README](../README.md#screenshots)).

## 2. Integration architecture

```mermaid
flowchart LR
    SITE[Coded website] -- embedded form or Forms API --> HS[(HubSpot)]
    GM[Gmail] <-- email logging --> HS
    CAL[Google Calendar] <-- meeting link and events --> HS
    HS -. dashboard figures copied by hand .-> SH[Google Sheet]
    SH -. analytics notes read by managers .-> MGR[Management review]
```

| Integration                                                | Trigger                         | Authentication                                                                      | Error handling                                                        | Monitoring                      |
| ---------------------------------------------------------- | ------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------- |
| Embedded HubSpot form                                      | Visitor submits the form        | None for the visitor. The embed code carries a public portal and form ID            | HubSpot validates required fields. The page shows the form error      | Form submissions view, T-INT-03 |
| Forms API (alternative, only if the embed is not possible) | Script posts JSON from the site | Public form endpoint, no secret in the browser. Any private token stays server-side | The script disables the button after the first click and retries once | T-INT-04                        |
| Gmail                                                      | User connects their inbox       | OAuth, per user                                                                     | Reconnect when the connection expires                                 | Weekly check by the CRM Admin   |
| Google Calendar                                            | User connects their calendar    | OAuth, per user                                                                     | Reconnect when the connection expires                                 | T-INT-02                        |
| Google Sheet                                               | A person pastes monthly figures | Google account access                                                               | Re-pasting overwrites the same Month and Source row                   | T-INT-05                        |

### Form submission example (alternative method, design only)

The embedded form is the recommended method. If the coded website must post directly, the payload has this shape. **No real portal ID, form ID, token or customer data is shown.**

```json
{
  "fields": [
    { "name": "firstname", "value": "Test" },
    { "name": "lastname", "value": "Visitor" },
    { "name": "email", "value": "t-int-04@test.example.com" },
    { "name": "company", "value": "TEST Visitor Co" },
    { "name": "message", "value": "Need SEO help" }
  ],
  "context": { "pageUri": "https://example.com/contact", "pageName": "Contact" }
}
```

### Field mapping

| Form field                       | HubSpot property                                                        | Rule                                         |
| -------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------- |
| First name, Last name            | `firstname`, `lastname`                                                 | Required                                     |
| Email                            | `email`                                                                 | Required, the duplicate key                  |
| Company name                     | `company`                                                               | Used when no company exists for the domain   |
| Company website (F-02)           | company `domain`                                                        | Creates or matches the company               |
| Message                          | `message`                                                               | Overwritten on resubmission, by design       |
| Service, budget, timeline (F-02) | `primary_service_interest`, `monthly_budget_range`, `purchase_timeline` | Optional on F-02 only                        |
| Source                           | `lead_source`                                                           | **Never written by the form.** WF-01 sets it |

## 3. Security considerations

| Area          | Design                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Credentials   | Nothing secret is stored in this repository or in page code                                                              |
| Personal data | Forms carry the consent text required for the visitor's region. Retention defaults are planning values, not legal advice |
| Access        | OAuth connections are per user and revoked when a user leaves                                                            |
| Test data     | Only fictional data and `.example.com` addresses. The Gmail plus-addresses are the tester's own                          |

## 4. Detailed design

The sections below are the full integration design from the specification.

### J.0 What is required and what is optional

| ID  | Integration                              | Phase   | Required?                           |
| --- | ---------------------------------------- | ------- | ----------------------------------- |
| J.1 | Website forms to HubSpot                 | Initial | **Required**                        |
| J.2 | Gmail and Google Calendar                | Initial | **Required**                        |
| J.3 | Google Sheet for analytics (manual copy) | Initial | Optional                            |
| J.4 | WhatsApp                                 | Future  | Not in v1                           |
| J.5 | n8n                                      | Future  | Not in v1. You said you are unsure. |
| J.6 | Slack                                    | Future  | Not in v1.                          |

No integration is assumed to be native or included in your subscription unless stated. Each `[Verify]` must be checked in your portal.

### J.1 Website forms to HubSpot (Initial, required)

| Item                 | Specification                                                                                                                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business purpose     | Capture every website inquiry in the CRM with no manual entry.                                                                                                                                                |
| Systems involved     | Your coded website, HubSpot forms F-01 and F-02                                                                                                                                                               |
| Data exchanged       | The form fields in F.2 and F.3, plus HubSpot's tracking cookie and page URL                                                                                                                                   |
| Trigger              | A visitor submits the form. Event-driven and asynchronous: the contact appears after HubSpot processes the submission, usually within seconds to minutes (not guaranteed).                                    |
| Direction            | One way: website to HubSpot                                                                                                                                                                                   |
| Authentication       | Option A (embed): none for visitors. Option B (API): `[Verify]` whether the submit endpoint needs a token. The documented approach is `[Verify]`. Never place a private HubSpot access token in website code. |
| Field mapping        | Exactly as in F.2 and F.3. Field names equal the property internal names.                                                                                                                                     |
| Error handling       | Show the visitor an error and keep their entries if the submit fails. For Option B, log failed submissions on your server and retry once. Do not retry endlessly.                                             |
| Duplicate prevention | Existing email updates the existing contact (V-06). WF-01 never overwrites values (DEC-09). Option B: do not submit twice on a double click. Disable the button after the first click.                        |
| Security             | Use HTTPS only. Collect only fields in the spec. Add consent text as the law requires. Spam protection (F.5). No secrets in the browser.                                                                      |
| Testing              | T-INT-03 (embedded form creates a contact on your real page). T-INT-04 (if Option B is used, duplicate submit). Plus T-F01 and T-F02 cases.                                                                   |
| Platform status      | Option A `[Native]` `[Verify]` free-tier limits. Option B `[Workaround]` `[Verify]`.                                                                                                                          |

### J.2 Gmail and Google Calendar (Initial, required)

| Item                 | Specification                                                                                                                                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business purpose     | Log emails and meetings on the right records automatically, so follow-up, SLA, and stale detection are accurate.                                                                                                                        |
| Systems involved     | Each user's Gmail and Google Calendar, HubSpot                                                                                                                                                                                          |
| Data exchanged       | Email messages (sent and received) with contacts, calendar events, meeting bookings                                                                                                                                                     |
| Trigger              | A user sends or receives an email, or a meeting is booked or created. Event-driven, asynchronous.                                                                                                                                       |
| Direction            | Two way: email and calendar to HubSpot (logging), and HubSpot meeting bookings to the calendar                                                                                                                                          |
| Authentication       | Per-user Google sign-in (OAuth) approved by each user. Google Workspace admins may need to allow HubSpot. `[Verify]` V-26 for the path and tier.                                                                                        |
| Field mapping        | Emails and meetings associate with contacts by email address. They appear as activities. They update Last Contacted and Last Activity Date.                                                                                             |
| Error handling       | If an email is not logged, check the connection and the contact's email address. If a connection expires, the user reconnects it. The CRM Admin checks connections monthly.                                                             |
| Duplicate prevention | One logging method per user (connected inbox or the extension, not both). A meeting booked with an unknown email may create a new contact `[Verify]` V-27: if so, WF-01 (create date) enrolls it, and WF-09 will ask for a Lead Source. |
| Security             | Each user connects only their own mailbox. Remove the connection when a user leaves. Personal email sync should be limited to business contacts. `[Verify]` privacy settings.                                                           |
| Testing              | T-INT-01 (an email to a test contact is logged). T-INT-02 (a booked meeting is on the calendar and in HubSpot, and an unknown booker is handled).                                                                                       |
| Platform status      | `[Verify]` V-26, V-27 for tier limits.                                                                                                                                                                                                  |

### J.3 Google Sheet for analytics (Initial, optional)

| Item                 | Specification                                                                                                                                 |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Business purpose     | Keep website and ad analytics in a Google Sheet, next to HubSpot's CRM numbers, without HubSpot campaigns.                                    |
| Systems involved     | Google Sheets, HubSpot reports (exported by a person)                                                                                         |
| Data exchanged       | Monthly figures: leads by source (R-02), qualified leads (R-04), closed-won revenue (R-08), plus your ad spend and website analytics typed in |
| Trigger              | Manual, monthly (I.12)                                                                                                                        |
| Direction            | One way: HubSpot report export to the Sheet. Nothing flows back.                                                                              |
| Authentication       | None (a person exports and pastes).                                                                                                           |
| Field mapping        | One tab per month. Columns: Month, Source, Leads, SQLs, Deals Won, Revenue, Ad Spend, Notes. The Month and Source pair is the unique row key. |
| Error handling       | If the totals differ from HubSpot's report, fix the Sheet. HubSpot is the source of truth for CRM numbers.                                    |
| Duplicate prevention | Before pasting, search the Sheet for the Month and Source key and overwrite that row.                                                         |
| Security             | Share the Sheet with named users only. No personal contact data in the Sheet, only counts.                                                    |
| Testing              | T-INT-05 (paste the sample month and check totals against R-02 and R-08).                                                                     |
| Platform status      | `[Workaround]` manual process. It is not an integration and is not real-time.                                                                 |

### J.4 WhatsApp (Future enhancement, not in v1)

| Item                  | Specification                                                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Business purpose      | Receive and log WhatsApp conversations with leads.                                                                                                     |
| Why deferred          | A native HubSpot WhatsApp connection is not confirmed on your tier (V-29). Using WhatsApp would add a business-account setup and consent requirements. |
| Interim process       | Reps log WhatsApp conversations by hand as notes on the contact (SOP-08). Lead Source = Direct.                                                        |
| Decision needed later | Whether a WhatsApp feature exists on your tier and whether the business has a WhatsApp Business account. U-12 (new): decide after go-live.             |
| Platform status       | `[Verify]`                                                                                                                                             |

### J.5 n8n (Future enhancement, not in v1)

You are unsure about using n8n, so this stays a documented option and no CRM component depends on it.

| Item                 | Specification                                                                                                                                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business purpose     | Automate the monthly analytics paste (J.3) by exporting HubSpot figures to the Google Sheet, if the manual work becomes a burden.                                                                               |
| Systems involved     | n8n, HubSpot API, Google Sheets                                                                                                                                                                                 |
| Data exchanged       | Counts and sums only (leads by source, SQLs, won revenue)                                                                                                                                                       |
| Trigger              | Scheduled (for example the first day of each month). Asynchronous.                                                                                                                                              |
| Direction            | One way: HubSpot to the Sheet. Read only on the HubSpot side.                                                                                                                                                   |
| Authentication       | A HubSpot private app access token with read-only scopes for contacts and deals. Scope names `[Verify]` V-28. Google credentials for the Sheet limited to that file.                                            |
| Field mapping        | HubSpot property internal names in Section C to the Sheet columns in J.3.                                                                                                                                       |
| Error handling       | Retry up to 3 times with increasing waits on API errors. Respect HubSpot rate limits `[Verify]` in HubSpot's developer docs. On repeated failure, stop and notify the CRM Admin. No data is written on failure. |
| Duplicate prevention | Write rows by the key Month plus Source (overwrite, never append). The job is safe to run twice.                                                                                                                |
| Security             | Store tokens in n8n's credential store. Rotate them if a user who knew them leaves. Use the least scopes.                                                                                                       |
| Testing              | Run once against the sample data. Compare the Sheet to R-02 and R-08. Run twice and confirm no duplicate rows. Revoke the token and confirm that the job fails safely.                                          |
| Platform status      | `[Workaround]` External tool. A HubSpot node in n8n is `[Verify]`.                                                                                                                                              |

### J.6 Slack (Future enhancement, not in v1)

| Item             | Specification                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| Business purpose | Post SLA breaches and closed-won alerts in a team channel instead of email.                      |
| Why deferred     | Not requested. HubSpot email and in-app notifications already cover the alerts (WF-02 to WF-08). |
| Decision needed  | Only if the team asks for it.                                                                    |
| Platform status  | `[Verify]`                                                                                       |

### J.7 Initial vs future separation

| Phase                          | Components                                                                               |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| Initial HubSpot implementation | Forms F-01 and F-02 on your website, Gmail and Google Calendar, the manual Google Sheet  |
| Future enhancements            | n8n export, WhatsApp, Slack                                                              |
| Rule                           | No workflow, list, property, or report in this document depends on a future enhancement. |

---

---
