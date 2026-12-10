# 04 · CRM Data Model

[← 03 Solution architecture](03-solution-architecture.md) · [README](../README.md) · Next: [05 CRM configuration](05-crm-configuration.md)

## 1. Objects and relationships

| Object | Used for | Why it is needed |
|---|---|---|
| Contact | A person at a prospect or client | Leads and decision makers live here. Qualification is done at contact level |
| Company | The prospect or client business | Groups contacts and deals, holds size and industry, customer status is reported here |
| Deal | A sales opportunity | Pipeline, revenue, and win and loss reporting |
| Ticket | A client onboarding handover | Gives delivery its own stages and ownership, so sales and delivery reporting are not mixed |
| Activities | Calls, meetings, emails, notes, tasks | Native engagement records. Basis of follow-up and activity reports |

**No custom objects.** Standard objects satisfy every requirement.

```mermaid
erDiagram
    COMPANY ||--o{ CONTACT : "has"
    COMPANY ||--o{ DEAL : "has"
    CONTACT }o--o{ DEAL : "buying contact"
    DEAL ||--o| TICKET : "handover"
    COMPANY ||--o{ TICKET : "has"
    CONTACT ||--o{ TICKET : "has"
    CONTACT ||--o{ ACTIVITY : "logs"
    DEAL ||--o{ ACTIVITY : "logs"
    CONTACT {
        string email "unique key"
        string lifecyclestage
        string hs_lead_status
        string lead_source
        string first_contact_sla_status
    }
    COMPANY {
        string domain "unique key"
        number numberofemployees
    }
    DEAL {
        string dealstage
        number amount
        string primary_service
        number monthly_retainer_fee
    }
    TICKET {
        string pipeline "Client Onboarding"
        string status
    }
```

## 2. Association and ownership rules

| From | To | Rule | Created by |
|---|---|---|---|
| Contact | Company | One primary company, matched by domain. Free-email contacts are linked manually | HubSpot auto-association, otherwise the rep |
| Deal | Contact | At least one contact, the main buying contact | WF-03 |
| Deal | Company | Exactly one company | WF-03 |
| Ticket | Deal, Company, Contact | The won deal and the same company and contact | WF-07 |

Association labels are not used. Default associations are enough.

| Record | Owner | Set by | Fallback |
|---|---|---|---|
| Contact | Sales Rep | WF-02 round robin | Sales Manager |
| Company | Optional, same as the deal owner by convention | Rep | none |
| Deal | The contact's owner | WF-03 | Sales Manager |
| Ticket | Account Manager | WF-07 | CRM Admin |

**Unique identifiers:** contacts by email, companies by domain. Deals and tickets use HubSpot record IDs, with naming conventions to keep them readable (`<Company> - <Primary Service>` for deals).

## 3. Custom property summary

| Object | Custom properties | Count |
|---|---|---|
| Contact | `lead_source`, `lead_source_detail`, `primary_service_interest`, `monthly_budget_range`, `decision_maker_status`, `purchase_timeline`, `disqualification_reason`, `first_contact_sla_status` | 8 |
| Deal | `primary_service`, `engagement_type`, `monthly_retainer_fee`, `contract_term_months`, `handover_scope_summary`, `kickoff_target_date` | 6 |
| Company | none | 0 |
| Ticket | none | 0 |

**Evidence:** custom contact properties are visible populated on a record ([screenshot 02](../assets/screenshots/02-contact-record-customer.png)): Lead Source, Lead Source Detail, Primary Service Interest, Monthly Budget Range and Purchase Timeline. Deal properties `Primary Service`, `Monthly Retainer Fee` and `Amount` are used by built reports ([screenshot 10](../assets/screenshots/10-management-revenue-and-sales-cycle.png), [11](../assets/screenshots/11-management-win-rate-and-funnel.png)). The remaining properties are not visible in the supplied screenshots.

**Required-field strategy:** required data is enforced at the point it matters: the five qualification fields are checked by WF-03 before a deal exists, and `closed_lost_reason`, `handover_scope_summary` and `kickoff_target_date` are required at the stages that need them where the tier supports required stage properties (unresolved item U-09).

## 4. Custom contact properties


Each custom property has a justification for why a standard property is not enough.

| Label | Internal name | Description | Field type | Options | Required? | Default | Purpose | Used by | Why a standard property is insufficient |
|---|---|---|---|---|---|---|---|---|---|
| Lead Source | `lead_source` | Business channel that produced the lead, chosen by form, rep, or import | Dropdown select | Website Form; Google Ads; Meta Ads; LinkedIn; Referral; Outbound; Event; Direct; Other | Create (manual and import). WF-01 sets Website Form for form leads (DEC-09). | None | Source reporting and attribution | WF-01, WF-09, L-06, R-02, R-16 | The standard Original Source is system-set, cannot be edited, and cannot distinguish Meta Ads from LinkedIn or a Referral. It also cannot be set for offline leads. |
| Lead Source Detail | `lead_source_detail` | Free text with the campaign, referrer name, or event name | Single-line text | — | No | — | Context for the source | F-01, F-02 | The standard drill-down fields are system-set. |
| Primary Service Interest | `primary_service_interest` | The service the lead asked about | Dropdown select | Performance Marketing; SEO; Social Media Management; Branding and Creative; Website Development; Not Sure Yet | Form (F-02), SOP | None. WF-01 sets Not Sure Yet if blank. | Lead routing context, service reports, qualification check | F-02, WF-01, WF-03, L-06, R-03 | No standard property holds the agency's service categories. |
| Monthly Budget Range | `monthly_budget_range` | Budget band, monthly equivalent in USD. Project budgets are divided by 6 (U-03). | Dropdown select | Under $1,500; $1,500-$3,000; $3,000-$7,500; $7,500-$15,000; $15,000+; Not Disclosed | SOP (required to qualify) | None. WF-01 sets Not Disclosed if blank. | Qualification (BANT: Budget) | WF-03, L-06 | No standard budget property exists on contacts. |
| Decision Maker Status | `decision_maker_status` | The contact's authority over the purchase | Dropdown select | Decision Maker; Influencer; Gatekeeper; Unknown | SOP (required to qualify) | None. WF-01 sets Unknown if blank. | Qualification (BANT: Authority) | WF-03 | No standard equivalent. |
| Purchase Timeline | `purchase_timeline` | When the contact expects to start | Dropdown select | Within 30 days; 1-3 months; 3-6 months; 6+ months; Unknown | SOP (required to qualify) | None. WF-01 sets Unknown if blank. | Qualification (BANT: Timeline) | WF-03, WF-08 | No standard equivalent. |
| Disqualification Reason | `disqualification_reason` | Why a lead was marked Unqualified or Bad Timing before any deal | Dropdown select | Budget Too Low; Not a Decision Maker; Outside Service Scope; Outside Target Size; Spam or Invalid; Duplicate; Competitor or Vendor; Unresponsive | SOP (required when Lead Status = Unqualified) | None | Disqualification reporting, data cleanup | WF-09, R-18 | The standard Lead Status says the outcome but not the reason. |
| First Contact SLA Status | `first_contact_sla_status` | Result of the first-contact SLA check | Dropdown select | Pending; Met; Breached | System (set by WF-04) | None | Follow-up performance reporting | WF-04, L-03, R-12 | No standard SLA-outcome property. |

Company size, the fifth BANT-lite element, uses the standard company property `numberofemployees`. No custom property is needed.


## 5. Custom deal properties

| Label | Internal name | Description | Field type | Options | Required? | Default | Purpose | Used by | Why a standard property is insufficient |
|---|---|---|---|---|---|---|---|---|---|
| Primary Service | `primary_service` | Main service sold | Dropdown select | Performance Marketing; SEO; Social Media Management; Branding and Creative; Website Development; Multi-Service Package | Stage:Discovery Completed | Copied from contact (WF-03) | Revenue by service | WF-03, WF-07, R-15 | No standard property holds the service category. |
| Engagement Type | `engagement_type` | How the deal is billed | Dropdown select | Monthly Retainer; One-Off Project; Retainer plus Setup Fee | Stage:Discovery Completed | None | Separates MRR from project revenue | WF-07, R-08, R-15 | The standard Deal Type is New vs Existing Business only. |
| Monthly Retainer Fee | `monthly_retainer_fee` | Monthly fee in USD for retainer deals | Number (currency) | — | Stage:Proposal Sent (when Engagement Type ≠ One-Off Project) `[Verify conditional requirement]` | — | MRR reporting | R-08, R-15 | Amount is the total contract value, not the monthly fee. |
| Contract Term Months | `contract_term_months` | Retainer term in months | Number (unformatted) | — | Stage:Proposal Sent (retainers) | — | Check on Amount | WF-07 | Not available as a standard property. |
| Handover Scope Summary | `handover_scope_summary` | What was sold: deliverables, KPIs, access needs, special promises | Multi-line text | — | Stage:Closed Won | — | Delivery context | WF-07 | A standard Description is generic. This makes the handover requirement explicit and enforceable. |
| Kickoff Target Date | `kickoff_target_date` | Agreed date to start delivery | Date picker | — | Stage:Closed Won | — | Delivery scheduling | WF-07 | No standard equivalent. |


## 6. Property dependency map


Create things in this order (the full build order is Section M).

| Component | Must exist first |
|---|---|
| Forms F-01, F-02 | `lead_source`, `primary_service_interest`, company mapping |
| WF-01 | Lifecycle Stage and Lead Status options (D.1, D.2), `lead_source` |
| WF-02 | Users with paid seats, Lead Status options, fallback owner |
| WF-03 | All contact qualification properties, the Sales Pipeline, deal custom properties |
| WF-04 | `first_contact_sla_status`, Owner Assigned Date |
| WF-05, WF-06 | Sales Pipeline stages |
| WF-07 | Handover properties, Client Onboarding pipeline, Account Manager user |
| WF-08 | `closed_lost_reason` options, Lead Status options |
| WF-09 | `lead_source`, `disqualification_reason`, company domain |
| Lists L-01 to L-14 | Their referenced properties |
| Reports R-01 to R-20 | The properties, lists, and pipeline stages they filter on |


## 7. Naming and data standards

| Item | Standard | Example |
|---|---|---|
| Person names | Proper case | Hana Mostafa |
| Email | Lowercase, no spaces | hana.mostafa@delta-pharma.example.com |
| Company domain | Bare domain, no `www.` | delta-pharma.example.com |
| Deal name | `<Company> - <Primary Service>` | TEST Delta Pharma - SEO |
| Ticket name | `Onboarding - <Company> - <Primary Service>` | Onboarding - TEST Nile Logistics - Performance Marketing |
| Workflow name | `WF-01 \| Name \| v1` | `WF-01 \| Lead Intake and Normalization \| v1` |
| List name | `L-01 \| Name` | `L-01 \| Active Leads` |
| Test records | Company and deal names start with `TEST `, emails end `.example.com` | TEST Cairo Bites |

The naming of workflows and lists in the portal matches these conventions ([screenshot 03](../assets/screenshots/03-segments-lists.png), [04](../assets/screenshots/04-workflows-published.png)).

## 8. Source of truth

| Data | Source of truth |
|---|---|
| People, accounts, deals, tickets | HubSpot |
| Email and meeting history | Gmail and Google Calendar, mirrored on HubSpot timelines |
| Website analytics | A Google Sheet, updated by hand |
| Definitions (properties, stages, lists, reports) | This repository and the [implementation specification](implementation-specification.md) |
