# Risk Register

> **Added 2026.** The original charter's risk table (section 9) was left blank, and the team's RAID workbook had empty risk rows. This register completes it, building each risk from the team's own assumptions and dependencies so it stays faithful to the original plan.

Score = probability × impact (1 to 25). 15 or more is high, 8 to 14 medium, under 8 low. Sorted by score.

| ID | Risk | Category | Probability (1-5) | Impact (1-5) | Score | Response | Mitigation | Owner |
|---|---|---|---|---|---|---|---|---|
| R-02 | Volunteer or developer availability drops during build | Resource | 4 | 4 | 16 | Mitigate | Cross-train two people per critical task; keep a backup contractor list within budget contingency | Project manager |
| R-01 | Board approvals arrive late and stall phase gates | Stakeholder | 3 | 4 | 12 | Mitigate | Publish an approval calendar at kickoff; pre-review drafts with the board rep; set a decision-by date for each gate | Project manager |
| R-03 | Donor and volunteer data is exposed through the site or database | Security | 2 | 5 | 10 | Mitigate | Use a PCI-compliant payment processor so card data never touches the site; role-based access; security audit (WBS 4.2) before launch | IT & security lead |
| R-04 | Accessibility or privacy gaps found late force rework | Compliance | 3 | 3 | 9 | Mitigate | Include WCAG 2.1 AA and the privacy policy in requirements; legal review at design approval not only before go-live | Legal & compliance advisor |
| R-05 | Requirements change after design approval | Scope | 3 | 3 | 9 | Mitigate | Change control: every change request gets an impact assessment and sponsor decision; log in decisions register | Project manager |
| R-06 | Costs exceed the $50k budget | Budget | 3 | 3 | 9 | Mitigate | Track spend weekly against the cost baseline; hold a 10% contingency; escalate at 5% variance | Project manager |
| R-07 | QuickBooks integration for donation receipts is harder than planned | Technical | 3 | 3 | 9 | Mitigate | Prototype the integration in week 1 of build; fallback is a manual daily export | Web development lead |
| R-10 | Low adoption after launch | Benefits | 3 | 3 | 9 | Mitigate | Train pantry staff; SEO and social campaign (WBS 5.x); track weekly visits and sign-ups for 90 days | Marketing & PR lead |
| R-08 | Content is not approved in time for launch | Schedule | 3 | 2 | 6 | Accept | Launch with a minimum content set; publish the rest in the first month after launch | Content lead |
| R-09 | Hosting vendor delays environment setup | Vendor | 2 | 3 | 6 | Transfer | Choose a managed host with a setup SLA in the contract | IT & security lead |

Triggers and owners for every risk are in [risk-register.csv](../../data/risk-register.csv).

```mermaid
quadrantChart
    title Risk heat map
    x-axis Low probability --> High probability
    y-axis Low impact --> High impact
    quadrant-1 Act now
    quadrant-2 Watch closely
    quadrant-3 Monitor
    quadrant-4 Reduce likelihood
    R-01 approvals: [0.55, 0.75]
    R-02 resources: [0.75, 0.78]
    R-03 data exposure: [0.3, 0.95]
    R-04 compliance: [0.55, 0.5]
    R-05 scope: [0.5, 0.55]
    R-06 budget: [0.6, 0.52]
    R-07 QuickBooks: [0.52, 0.45]
    R-08 content: [0.58, 0.3]
    R-09 hosting: [0.3, 0.5]
    R-10 adoption: [0.62, 0.48]
```
