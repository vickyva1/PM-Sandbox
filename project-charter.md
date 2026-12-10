# Project Charter: Payment changes

## 1. Overview
| | |
|---|---|
| Project name | Payment changes |
| Repository | vickyva1/PM-Sandbox |
| Sponsor | Flaviano |
| Project manager | Vicky |
| Product owner (PO) | Algis |
| Developer | Manfredo |
| Testers | Algis, Vicky |
| Performance tester | Manfredo |
| Release engineer | Allesandro |
| Budget | 150,000 EUR |
| Deadline | 2027-01-01 |

## 2. Purpose and goals
Payments must be signed separately for security reasons. This is a legal requirement by Italian central bank and the change must be working from 2027-01-01. In addition, payments sometimes get stuck because of performance issues.

Goals:
1. Add a second confirmation screen where the payment is signed, with authentication (issue #3).
2. Fix the performance issue that causes stuck payments (issue #1).
3. Fix the missing Back label on the payment screen (issue #2).

## 3. Scope
**In scope**
- Issue #1: Fix payment performance (payments getting stuck)
- Issue #2: Missing Back label on payment screen (defect fix only)
- Issue #3: Design and implement the second payment confirmation screen
- Testing, including performance testing, and release of the above
- Defects caused by the changes made in this project

**Out of scope**
- Any other change to the existing payment flow
- Any change to existing screens, except the defect fix in issue #2
- Any other new functionality
- Any other bug fixes

## 4. Scope control
A new issue is accepted into this project only if it is a direct result of changes made in this project (for example, a regression or defect introduced by them).

Everything else is not worked on. It is logged in the repository with the label `future` and reviewed after the project closes.

Exception: a payment-related issue may be accepted through a change request. The PM writes down its impact on budget and deadline, and it is accepted only if the PO and the sponsor both approve it in writing.

## 5. Success criteria
- Performance test on the pre-production environment: 10,000 payments are injected over 10 minutes, one after another. Each is executed within 0.2 s and none fails after being signed.
- Second confirmation screen is live and requires authentication
- All in-scope issues are closed and verified by testers

## 6. Milestones
| Milestone | Date |
|---|---|
| Requirements and acceptance criteria agreed | 2026-12-12 |
| Development complete | 2026-12-20 |
| Testing complete | 2026-12-27 |
| Release | 2026-12-31, system downtime 23:30 to 00:00 |

Weekend and overtime work is approved. Work during the holiday period is not approved, with one exception: the night work for the release is approved by the board and supported by the developer, because the change is mandatory from 2027-01-01.

## 7. Release and rollback
- Release is done by Allesandro in the downtime window 23:30 to 00:00. A release usually takes about 5 minutes.
- Rollback: restore the previous version. The procedure was validated with DevOps and developers.
- Rollback decision is taken at 23:50 by Vicky, based on test in production with limited session.

## 8. Budget
| Item | EUR |
|---|---|
| Development | 80,000 |
| Testing | 55,000 |
| Contingency | 15,000 |
| **Total** | **150,000** |

## 9. Risks and assumptions
- Tight timeline: only a few days of buffer between testing completion and release
- Single developer: no backup if unavailable
- Testers are also PM and PO; the performance tester is also the developer, so there is no fully independent testing
- A rollback means the goals are not delivered by the deadline
- Assumption: the developer prepares tests in advance, so the testing phase is mainly running them
- Assumption: the pre-production environment is available and can run the 10,000-payment test

## 10. Approval
Sponsor: ____________  Date: ______
Project manager: ____________  Date: ______
Product owner: ____________  Date: ______
