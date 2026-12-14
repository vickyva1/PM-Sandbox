# Project Charter: Payment changes

## 1. Overview
| | |
|---|---|
| Project name | Payment changes |
| Repository | vickyva1/PM-Sandbox |
| Sponsor | Marziano |
| Project manager | Vicky |
| Product owner (PO) | Algis |
| Developer | Manfredo |
| Testers | Algis, Vicky |
| Performance tester | Manfredo |
| Security officer (reviewer and requirement sign-off) | Phill |
| Release engineer | Allesandro |
| Post-release monitoring | DevOps team, with a support developer [name] |
| Budget | 150,000 EUR |
| Deadline | 2027-01-01 |

## 2. Purpose and goals
Payments must be signed separately for security reasons. This is a legal requirement [add reference to the regulation]. The requirement was identified late, and the new year cannot start without the new payment authorisation, so the change is mandatory from 2027-01-01. Without it, the company could face legal issues.

Decision: payment authorisation uses the same mechanism as login.

Goals:
1. Add a second confirmation screen where the payment is signed, using the same authentication mechanism as login (issue #3).
2. Fix the missing Back label on the payment screen (issue #2).

## 3. Scope
**In scope**
- Issue #2: Missing Back label on payment screen (defect fix only)
- Issue #3: Design and implement the second payment confirmation screen
- Functional testing and retesting, including regression testing of existing payment paths
- Performance regression testing: verifying that the changes do not make payment processing slower than the current baseline (average 0.2 s), using 10,000 payments over one hour on the pre-production environment
- Release, and 7 days of post-release support
- Defects caused by the changes made in this project

**Out of scope**
- Issue #1: Fix payment performance (payments sometimes getting stuck). Removed from scope because the fix became too risky to carry out within the timeline of the legal requirement implementation. It stays in the repository with the label `future`.
- Any other change to the existing payment flow
- Any change to existing screens, except the defect fix in issue #2
- Any other new functionality
- Any other bug fixes

## 4. Scope control
A new issue is accepted into this project only if it is a direct result of changes made in this project (for example, a regression or defect introduced by them).

Everything else is not worked on. It is logged in the repository with the label `future` and reviewed after the project closes.

Exception: a payment-related issue may be accepted through a change request. The PM writes down its impact on budget and deadline, and it is accepted only if the PO and the sponsor both approve it in writing.

## 5. Success criteria
Production baseline:
- Average load: up to 1,500 payments per hour
- Peak load (holiday period): up to 7,000 payments per hour
- Expected next year: +10% (planned product campaign), so about 7,700 payments per hour at peak
- Current average payment execution time: 0.2 s
- Current stuck payments: on average 1 per day

Criteria:
- The second confirmation screen is implemented and live from 2027-01-01, using the same authentication mechanism as login. This is the main success measure of the project.
- Requirement signed off by the Security Officer (Phill) before development starts, and the solution reviewed by him before release.
- All in-scope issues are closed and verified by testers.
- Performance regression test completed, and payment processing is not slower than the current baseline (average execution time 0.2 s).

## 6. Milestones
| Milestone | Date |
|---|---|
| Requirements and acceptance criteria agreed, signed off by Security Officer | 2026-12-12 |
| Development complete | 2026-12-20 |
| Testing complete | 2026-12-27 |
| Solution reviewed by Security Officer | [date, before release] |
| Release | 2026-12-31, system downtime from 23:30; planned end 00:00, may be prolonged (see section 7) |
| Post-release support ends | 7 days after release |

Weekend and overtime work is approved. Work during the holiday period is not approved, with one exception: the night work for the release is approved by the board and supported by the developer, because the change is mandatory from 2027-01-01.

## 7. Release, rollback and post-release support
- Release is done by Allesandro in the downtime window starting 23:30. A release usually takes about 5 minutes.
- Payments that are in progress before the release are handled as in the standard release plan.
- Go/no-go is decided by the product owner at 23:50. The decision takes into account the result of the performance regression test and the Security Officer's review.
- If there are problems: fixing and testing continue during the night and downtime is prolonged. There is no fixed hard stop for fixing.
- Rollback: restore the previous version. The procedure was validated with DevOps and developers. During restoration, payments functionality is disabled. [Confirm: payments are re-enabled on the previous version after restoration.]
- During downtime, the standard banner is shown. The product owner is responsible for the announcement.
- Post-release support lasts 7 days. The DevOps team monitors, and a support developer is available.

## 8. Budget
| Item | EUR |
|---|---|
| Product support: requirement definition and support | 10,000 |
| New functionality and scope development | 40,000 |
| Bugfixing | 10,000 |
| Performance testing: preparation and execution | 25,000 |
| Functional testing and retesting | 20,000 |
| Deployment, night support and 7-day post-release support | 20,000 |
| Contingency | 25,000 |
| **Total** | **150,000** |

Contingency use requires approval by [sponsor / PM].

## 9. Reporting
- Status report: twice a week, from the PM to the sponsor
- Escalation: PM to sponsor

## 10. Risks and assumptions
Risks:
- Tight timeline: only a few days of buffer between testing complete and release
- Late identification of the requirement left little time for specification
- Single developer: no backup if unavailable
- Testers are also PM and PO; the performance tester is also the developer, so there is no fully independent testing
- Release falls in the holiday peak period; prolonged downtime or rollback affects payment availability at the start of the new year
- Accepted risk: the stuck-payment problem (about 1 per day) is not fixed by this project

Assumptions (project):
- The developer prepares tests in advance, so the testing phase is mainly running them
- The pre-production environment is available and can run the 10,000-payments-over-one-hour test
- Performance regression test preparation is done in advance, so the run fits within the testing window (2026-12-21 to 2026-12-27)

Assumptions (release process):
- The standard release plan applies, including the handling of payments in progress before the release
- A release usually takes about 5 minutes; the downtime window is 23:30 to 00:00
- The rollback procedure (restore the previous version) is validated with DevOps and developers and works as described
- The standard downtime banner is available, and the product owner publishes the announcement
- Allesandro (release), the developer and the DevOps team are available during the release night; the board has approved the night work
- The product owner is available at 23:50 for the go/no-go decision
- The release package (including the Security Officer's review) is complete and approved before the release night starts
- The release can be rehearsed in pre-production with the same procedure and checks

## 11. Approval
Sponsor (Marziano): ____________  Date: ______
Project manager: ____________  Date: ______
Product owner: ____________  Date: ______
Security officer: ____________  Date: ______
