# CareConnect v0.2

[체험 시작 · Open the demo](https://stigma-ahn.github.io/careconnect-demo/)

**Why Patients Miss Care?** 프로젝트에서 제안한 예약 알림, 상담 요청, 예약 변경 절차를 가상 환자 한 명으로 시연하는 웹 앱입니다.

## 1분 체험

1. 환자 화면에서 예약을 확인하고 선호 알림 방식을 선택합니다.
2. 상담 요청에서 교통편과 경제적 어려움을 함께 선택하거나 사유를 비공개로 요청합니다.
3. 예약 변경을 요청합니다. 승인 전에는 기존 예약이 유지됩니다.
4. 의료진 화면에서 상담 사유와 지원 방안을 확인하고 변경을 승인합니다.
5. 환자 화면에서 새 예약과 알림 일정을 확인한 뒤 체험 초기화를 누릅니다.

## What changed in v0.2

The patient sees a receipt, pending counts and a direct link to the staff view. Both views use the same browser-local demo state. The update also improves dialog contrast and preserves requests across reloads when local storage is available.

## Functional validation — 2026-12-21

**PASS (fictional workflow only):** 12 manual checks on the published demo covered patient and staff screens, confirmation, rescheduling approval/decline, consultation choices and private requests, local receipt/status updates, reminder recalculation, reload persistence and reset. See the [functional validation record](VALIDATION_V0.2.md) for the test fixture, expected and observed results, repeatable walkthrough and untested cases. The tests were AI-assisted at the student's request; no real patient data was used.

## Scope

Only fictional appointments are used. The two roles are simulated in one browser without separate access controls. Use the same tab for the walkthrough. No real messages, appointments or referrals are sent. Use fictional choices only and reset after use on shared devices.

The reminder schedule uses example rules based on lead time. Only the long-wait examples were exercised; shorter-wait branches, clinical effectiveness and optimal timing have not been evaluated. Browser-local state is not a secure clinical record, and reset is not a secure-erasure guarantee. The staff view is not a complete rescheduling audit trail. No cross-device synchronization, real messaging, role authentication or clinical backend is implemented.

## Run locally

Download [index.html](index.html) and open it in a browser. No installation is required. Browser storage behavior can vary for local files.
