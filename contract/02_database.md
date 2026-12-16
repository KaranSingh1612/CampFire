# contract/02_database.md — tables, columns, relationships

All tables: `id` int primary key (autoincrement) unless stated. `created_at` = timezone-aware datetime, default now (UTC). Model class names and file names are fixed (see map). Relationship attribute names listed below must be used exactly.

## Enums (store as string columns using Python `enum.Enum` with these exact values; define them in `app/models/enums.py`)
| Enum | Values |
|---|---|
| Role | `master_admin`, `admin`, `student` |
| UserStatus | `pending`, `active`, `rejected`, `removed` |
| JobType | `full_time`, `internship`, `both` |
| PostingStatus | `open`, `closed` |
| ApplicationStatus | `applied`, `shortlisted`, `test`, `interview`, `selected`, `rejected`, `withdrawn` |
| HelpStatus | `open`, `resolved` |
Notification `type` is a plain string, one of: `new_job`, `status_changed`, `account_approved`, `help_answered`, `announcement`, `deadline_reminder`, `reminder`, `custom`.

## Tables
**rooms** (`Room`, models/room.py): name, code (unique, uppercase), room_password_hash, admin_password_hash, approval_mode bool=False, block_placed_reapply bool=False, allow_higher_package bool=False, created_at.

**users** (`User`, models/user.py): room_id FK rooms (indexed), username, full_name, password_hash, role (Role), status (UserStatus), created_at. Unique (room_id, username). Relationship: `profile` (one-to-one to StudentProfile, uselist=False, created automatically for students at registration).

**student_profiles** (`StudentProfile`, models/profile.py): user_id PK + FK users, room_id FK, branch str null, cgpa Numeric(4,2) null, graduation_year int null, backlogs int default 0, phone null, email null, skills ARRAY(String) default empty, linkedin null, github null, resume_link null, is_placed bool=False, placed_package Numeric(6,2) null, updated_at.

**job_postings** (`JobPosting`, models/posting.py): room_id FK (indexed), created_by FK users, company_name, role_title, description (Text), deadline (datetime), job_type (JobType, default full_time), package_lpa Numeric(6,2) null, location null, application_link null, test_date null, interview_date null, min_cgpa Numeric(4,2) null, allowed_branches ARRAY(String) default empty, max_backlogs int null, graduation_year int null, custom_fields JSONB default empty list (items `{label, value}`, max 10), status (PostingStatus, default open), created_at, updated_at. Relationships: `applications`, `creator`.

**applications** (`Application`, models/application.py): room_id FK, posting_id FK job_postings, student_id FK users, status (ApplicationStatus, default applied), notes Text default "", created_at, updated_at. Unique (posting_id, student_id). Relationships: `posting`, `student`, `history`.

**application_history** (`ApplicationHistory`, same file): application_id FK, status, changed_by FK users, changed_at.

**bookmarks** (`Bookmark`, models/bookmark.py): composite PK (user_id FK users, posting_id FK job_postings), created_at.

**reminders** (`Reminder`, models/reminder.py): room_id, user_id FK, title, note null, remind_at datetime, posting_id FK null, is_sent bool=False, created_at.

**notifications** (`Notification`, models/notification.py): room_id, user_id FK (recipient), type str, title, body Text default "", link str null (frontend path e.g. `/app/jobs/5`), is_read bool=False, dedupe_key str null UNIQUE, created_at. Index (user_id, is_read).

**announcements** (`Announcement`, models/announcement.py): room_id, author_id FK users, body Text, created_at. Relationship `author`.

**help_questions** (`HelpQuestion`, models/help.py): room_id, student_id FK users, body Text, status (HelpStatus, default open), created_at, resolved_at null. Relationships: `student`, `answers`.
**help_answers** (`HelpAnswer`, same file): question_id FK, admin_id FK users, body Text, created_at. Relationship `admin`.
**help_snoozes** (`HelpSnooze`, same file): composite PK (admin_id FK users, question_id FK help_questions), created_at.

**audit_logs** (`AuditLog`, models/audit.py): room_id, actor_id FK users, action str, target_type str null, target_id int null, details JSONB default empty dict, created_at. Relationship `actor`. Append-only: no update or delete code anywhere.

Audit actions used: `room.created`, `room.settings_changed`, `room.password_changed`, `admin.joined`, `admin.removed`, `student.approved`, `student.rejected`, `student.removed`, `student.marked_placed`, `posting.created`, `posting.updated`, `posting.closed`, `posting.deleted`, `application.status_changed`, `announcement.deleted`.

## `models/__init__.py`
Imports every model so Alembic and `Base.metadata` see all tables.
