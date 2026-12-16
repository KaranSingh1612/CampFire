# contract/04_api.md — every endpoint, request and response (prefix /api/v1)

Roles: **S** student, **A** admin (master also allowed), **M** master only, **any** logged-in active user. All data is scoped to the caller's room. Types: `?` = optional/null. Datetimes ISO UTC.

## Shared response shapes
```
UserOut        {id, username, full_name, role, status, created_at}
RoomOut        {id, name, code, approval_mode, block_placed_reapply, allow_higher_package}
AuthOut        {access_token: str|null, token_type: "bearer", status: "active"|"pending", user: UserOut|null}
CustomField    {label: str(<=60), value: str(<=500)}
Reason         {code, message}
PostingCard    {id, company_name, role_title, job_type, package_lpa?, location?, deadline, status, created_at,
                eligible: bool|null (null for admins), is_saved: bool, applied_status: str|null, applicant_count: int|null (admins only)}
PostingDetail  {id, company_name, role_title, description, deadline, job_type, package_lpa?, location?, application_link?,
                test_date?, interview_date?, min_cgpa?, allowed_branches: [str], max_backlogs?, graduation_year?,
                custom_fields: [CustomField], status, created_at, created_by_name,
                eligibility: {eligible: bool, reasons: [Reason]}|null (students only), is_saved, applied_status?, applicant_count?}
ProfileOut     {user_id, full_name, roll_number, branch?, cgpa?, graduation_year?, backlogs, phone?, email?, skills: [str],
                linkedin?, github?, resume_link?, is_placed, placed_package?, is_complete: bool}
ApplicationOut {id, posting_id, status, notes, created_at, updated_at, company_name, role_title, deadline}
ApplicantOut   {application_id, student_id, full_name, roll_number, branch?, cgpa?, status, created_at}
```

## Auth (public unless stated)
| Endpoint | Body | Result |
|---|---|---|
| POST `/auth/rooms` | `{room_name, room_code(4-20, A-Z0-9-), room_password, admin_password, username, full_name, password}` | 201 AuthOut. Creates room + master admin (role master_admin, active), audit `room.created`. 409 if code taken. |
| POST `/auth/join/admin` | `{room_code, admin_password, username, full_name, password}` | 201 AuthOut (role admin, active), audit `admin.joined`. 401 generic "Invalid credentials" on wrong code/key. 409 username taken. |
| POST `/auth/join/student` | `{room_code, room_password, roll_number, full_name, password}` | 201 AuthOut. Creates user + empty profile. If room.approval_mode: status "pending", access_token null, user null. 409 roll number taken. |
| POST `/auth/login` | `{room_code, username, password, login_as: "admin"\|"student"}` | 200 AuthOut. Unknown room/user/wrong password/wrong login_as => 401 "Invalid credentials". Pending => 403 "Your account is awaiting approval". Rejected/removed => 403 "Account not active". |
| GET `/auth/me` (any) | – | `{user: UserOut, room: RoomOut}` |

## Room
| GET `/room` (any) | – | RoomOut |
|---|---|---|
| PATCH `/room` (M) | any of `{name, approval_mode, block_placed_reapply, allow_higher_package}` | RoomOut, audit `room.settings_changed` |
| PUT `/room/passwords` (M) | `{room_password?, admin_password?}` | 204, audit `room.password_changed` |

## Users
| GET `/users` (A) | `?role&status&q&page&page_size` (q matches name or username) | Page of `{id, username, full_name, role, status, branch?, cgpa?, is_placed}` |
|---|---|---|
| POST `/users` (A) | `{roll_number, full_name, password}` | 201 UserOut (student, active) |
| PATCH `/users/{id}/status` (A) | `{status: "active"\|"rejected"}` (only for pending students) | UserOut; approve => notification `account_approved` + audit `student.approved`; reject => audit `student.rejected` |
| PATCH `/users/{id}/placed` (A) | `{is_placed: bool, placed_package?: float}` | 204, audit `student.marked_placed` |
| DELETE `/users/{id}` | A may remove students; **only M may remove admins**; master cannot be removed | 204, sets status `removed`; audit `student.removed` / `admin.removed` |
| GET `/users/{id}/profile` (A) | – | ProfileOut |

## Profile
| GET `/profile` (S) | – | ProfileOut |
|---|---|---|
| PUT `/profile` (S) | `{full_name, branch, cgpa(0-10), graduation_year(2000-2100), backlogs(>=0), phone?, email?, skills: [str], linkedin?, github?, resume_link?}` | ProfileOut (branch stored uppercase) |
`is_complete` = branch, cgpa, graduation_year all present.

## Postings
| GET `/postings` (any) | `?q&status&eligible_only&saved_only&page&page_size` | Page of PostingCard, newest first. Students: fill eligible/is_saved/applied_status. Admins: eligible null, applicant_count filled. |
|---|---|---|
| POST `/postings` (A) | `{company_name*, role_title*, description*, deadline*, job_type?, package_lpa?, location?, application_link?, test_date?, interview_date?, min_cgpa?, allowed_branches?, max_backlogs?, graduation_year?, custom_fields?}` (*required, 422 if missing; custom_fields max 10) | 201 PostingDetail. Audit `posting.created`. Notifies eligible active students `new_job` (link `/app/jobs/{id}`). |
| GET `/postings/{id}` (any) | – | PostingDetail |
| PATCH `/postings/{id}` (A) | any posting field | PostingDetail, audit `posting.updated` |
| POST `/postings/{id}/close` (A) | – | PostingDetail, audit `posting.closed` |
| DELETE `/postings/{id}` (A) | – | 204; 409 if it has applications; audit `posting.deleted` |
| GET `/postings/{id}/applications` (A) | `?status&branch` | list[ApplicantOut] |

## Eligibility (used by apply, feed badge and detail)
Collect ALL failing reasons. Codes in order:
`POSTING_CLOSED` (status closed) · `DEADLINE_PASSED` (now > deadline) · `ALREADY_APPLIED` (existing application with status != withdrawn) · `PROFILE_INCOMPLETE` (branch/cgpa/graduation_year missing; then SKIP the next four rules) · `CGPA_TOO_LOW` (min_cgpa set and cgpa < min_cgpa; equal passes) · `BRANCH_NOT_ALLOWED` (allowed_branches non-empty and branch not in it, case-insensitive) · `TOO_MANY_BACKLOGS` (max_backlogs set and backlogs > max_backlogs) · `WRONG_BATCH` (graduation_year set and differs) · `ALREADY_PLACED` (room.block_placed_reapply and profile.is_placed, unless room.allow_higher_package and both packages known and posting.package_lpa > placed_package).
Empty/null criteria = rule skipped. Messages are friendly sentences (e.g. "Minimum CGPA is 7.0; yours is 6.8.").
Apply HTTP mapping: only `ALREADY_APPLIED` => 409; any other failure => 422 `NOT_ELIGIBLE` body.

## Applications
| POST `/postings/{id}/apply` (S) | – | 201 ApplicationOut (re-apply after withdraw reuses the row, status back to applied). Writes history row. |
|---|---|---|
| GET `/applications/mine` (S) | `?status` | list[ApplicationOut], newest first |
| PATCH `/applications/{id}/status` (A) | `{status}` | ApplicantOut. Writes history, notifies student `status_changed`, audit `application.status_changed`. If `selected`: profile.is_placed=true, placed_package=posting.package_lpa. |
| PATCH `/applications/{id}/notes` (S, own) | `{notes}` | ApplicationOut |
| POST `/applications/{id}/withdraw` (S, own) | – | ApplicationOut (status withdrawn) |
| GET `/applications/{id}/history` (A or owner) | – | list[`{status, changed_at, changed_by_name}`] |

## Bookmarks
GET `/bookmarks` (any) → list[PostingCard]. PUT `/postings/{id}/bookmark` (any) → 204 (idempotent). DELETE `/postings/{id}/bookmark` → 204.

## Announcements
GET `/announcements` (any) `?limit=50` → list[`{id, body, created_at, author: {id, full_name, role}}`] oldest-first among the latest `limit`. POST `/announcements` (A) `{body<=2000}` → 201 same shape; creates `announcement` notifications for active students. DELETE `/announcements/{id}` (author, or M) → 204, audit `announcement.deleted`.

## Notifications
GET `/notifications` (any) `?page&page_size` → Page of `{id, type, title, body, link?, is_read, created_at}` newest first. GET `/notifications/unread-count` → `{count}`. POST `/notifications/{id}/read` → 204. POST `/notifications/read-all` → 204. POST `/notifications/send` (A) `{title, body, target: "all"|"branches"|"roll_numbers", branches?: [str], roll_numbers?: [str]}` → `{sent: int}` (type `custom`).

## Reminders and calendar
GET `/reminders` (any, own) → list[`{id, title, note?, remind_at, posting_id?, is_sent}`]. POST `/reminders` `{title, note?, remind_at, posting_id?}` → 201. DELETE `/reminders/{id}` → 204 (own only).
GET `/calendar?from=&to=` (any) → list[`{type: "deadline"|"test"|"interview"|"reminder", title, at, posting_id?}]`. Students: postings they bookmarked or applied to + own reminders. Admins: all open postings' dates + own reminders.

## Help chat
| POST `/help/questions` (S) | `{body<=1000}` | 201 `{id, body, status, created_at, answers: []}` |
|---|---|---|
| GET `/help/questions/mine` (S) | – | list of `{id, body, status, created_at, answers: [{id, body, admin_name, created_at}]}` |
| GET `/help/questions` (A) | `?tab=open\|resolved` (default open) | list of `{id, body, status, created_at, student_name, roll_number, answers: [...]}`. **open tab excludes questions the caller snoozed.** |
| POST `/help/questions/{id}/answers` (A) | `{body}` | 201 answer; question becomes `resolved` (gone from every admin's open list); notifies student `help_answered` |
| POST `/help/questions/{id}/snooze` (A) | – | 204 (hides only for the caller) |
| DELETE `/help/questions/{id}/snooze` (A) | – | 204 |

## Stats (A)
GET `/stats/overview` → `{total_students, placed_students, placed_percent, open_postings, total_applications, status_counts: {applied: n, ...}}`. GET `/stats/branches` → list[`{branch, students, applied, placed}`]. GET `/stats/postings` → list[`{posting_id, company_name, applicants, selected}`].

## Audit (M)
GET `/audit-logs` `?action&page&page_size` → Page of `{id, actor_name, action, target_type?, target_id?, details, created_at}` newest first.

## Health
GET `/health` (no prefix, public) → `{"status": "ok"}` (also checks DB with `SELECT 1`).

## Demo seed data (scripts/seed.py)
Room code `DEMO`, room password `student-demo`, admin password `admin-demo`. Master `tpo` / `Demo@1234`; admin `coord1` / `Demo@1234`; students roll `S001`..`S025` / `Demo@1234` with varied branches (CSE, ECE, ME, CIVIL), CGPA 5.5-9.5, a few backlogs; 8 postings with different criteria; ~30 applications in mixed statuses; a few announcements, help questions, notifications.
