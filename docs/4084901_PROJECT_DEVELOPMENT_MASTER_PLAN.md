# 4084901 SPORT SCIENCE RESEARCH PROJECT
# แผนพัฒนาและติดตามระบบฉบับหลัก (Development Master Plan)

- Version: 1.0 | วันที่: 26 พฤศจิกายน 2569
- สถานะ: Working Baseline — แผนกำกับงาน ยังไม่ใช่การอนุมัติให้เปลี่ยนระบบทุกส่วน
- Repository: worrawutt-source/worrawutsportsci
- Branch for current Source Integration Candidate: release/phase2-test-rc-2026-11-27

> **หลักการ:** รายวิชากำลังสอน ระบบต้องมีส่วนที่ใช้งานได้จริงให้นักศึกษาและอาจารย์ใช้ระหว่างพัฒนา ไม่หยุดการใช้งานเพื่อรอให้ระบบสมบูรณ์ ส่งมอบเป็นชุดเล็กที่ใช้งานได้ (Incremental Development with Continuous Usable Release)

## 1. วัตถุประสงค์
ใช้เป็นแผนหลักสำหรับทบทวนและติดตามการพัฒนาตลอดโครงการ ระบุขอบเขต ลำดับงาน ผลส่งมอบ เกณฑ์ตรวจสอบ สถานะจริง และประวัติการเพิ่ม/เปลี่ยน/เลื่อน/ยกเลิกฟังก์ชัน ทุกครั้งที่เริ่มงานให้เปิดเอกสารนี้ ตรวจ Change Log/Release Log และตรวจ branch/commit/TEST ล่าสุด ห้ามใช้แผนแทนการตรวจ code ปัจจุบัน

## 2. หลักการพัฒนา
### Teaching-first
- รักษาฟังก์ชันที่นักศึกษาใช้อยู่ เลือกงานที่ช่วยให้ทำ milestone ปัจจุบันได้ก่อน
- ทุกชุดงานต้องส่งมอบฟังก์ชันที่ใช้ได้ ไม่รอทุกโมดูล
- ถ้าฟังก์ชันยังไม่พร้อม ให้ระบุข้อจำกัดและวิธีทำงานชั่วคราวอย่างตรงไปตรงมา
- ปรับลำดับตามปฏิทินการสอนและบันทึกเหตุผล

### Minimal Change / Feature Integration
- ตรวจเฉพาะ code/data ที่เกี่ยวข้อง; ระบุไฟล์และผลกระทบก่อนแก้
- แก้เท่าที่จำเป็น ไม่ refactor ทั้งระบบโดยไม่มีเหตุผล
- ห้ามเปลี่ยน baseline, schema, workflow, production data หรือคะแนนที่อนุมัติแล้วโดยพลการ
- setup.gs เป็น read-only diagnostics ห้ามแก้ เว้นแต่ได้รับอนุมัติแยก
- ห้ามเปลี่ยน Password Hash, GPS/Exam Entry หรือ Clean Setup ของระบบอื่นนอกขอบเขต

### Release safety
พัฒนาใน GitHub branch → ตรวจ Source/diff/static validation → ตรวจความเสี่ยงและแผน rollback → ขออนุมัติการเปลี่ยนแปลง → นำไปใช้กับ GAS/Sheet ชุดเดิมเป็น Incremental Release → ตรวจ workflow ที่เปลี่ยนและติดตามผลจริง

**แนวทางที่ผู้รับผิดชอบยืนยันล่าสุด (27 พ.ย. 2569):** ระบบกำลังพัฒนาและใช้งานควบคู่กัน ไม่ได้มี TEST GAS หรือ TEST Sheet แยก และไม่ต้องสร้างชุดใหม่เพื่อรองรับการพัฒนา การใช้ branch ใน GitHub เป็นการตรวจ Source ไม่ใช่การสร้าง deployment หรือฐานข้อมูลแยก

เมื่อไม่มี isolated TEST environment:
- ห้ามเรียกการทดสอบที่เขียน/ลบ/เปลี่ยนข้อมูลจริงว่า TEST ที่ปลอดภัย
- แยก Static/Read-only validation ออกจากการทดสอบ workflow ที่มี side effect
- ตรวจ deployment, frontend pin, Script Properties และ database target จากผู้ดูแลระบบก่อน release ทุกครั้ง
- ทดสอบการเปลี่ยนแปลงที่มีผลต่อข้อมูลด้วยขอบเขตเล็กที่สุด มีแผน recovery และได้รับอนุมัติจากผู้รับผิดชอบ
- ห้ามสร้าง GAS/Sheet ใหม่หรือแก้ production data โดยอัตโนมัติ
- ห้ามอ้างว่า Runtime/UAT/Deployment ผ่านหากไม่มีหลักฐานจริง

## 3. เป้าหมายและผู้ใช้งาน
- STUDENT: เห็นงาน ทำ draft/submit อ่าน feedback แก้ไขและส่งใหม่
- ADVISOR: เห็นกลุ่มที่รับผิดชอบ ตรวจงาน ให้ feedback/endorsement ติดตามความก้าวหน้า
- COURSE COORDINATOR/ADMIN: จัดการงาน ติดตามทุกกลุ่ม ประสาน Advisor ตรวจ submission และให้ feedback ตามสิทธิ์

รายวิชามุ่งให้นักศึกษาจัดทำ proposal บทที่ 1–3 และเครื่องมือวิจัย/แผนตรวจสอบคุณภาพ ไม่ได้กำหนดให้เก็บข้อมูลจนได้ผลวิจัยในรายวิชานี้

## 4. System Scope
1. Authentication, role access, session/password
2. Group/member/account linking
3. Advisor nomination and approval
4. Assignment/Task/Milestone
5. Submission/version history/duplicate protection
6. Advisor review/endorsement/revision feedback
7. Course-level monitoring and feedback
8. Action Queue, dashboard counts, direct links, notifications/email tracking
9. Advisor supervision records
10. Research templates: Concept, Chapter 1, Chapter 2, Chapter 3, Instruments
11. Final proposal compilation and DOCX/PDF export
12. Assessment Module
13. Admin, audit, backup/restore, error monitoring, privacy/security

**Out of scope now:** Full REC submission/approval workflow. Proposal data should be reusable for future REC preparation, but course approval is not REC Approval; no data collection before required ethics approval.

## 5. Release prioritization
Priority: (1) students cannot work/submit, (2) data lost/duplicated/status mismatch, (3) reviewer cannot receive/review, (4) user cannot see next action, (5) manual tracking burden, (6) enhancement.

Each release records problem, users, scope/files, user outcome, tests, known limitations, recovery/rollback, status and evidence. Status: Planned / In Progress / In TEST / Accepted / Released / Deferred / Blocked. Released requires evidence, not merely a commit.

## 6. Workstreams

### A — System Stabilization
A1 Authentication/Role: student/advisor/admin login; server-side role checks; session/logout/expiry; password setup/change; invitation acceptance; prevent cross-role API access.
A2 Group/account linking: group/member consistency, duplicate membership, wrong group link, authorized member changes and audit.
A3 Advisor nomination: student nomination, Coordinator approve/reject, consistent status across roles, duplicate approval protection.
A4 Email Delivery Tracking: recipient/type/time/status/error; admin view of sent/failed/pending; safe resend without duplicate approval/action; no credentials or unnecessary personal data in logs.
A5 Duplicate submission/response consistency: double-click/retry protection; server guard/idempotency; success UI reflects actual DB result; timeout checks current status before retry; failure never shows success.
**Release A:** critical usage blockers fixed; related regression tests pass.

### B — Assignment & Review Workflow (teaching-critical)
B1 Assignment fields: ID, course/group target, title/instructions, creator, due date, task type/template, status, optional attachment. Coordinator creates/assigns; student sees own tasks; assignment edits do not damage old submissions.
B2 Submission: Draft, Submit actor/time, duplicate guard, submitted version locked, Revision Required editable, resubmit creates new version, history/status/date shown clearly.
B3 Advisor review: only assigned groups; review submitted version; Approve/Endorse or Revision Required as task requires; feedback/reviewer/time/version recorded; student notified; old feedback retained.
B4 Course Coordinator monitoring: sees student submissions and advisor endorsement; inspect/feedback by permission; course feedback is separate from advisor endorsement; revision notifies student and advisor.
B5 Action Queue/Notification: first pending list/count/badge/direct link; then email when core workflow stable. Student: assignment/feedback/revision. Advisor: new submission/resubmission. Coordinator: submitted/endorsed/pending review. Track delivery and safe resend.
**Release B:** student submit → advisor review/feedback → revise/resubmit works; Coordinator can monitor, even if advanced email is still pending.

### C — Research Task Templates
Use one assignment/submission/review engine with structured task-specific forms, not one generic text blob.
C1 Concept: Thai/English title, rationale/concept, objectives, research question if required, target/site preliminary, advisor feedback/endorsement.
C2 Chapter 1: sections from confirmed Course Outline/format (e.g. background, problem, objectives, scope, definitions, significance). This list is not an approved template until checked against source document.
C3 Chapter 2: sections, related studies, bibliography metadata, citations/references, edit history.
C4 Chapter 3: design, population/sample, inclusion/exclusion, variables/operational definitions, instruments/quality checks, procedure, analysis, ethics/privacy.
C5 Instruments: files/version, quality-check plan/evidence; do not claim validity/reliability without evidence.
C6 Template versioning: each template has version; prior submissions immutable; changes apply to new tasks or approved migration; test template update against old records.
**Release C:** enable templates one by one according to teaching milestones.

### D — Advisor Supervision
D1 Dashboard: assigned groups, milestone progress, pending submissions, revisions, overdue, direct links.
D2 Supervision Record: date/mode/participants, discussion, feedback/decision, student next tasks, optional next follow-up, history.
D3 Milestones: Concept → Ch1 → Ch2 → Ch3 → Instruments → Final Proposal. Status based on submission/review evidence; student cannot self-mark approved; Advisor endorsement gates only where required.
**Release D:** advisor can track progress and record supervision; milestone-based, not compulsory weekly meetings.

### E — Final Proposal Compilation & Export
Compile approved/current versions of Ch1–3, references and instruments according to confirmed format; generate editable DOCX and fixed PDF; test Thai fonts/page breaks/TOC/headings/tables/figures/references; record export date/template version/history; never overwrite source submission.
**Release E:** export proposal to DOCX/PDF.

### F — Assessment Module
Preserve approved 100 points:
- A1 Progress presentation: 10
- A2 Proposal presentation: 30
- A3 Final proposal report: 20
- A4 Advisor assessment: 30
- A5 Peer assessment: 10
Functions: approved rubric, group/individual scores separated, evaluator/time, range/total validation, permission, preview before publication, audit score changes, peer assessment confidentiality.
**Release F:** assessment components work and are auditable; no weight changes without approval.

### G — Administration, Security & Privacy (continuous)
Admin dashboard; group/advisor/status filters; audit log; backup and tested restore; error monitoring; file access control; session/password; XSS/HTML injection/input validation; IDOR/cross-group access tests; data minimization; privacy in email/log/export; retention/deletion policy. Security/regression review every release.
**Release G:** operational and privacy/security controls suitable for live use.

## 7. Teaching-first roadmap
These are flexible increments, not sequential gates that block all development:
- R0 Preserve current usable system; document existing functions
- R1 Critical reliability: login/role/group/duplicate submission/response mismatch
- R2 Basic Assignment & Submission: task, draft, submit, status
- R3 Advisor Review: feedback, revision, version history
- R4 Coordinator Monitoring: submitted/endorsed/pending visibility
- R5 Action Queue/Notification: counts, direct links, email tracking/resend
- R6 Concept + currently needed template
- R7 Chapter 1–3 and instruments, one template at a time
- R8 Advisor supervision dashboard/records
- R9 Final proposal compilation/export
- R10 Assessment Module
- R11 Admin/security hardening
Move work earlier when teaching requires it; record change and retain data/permission/security standards.

## 8. Starting status (context only; verify current code)
- Student submission UI lock/revision behavior was developed in prior branch work; verify current code/tests before calling Released.
- MEETING_SUBMISSIONS table: user confirmed successful creation in TEST; **do not rerun migration without checking first**.
- database_migrations.gs commit: b295941c94231d1c5281c8580273b84dc7be7446; TEST-gated; setup.gs unchanged.
- Full Assignment/Review, templates, supervision, export, assessment: deliver by usable increments; verify current branch/PR first.
This is project context, not live repository audit.

## 9. Definition of Done
1. Requirement matches approved scope
2. Server-side permissions verified
3. UI/status matches actual data
4. Duplicate/retry/error behavior tested
5. Data preserved; migration/rollback documented if needed
6. Happy path and critical failures tested
7. Related regression passes
8. TEST review/acceptance evidence where required
9. Known limitations recorded
10. Commit/PR/test evidence linked
11. Plan, Release Log, Change Log updated
12. No unsupported claim of test/deploy/acceptance

## 10. Change Control
For each new/changed feature: record request; reason/user/teaching impact; database/API/role/workflow/UI/notification/test/data impact; check approved baseline; propose scope/files; obtain approval before schema/workflow/production/assessment/security baseline changes; implement minimal change and test; update plan/status/evidence; preserve history.

Change types:
- A Bug Fix: no intended behavior change
- B Minor Feature: no major schema/permission/workflow change
- C Workflow/Data Change: status/approval/schema; impact analysis + approval
- D Baseline/Security/Assessment: approved scope, production, security or scores; explicit approval required

## 11. Change Log (append new entries; never erase history)
| 2026-11-27 | RC-001 | Release preparation / Source integration | Assemble Phase 2 modular source into TEST RC0 from `feat/responsive-workspace-layout` (`abd6a7127c589fc6869277e54f4fa692209c84c6`); restore the existing canonical Master Plan path on the RC branch; document exclusions and validation | Avoid duplicate merges from ancestor branches; keep divergent `MEETING_SUBMISSIONS` migration out because current approved meeting workflow uses `MEETING_REPORTS` | RC branch created; static JS/API/pin checks PASS; GAS runtime/TEST/UAT/deployment pending |
| Date | ID | Type | Change | Reason/Impact | Status/Evidence |
|---|---|---|---|---|---|
| 2026-11-26 | CHG-002 | Planning | Master Plan becomes continuously updated source of truth | Continuity across work sessions | v1.0 |
| 2026-11-26 | CHG-001 | Planning | Adopt usable incremental releases | Course is in progress; students need system now | v1.0 |
| 2026-11-26 | CHG-003 | C Workflow/Data Change (approved) | Add structured online advisor meeting report form; retain legacy PDF records; distinguish upcoming meetings from due reports | Replace student PDF upload with in-system form and prevent false pending counts; implementation branch `perf/perf-01-advisor-dashboard-load`, TEST/UAT pending | Approved; source implementation committed on feature branch, not deployed |
| 2026-11-26 | CHG-004 | UI/Workflow correction (approved by user request) | Fix missing input controls; remove Student group dropdown; use Thai Buddhist date picker; show submitted state without disabled form; allow partial drafts | Screenshot review found local field controls were not appended; correct scoped DOM rendering and draft/submission UX | Source committed on feature branch; static checks PASS; TEST/UAT pending |

## 12. Release Log (actual delivery only)
| Release | Date | Scope | Test evidence | User acceptance | Deployment | Status |
|---|---|---|---|---|---|
| R0 | — | Current usable baseline | — | — | To verify |
| R1+ | — | Teaching readiness review | — | — | Planned |

## 13. Risk Register
| ID | Risk | Mitigation | Status |
|---|---|---|---|
| K01 | DB save succeeds but UI shows error/status mismatch | response consistency, idempotency, check status before retry | verify/fix |
| K02 | users cannot find pending work | action queue, count, direct link | planned |
| K03 | template update damages old submission | immutable versions/template versioning | planned |
| K04 | development lags teaching calendar | teaching-first usable releases | active |
| K05 | cross-group data exposure | server authorization, access tests, audit | continuous |
| K06 | email failure/resend duplicates action | delivery tracking, safe resend | planned/verify |

## 14. Next action — TEST Release Candidate validation

Current action (2026-11-27): validate RC0 before starting new feature work.
1. Use a separate TEST Apps Script copy/project and preserve its manifest and Script Properties.
2. Sync the 13 numbered backend modules plus `code.gs`; keep `setup.gs` unchanged.
3. Verify the database configuration is TEST-only, then create a TEST deployment.
4. Run login/role, group/advisor assignment, topic draft-submit-review, progress report, online meeting report, Coordinator dashboard, Advisor review queue, menu badge, assessment, and session-refresh smoke/regression tests.
5. Complete browser visual checks on Notebook, Tablet/iPad, and Mobile; record actual results and known issues in `project/STATUS.md`.
6. Do not merge to `main` or deploy production until TEST UAT is accepted.

The teaching-readiness checks remain the acceptance focus; this RC assembly is source preparation only and is not a Release Log delivery.

## 15. Internal sources
- แผน.txt — System Stabilization, Research Workflow, Advisor Supervision, Assessment, Administration/Security
- Phase 1 System Analysis & Design Revised Draft v1.1 — accepted design baseline
- Confirmed Course Outline/course documents — authority for course structure and scores
- Repository: worrawutt-source/worrawutsportsci

If this plan conflicts with a user-approved Course Outline or baseline, the approved source takes precedence; document the reconciliation in Change Log.


## 16. CHG-003 — Online Advisor Meeting Report (Approved 2026-11-26)

Approved scope:
- Replace student PDF upload UI for advisor meeting records with structured in-system fields based on the prior meeting record: meeting date; work completed before meeting; 3 Agenda items; problems/barriers; advisor consultation summary; 3 follow-up actions with due dates.
- Student group representative may save draft and submit; advisor reviews/approves or returns for revision; Course Coordinator monitors status.
- Add new additive sheet `MEETING_REPORTS`; retain existing `MEETING_FILES` and PDF records as read-only historical entries. Do not delete or migrate old PDF content into fields.
- Monitoring marks sessions UPCOMING until an actual meeting attendance record exists; only recorded meetings without a report count as NOT_SUBMITTED. Submitted reports remain visible regardless of attendance entry.
- Preserve role and group authorization, audit logging, and use batched row updates. Do not edit `setup.gs`.

Implementation evidence (latest UI correction):
- Implementation branch: `perf/perf-01-advisor-dashboard-load`
- Backend pin commit: `890c749c27f9950ae247c5c41ecc992cc97ca627`
- Client commit / immutable Frontend pin: `8252ee9dd9136b57699640fc92895d6e3d0ae420`
- Styles commit: `0e9c0c2eede8fa59d7e90035ab2da743f98159a5`
- Static cross-file and JavaScript syntax checks: PASS
- GAS runtime, TEST deployment, and UAT: NOT TESTED / PENDING
- Production: unchanged

Note: The plan's earlier starting-status reference to `MEETING_SUBMISSIONS` reflects its earlier project context. This implementation branch's inspected baseline uses `MEETING_FILES`; the additive `MEETING_REPORTS` schema is separate and preserves that legacy sheet. Confirm the actual TEST database before any schema setup or deployment.


## 17. CHG-004 — Meeting Report UI Correction (2026-11-26)

After reviewing the student screenshots, the user requested these corrections:
- Remove the redundant page-level meeting title marked for deletion; retain the descriptive meeting-form title.
- Do not show the group selector to Students; show their assigned group name and research/advisor/member context as static information. Advisor group selection remains available.
- The prior form fields were not interactive because the local `el()` helper accepts one text argument and ignored additional child controls. Scope the fix to the meeting report form using a DOM builder that explicitly appends controls; do not alter the global helper and risk unrelated screens.
- Render visible textareas with clear labels/placeholders and separate Agenda 1–3 and follow-up action 1–3 fields.
- Use explicit day/month/Buddhist Era year selects; convert selected dates to ISO Gregorian for the existing backend date schema. Display report and due dates in Thai Buddhist Era.
- After SUBMITTED or VERIFIED, show submitted/review status and the saved record, and hide the edit form instead of leaving disabled controls on screen. Keep DRAFT and REVISION_REQUIRED editable as permitted.
- Save Draft may persist partial content; Submit must validate required content and all dates on both client and server.

Verification: Client and GAS JavaScript syntax compile PASS; static cross-file checks PASS; GAS runtime/browser, TEST deployment, and UAT remain pending. Production is unchanged.


## 18. MEETING-ONLINE — Full-width fields and per-meeting data behavior (2026-11-26)

Change approved from student UI screenshot review:
- Use a single-column form layout and full-width textareas for each narrative topic, with improved textarea height, spacing and readability.
- Stack the three follow-up tasks vertically; task descriptions are full width and due-date controls remain clearly associated with each task.
- Meeting report data remains separate for each group and meeting number. The existing backend retrieves by `GROUP_ID + MEETING_NO`; changing the meeting selector loads that meeting's saved report, or clears the fields if no report exists. It does not carry over or overwrite another meeting's data.
- Warn before changing meeting number when the current form contains unsaved edits; cancelling restores the previous meeting selection.

Implementation branch: `perf/perf-01-advisor-dashboard-load`
- Client commit / immutable Frontend pin: `81215bae9ffabdf59eca7b0d52e5082f1bdf8e19`
- Backend pin commit: `ea6ac4e227ca51762b8d5e8a67aa66beb3d85ae1`
- Styles commit: `65e4729baef41f67cd2e647c891fef78141ad383`
- Static syntax and consistency checks: PASS
- GAS runtime/browser test, TEST deployment, UAT: PENDING / NOT TESTED
- Production: unchanged


## 19. MEETING-ONLINE — Single agenda and next-action fields; menu label (2026-11-26)

Approved refinement superseding the earlier three-agenda/three-task UI arrangement:
- Student meeting report has one full-width consultation-points textarea. Agenda 2 and Agenda 3 inputs are removed; students enter all points in this single field.
- Follow-up plan has one full-width next-actions textarea and one Thai Buddhist Era due-date picker. Numbered task 1/2/3 cards are removed.
- Student, Advisor, and Admin menu label is standardized as “บันทึกการเข้าพบที่ปรึกษา”. Legacy route names remain accepted to preserve saved-menu compatibility.
- Backend uses existing MEETING_REPORTS schema: stores the single agenda and next-action text in the first legacy columns, clears unused columns 2/3, and validates one field each. No schema migration/new sheet.
- Legacy reports are presented compatibly: old agenda text is combined into the new consultation textarea; old action descriptions and due dates are combined into the single action textarea, with the first prior due date selected in the date picker.

Implementation branch: `perf/perf-01-advisor-dashboard-load`
- Client commit / immutable Frontend pin: `ad55f12d49832a347ff8d8a20a94af618cb6a3ae`
- Backend behavior commit: `e99dc4f05cf7c6ff6fe1bc380fb7e0c67426e037`
- Backend pin commit: `17c9279e47ac410a9a18d58c2402c9e2bc027f01`
- Static syntax and consistency checks: PASS
- Runtime, Browser, TEST deployment and UAT: NOT TESTED / PENDING
- Production: unchanged


## 20. STUDENT-MENU — Approved student navigation order (2026-11-26)

Student navigation order on the PERF-01 development branch:
1. ข้อมูลของกลุ่ม
2. เอกสารโครงร่าง
3. บันทึกการเข้าพบที่ปรึกษา
4. รายงานความก้าวหน้า
5. งานกลุ่ม
6. ข้อเสนอแนะ
7. ประเมินเพื่อน

The student menu omits `หัวข้อวิจัย` and `ผลการประเมิน` from navigation only; existing features/routes are retained. The progress menu label was renamed from `ความก้าวหน้า` to `รายงานความก้าวหน้า`, and the peer assessment label was shortened from `ประเมินเพื่อน A5` to `ประเมินเพื่อน`; Client preserves old route labels as compatibility aliases.

Implementation branch: `perf/perf-01-advisor-dashboard-load`
- Backend menu commit: `19217e33427d3028ff0fe910f5113e5d45f259dd`
- Client route/label commit and immutable Frontend pin: `bc52450ace9fa702ebafe42781b902c9d8da8171`
- Backend pin commit: `33a39fb1a1a43c10aa26bdfb2e053d96b9e475c3`
- Static syntax, menu order, route alias, and pin verification: PASS
- Runtime, TEST deployment, and UAT: PENDING; Production unchanged


## 21. ADVISOR-MEETING-DETAIL — Click to read meeting reports (2026-11-26)

Source inspection confirmed that `MEETING_REPORTS` already stores structured meeting reports and `apiListMeetingReports(token, groupId, meetingNo)` already returns the latest report for the selected meeting. The existing API requires a valid session and `assertGroupAccess_()`; for Advisor access, the group must be active and have an approved assignment for the authenticated Advisor user ID.

Implementation on `perf/perf-01-advisor-dashboard-load`:
- Added Advisor-only `apiAdvisorGetMeetingMonitoring(token)` to provide status metadata for only the groups returned by `getAdvisorAssignedGroups_()`.
- Added a status matrix to the Advisor meeting page. Submitted online reports and legacy PDF records are clickable; clicking a status selects the group/meeting and opens the existing report-detail flow, reusing `apiListMeetingReports` and `apiListMeetingPdfs`.
- No new sheet, schema, migration, or report storage API was introduced. Student form, save/submit, Advisor review and Admin-only monitoring remain unchanged.

Commits:
- Status API: `1fc654a831282ab4a26f75675228e429063d5c01`
- Client matrix: `4c5ab251c2c1a2ac66f413b454f468111f2bd371`
- Styles: `f6c5594930d603e21a4a87ffa9c32dbafa34d211`
- Backend frontend pin: `21a82537ae71950c40edd9107a70c10281a8d1e7`
- Frontend immutable pin: `4c5ab251c2c1a2ac66f413b454f468111f2bd371`

Static syntax and authorization/cross-file checks: PASS. Runtime/Browser, TEST deployment and UAT: NOT TESTED / PENDING. Production unchanged.


## 10. แนวทางปฏิบัติการปัจจุบัน — พัฒนาและใช้งานระบบชุดเดิม

การตัดสินใจล่าสุดของผู้รับผิดชอบโครงการ ณ 27 พฤศจิกายน 2569 คือ ใช้ GAS และ Google Sheet ชุดเดิมระหว่างพัฒนา ไม่สร้าง TEST GAS หรือ TEST Sheet เพิ่ม การพัฒนา Source ให้ใช้ GitHub branch เพื่อแยกการเปลี่ยนแปลง ตรวจ diff และทำ Static Validation ก่อน

Release ต้องเป็น Incremental และมีการตรวจสอบความเสี่ยงตามผลกระทบต่อข้อมูลจริง การตรวจ Source หรือการ commit ไม่ถือว่า Runtime Test, UAT หรือ Deployment ผ่านแล้ว หากยังไม่มีหลักฐานจากระบบที่ใช้งานจริงให้ระบุ BLOCKED/NOT TESTED อย่างตรงไปตรงมา

Source Integration Candidate ปัจจุบัน: `release/phase2-test-rc-2026-11-27`. Branch นี้เป็นผู้สมัคร Source เท่านั้น ไม่ได้หมายความว่าโค้ดถูก deploy แล้ว และไม่เปลี่ยน GAS/Sheet ที่กำลังใช้งาน


## 22. CHG-005 — Course Coordinator Read-only Review Workspace (2026-12-02)

Approved by owner: Course Coordinator may open and read submitted student work and provide course-level feedback only. Course Coordinator must not approve, reject, return work for revision, or alter Advisor review status/decision.

Implementation increment under R4 — Course Coordinator Monitoring:
- Add a dedicated “ตรวจงานรายวิชา” menu for ADMIN/Course Coordinator.
- Load active group directory with minimal metadata; load submitted work on demand when a group is opened.
- Show submitted research-topic versions, submitted progress reports, and active proposal files with existing Advisor status/comment.
- Reuse existing ADVISOR_FEEDBACK storage with distinct COURSE_COORDINATOR_* RELATED_TYPE; no new sheet/schema/migration.
- Add server-side ADMIN-only feedback endpoint with group/artifact ownership validation and audit log. Feedback does not change Advisor workflow/status.
- Student Feedback page identifies whether feedback came from Advisor or Course Coordinator.
- Reuse Phase 1 reading controls for submitted content; no new assessment criteria or score changes.

Release evidence must distinguish static source validation from GAS runtime, Browser, performance, TEST/UAT and deployment. setup.gs remains read-only. Production remains unchanged until explicit deployment approval.


Next Action for this increment: review Draft PR #7, then owner-authorized sync to the existing TEST environment and run UAT for menu visibility, group search, submitted topic/progress/file reading, feedback persistence and Student Feedback visibility, unchanged Advisor status, role denial, and invalid group/artifact rejection. Do not create another GAS/Sheet or deploy Production. After R4 acceptance, continue R5 Action Queue/Notification by inspecting existing counts, direct links, and email queue before changing them.
