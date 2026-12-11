# RACI Matrix

**R** Responsible (does the work) · **A** Accountable (signs off; one per row) · **C** Consulted · **I** Informed

| Task/Activity | Project Sponsor | Project Manager | Web Development Team | Content Creators | IT and Security Specialists | Marketing and PR Team | Legal and Compliance Advisors | Volunteers and Staff | Donors and Sponsors | Community Partners | Beneficiaries | Regulatory Bodies |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Project Charter Approved | A | R |  |  |  |  |  |  |  |  |  |  |
| Project Plan Complete |  | R |  |  |  |  |  |  |  |  |  |  |
| Communication Plan |  | R | R |  |  |  |  |  |  |  |  |  |
| Stakeholder Analysis Complete | C | R |  |  |  | C | C | C | C | C | C | C |
| Risk Analysis Complete |  | R |  |  | R |  |  |  |  |  |  |  |
| Project Kick-Off Meeting | C | R | C | C | C | C | C | C | C | C | C | C |
| Requirements Approval Complete |  | R | R |  |  |  |  |  |  |  |  |  |
| Design Approved |  | R | R |  |  |  |  |  |  |  |  |  |
| Build Complete |  | R | R | C |  |  |  |  |  |  |  |  |
| Testing Complete |  | R | C |  | R |  |  |  |  |  |  |  |
| Training Completed |  | R |  | C |  |  |  |  | R |  |  |  |
| Build Phase / Execution Approval Complete | A | R |  |  |  |  |  |  |  |  |  |  |
| Implementation Phase Approval Complete | A | R | R |  |  |  |  |  |  |  |  |  |
| Hand-off to Operations Complete |  | R | C |  | R |  |  |  | R |  |  |  |
| Lessons Learned Complete |  | R | C | C | C | C | C | C | C |  | C | C |
| Project Closure Approval Complete | A | R |  |  |  |  |  |  |  |  |  |  |

Machine-readable: [raci-matrix.csv](../../data/raci-matrix.csv)

## 2026 review
- Every approval milestone has exactly one **A** (the sponsor), which is correct.
- Most work rows have an **R** but no **A**. On a real project I would make the project manager accountable for each work deliverable, so every row has a single owner of the outcome.
- Informed (**I**) is never used. Donors, partners and regulators should at least be informed of go-live and closure.

The team also adapted a 50-row enterprise IT RACI template that covers every lifecycle artifact (business case → closure notification) across executive sponsor, IT director, PMO, workstream leads, QA, infrastructure and DBAs. That template is how I structure governance on healthcare IT projects today.
