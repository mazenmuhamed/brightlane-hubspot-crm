# Sample Records

[README](../README.md) · [Test plan](test-plan.md)

All data is **fictional**. Emails use `.example.com`, company and deal names start with `TEST `. Contacts owned by sample users use the placeholder `YOURNAME+…@gmail.com`, which you must replace with your own mailbox before import.

## Files

| File | Object | Purpose |
|---|---|---|
| [`01_companies.csv`](01_companies.csv) | Companies | 11 companies |
| [`02_contacts.csv`](02_contacts.csv) | Contacts | 14 contacts across every lifecycle stage and lead source, with deliberate gaps and a free-email lead |
| [`03_deals.csv`](03_deals.csv) | Deals | 8 deals across every stage |
| [`04_tickets.csv`](04_tickets.csv) | Tickets | handover tickets |
| [`05_contacts_duplicate_test.csv`](05_contacts_duplicate_test.csv) | Contacts | 1 row, re-import to test duplicate handling (brings the total to 15 contacts) |

## Import order

1. Turn **all workflows off**. Importing with them on changes owners and SLA flags.
2. Companies, then contacts, then deals, then tickets.
3. Check counts against section N.4 of [the test plan](test-plan.md).
4. Turn workflows on one at a time, following the activation order in the specification.

Limits to know: imports do not record lifecycle-stage dates and imported deals can have a Create date after the Close date, so funnel and sales-cycle reports cannot be tested with this data alone.

## Quick reference

| Ref | Contact | Company | Lifecycle / Lead Status | Owner | Used by |
|---|---|---|---|---|---|
| C01 | Hana Mostafa | TEST Delta Pharma | Opportunity / Open Deal | Rep 1 | T-F02-03, T-WF01-03 |
| C02 | Tarek Ibrahim | TEST Delta Pharma | Lead / Attempted to Contact | Rep 2 | T-F02-02 |
| C03 | Omar Fathy | TEST Nile Logistics | Customer / Open Deal | Rep 2 | T-WF03-06, T-WF08-03 |
| C04 | Salma Reda | TEST Cairo Bites | Customer / Open Deal | Rep 3 | R-08 |
| C05 | Karim Adel | TEST BrightSmile Dental | Opportunity / Open Deal | Rep 1 | T-WF01-03, T-WF06-01 |
| C06 | Laila Samir | TEST Pyramid Realty | Opportunity / Open Deal | Rep 2 | R-06 |
| C07 | Youssef Nabil | TEST Oasis Travel | Opportunity / Open Deal | Rep 3 | R-06 |
| C08 | Mariam Hosny | TEST Sahara Fitness | Lead / Unqualified | Rep 1 | T-F02-04, R-18 |
| C09 | Nour Sherif | TEST Alexandria Marine | Lead / New | none | L-02, T-WF09-02, R-19 |
| C10 | Dina Farouk | TEST Zamalek Boutique | Lead / Bad Timing | Rep 2 | T-WF01-04 |
| C11 | Sherif Anwar | TEST Giza Auto Parts | Lead / Bad Timing | Rep 1 | T-WF03-07 |
| C12 | Rania Gamal | TEST Maadi Cafe Chain | Lead / New (SLA Breached) | Rep 3 | L-03, L-06, R-12 |
| C13 | Ahmed Zaki | none (free email) | Lead / New | Rep 2 | L-07, T-F02-05 |
| C14 | Hana Mostafa (duplicate) | TEST Delta Pharma | Lead / New | Rep 1 | L-12 |
| C15 | Brightlane Admin | none | Other | none | L-14 |

