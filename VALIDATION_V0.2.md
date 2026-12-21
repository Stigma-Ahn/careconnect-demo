# CareConnect v0.2 — Functional validation record

**Test date:** 2026-12-21 (KST)  
**Result:** PASS — tested fictional workflow only (12 functional checks).  
**Method:** AI-assisted manual browser interaction at the student's request, supplemented by source inspection. This was not independent student testing, automated cross-browser testing, clinical validation, or a security audit.

- Live test target: [GitHub Pages demo](https://stigma-ahn.github.io/careconnect-demo/).
- Source inspected: [index.html at 503378d](https://github.com/Stigma-Ahn/careconnect-demo/blob/503378daaaf73b23a0a4b1748a9a220cf2fe291d/index.html). The published UI was tested; no byte-for-byte deployment comparison was performed.
- Fixture: one fictional patient in one browser/tab; initial appointment January 16, 2027 at 14:00, booking December 17, 2026. No real patient information was entered.

## Observed manual results

| ID | Action / expected behavior | Observed result | Status |
|---|---|---|---|
| CC-01 | Open patient view; confirm appointment and reminder details render | Initial appointment, 30-day lead time and Jan 9/14 text-message examples displayed | PASS |
| CC-02 | Open simulated staff view; show received requests and counts | Two consultations and one change request displayed, matching submitted fictional choices | PASS |
| CC-03 | Confirm attendance | Confirmed badge and history entry; confirmation button disabled | PASS |
| CC-04 | Submit rescheduling request only after choosing an available date | Empty selection disabled submission; Jan 20 at 15:30 submitted; original date retained while pending, duplicate pending request prevented | PASS |
| CC-05 | Approve replacement date from staff view | Patient date became Jan 20 at 15:30, confirmation reset to required, lead time became 34 days | PASS |
| CC-06 | Request a second change (Jan 25 at 13:30), then keep original appointment | Staff marked request as keeping original; Jan 20 at 15:30 and its reminders remained unchanged | PASS |
| CC-07 | Request consultation; select transportation and financial difficulty | Empty selection disabled submission; both choices appeared in the staff card and history, with support suggestions | PASS |
| CC-08 | Select private consultation after choosing transportation | Private selection cleared the specific reason; staff card showed private consultation only | PASS |
| CC-09 | Mark consultations reviewed and approve change | Staff pending counts fell from 2 consultations + 1 change to 0; review and approval appeared in patient history | PASS |
| CC-10 | Change preferred channel to phone and approve new date | Reminder examples updated from Jan 9/14 to Jan 13/18 in preferred channel, phone; no messages actually sent | PASS |
| CC-11 | Reload with pending requests and again after approval | Pending requests, confirmation, channel and history survived first reload; approved date and updated reminders survived subsequent reload | PASS |
| CC-12 | Confirm reset and reload; inspect both views | Jan 16 appointment and initial text-message examples restored; staff lists empty; initial state persisted across reload | PASS |

### Trace of the tested appointment

| Stage | Appointment (local demo display) | Reminder examples |
|---|---|---|
| Initial fixture | 2027-01-16 14:00 | Jan 9 and Jan 14 (text) |
| First request pending | 2027-01-16 14:00 | Same dates, phone selected |
| First request approved | 2027-01-20 15:30 | Jan 13 and Jan 18 (phone) |
| Second request declined | 2027-01-20 15:30 | Jan 13 and Jan 18 (phone) |
| Reset | 2027-01-16 14:00 | Jan 9 and Jan 14 (text) |

The staff card suggested social-work support with patient consent; marking a request reviewed did not constitute a real consultation or referral. No functional failures were observed in the exercised scenarios.

## Boundaries and untested cases

| Area | Status and implication |
|---|---|
| Patient-to-staff information flow | Verified only for two simulated views sharing one browser's state; no network transmission, other device or real staff account. |
| Persistence | Browser localStorage (`CareConnect.demo.02`) under ordinary reloads. Reset replaces fictional state; not a secure erasure guarantee. |
| Reminder timing | The 30-day and 34-day examples used 7- and 2-day offsets; shorter-wait branches exist in code but were not covered by the available UI dates. Optimal timing and real delivery are untested. |
| Records | Staff rescheduling state retains the most recent change; patient history logs outcomes. Not an audited clinical record system. |
| Infrastructure and security | No backend, server database, separate authentication/authorization, real messages, actual bookings/referrals or verified clinical data protection. Never enter real patient data. |
| Test coverage | No full browser/device/accessibility matrix, concurrency or storage failure test, performance or formal security assessment. |
| Clinical evaluation | No patient enrollment, measured attendance improvement, workload reduction, clinical outcomes or AI prediction model. |

## Repeat the walkthrough

Open the demo in a separate browser context containing no existing records. With fictional choices only, confirm the appointment, set the channel to phone, submit a combined transport/financial consultation and a private consultation, then request Jan 20 at 15:30. Reload, verify staff pending counts, mark both consultations reviewed, and approve the change. Return to patient view, check the new appointment and reminder dates, and reload. Request Jan 25 at 13:30, keep the existing booking from staff view, then check the patient date. Reset the fictional test state and reload; verify both queues are empty. Dates are fixture-specific and not recommendations for real patients.

**Conclusion:** The exercised local workflow is suitable as a fictional research demonstration. It is not proof of clinical efficacy, medical safety, or deployment readiness, and is not a substitute for a real appointment system. The test state was reset after the walkthrough. Student review and presentation-device verification are still recommended.
