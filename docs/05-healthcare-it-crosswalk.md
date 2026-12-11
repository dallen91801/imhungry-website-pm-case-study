# Healthcare IT Crosswalk

How each artifact in this case study maps to an EHR, interoperability or revenue cycle implementation, and what changes when patient data and payers are involved.

| Artifact here | Healthcare IT equivalent | What changes in healthcare |
|---|---|---|
| [Charter](01-initiating/project-charter.md) | EHR module go-live or data conversion charter | Success criteria include clinical safety, regulatory deadlines and revenue impact (e.g. no increase in claim denials or days in A/R after go-live) |
| [Stakeholder register](01-initiating/stakeholder-register.md) | Clinical, revenue cycle, IT, compliance and vendor stakeholders | Add physician champions, nursing informatics, HIM, revenue cycle leadership, privacy and security officers, the EHR vendor, and payers or clearinghouses |
| [WBS](02-planning/wbs.md) | Build, conversion, interface, testing and training workstreams | Interfaces (HL7 v2 ADT/ORU, FHIR APIs, X12 837/835/270/271) and data conversion become their own branches |
| [Schedule](02-planning/schedule.md) | Integrated go-live plan | Multiple mock conversions, integrated testing, dress rehearsal, go-live weekend command center, hypercare |
| [Milestones](02-planning/milestones.md) | Phase gates | Go/no-go criteria with clinical, technical and revenue cycle sign-off |
| [RACI](02-planning/raci.md) | Governance RACI | Steering committee, clinical governance and change advisory board approvals |
| [Assumptions & dependencies](02-planning/assumptions-dependencies.md) | Vendor, interface and payer dependencies | Vendor build slots, interface engine changes, payer enrollment and EDI testing lead times |
| [Risk register](02-planning/risk-register.md) | Implementation risk register | Patient safety, PHI exposure, revenue disruption and regulatory penalties dominate the high-impact quadrant |
| [Communication plan](02-planning/communication-plan.md) | Go-live communication plan | Department-specific tip sheets, super-user network, at-the-elbow support, downtime procedures |
| [Issues log](03-monitoring-controlling/issues-log.md) | Defect and issue tracker | Severity tied to patient safety and revenue; go-live triage huddles several times a day |
| [Status report](03-monitoring-controlling/status-report-template.md) | Weekly and steering status | Adds conversion reconciliation results, test pass rates and readiness scorecards |
| [Closure report](04-closing/closure-report.md) | Transition to operations | Hypercare exit criteria, KPI stabilization (charge lag, denial rate, DNFB) and support model sign-off |

## Compliance gates I add on every healthcare project
- **HIPAA:** Business Associate Agreements with every vendor before any PHI moves; minimum-necessary access; audit logging.
- **Security:** risk assessment, access review and penetration test before go-live.
- **Data conversion:** field-level mapping specs, at least two mock loads, record-count and financial reconciliation sign-off.
- **Testing:** unit → integrated → end-to-end clinical and revenue cycle scenarios → UAT with sign-off by department.
- **Go-live:** go/no-go checklist, rollback plan, command center staffing, hypercare schedule.

Related work: [IdentityBridge](https://github.com/dallen91801/qmtry-identitybridge) (patient identity matching for an Epic conversion) and [Kickoff & Secure Access](https://github.com/dallen91801/QMTRY-Kickoff-and-Secure-Access) (discovery → BAA → secure data ingress).
