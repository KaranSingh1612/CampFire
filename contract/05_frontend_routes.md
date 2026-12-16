# contract/05_frontend_routes.md — pages, routes, who sees what

## Routes
| Route | Page file | Who |
|---|---|---|
| `/` | pages/public/Landing.tsx | public |
| `/login/admin`, `/login/student` | pages/public/Login.tsx (prop `kind`) | public |
| `/create-community` | pages/public/CreateCommunity.tsx (3 steps) | public |
| `/join/admin` | pages/public/JoinAdmin.tsx | public |
| `/join/student` | pages/public/JoinStudent.tsx | public |
| `/pending` | pages/public/Pending.tsx ("waiting for approval") | public |
| `/app` | pages/app/Feed.tsx | all |
| `/app/jobs/new`, `/app/jobs/:id/edit` | pages/app/PostingFormPage.tsx | A, M |
| `/app/jobs/:id` | pages/app/JobDetail.tsx | all |
| `/app/saved` | pages/app/Saved.tsx | all |
| `/app/applied` | pages/app/Applied.tsx | S |
| `/app/profile` | pages/app/Profile.tsx | S |
| `/app/calendar` | pages/app/Calendar.tsx | all |
| `/app/reminders` | pages/app/Reminders.tsx | all |
| `/app/users` | pages/app/Users.tsx (students table + pending approvals tab) | A, M |
| `/app/applications` | pages/app/Applications.tsx | A, M |
| `/app/stats` | pages/app/Stats.tsx | A, M |
| `/app/admins` | pages/app/Admins.tsx | M |
| `/app/room` | pages/app/Room.tsx | M |
| `/app/audit` | pages/app/Audit.tsx | M |
Unknown role for a route => redirect to `/app`. Not logged in => redirect to `/`.

## App shell (all `/app/*` pages)
Three columns: **LeftSidebar** (260px), centre `<Outlet/>`, **RightSidebar** (340px). Right sidebar top to bottom: icon row (chat icon opens HelpPanel slide-over, bell shows unread count), AnnouncementBox (largest), NotificationList, "+ Add application" button (A and M only).

## Left sidebar items by role (`src/lib/nav.ts` exports `getNavItems(role)` returning `{bars: NavItem[], cubes: NavItem[]}`; NavItem = `{label, to, icon, badge?}`)
| Role | Bars (rows) | Cubes (tiles) |
|---|---|---|
| student | My profile `/app/profile`, Saved `/app/saved`, Applied `/app/applied`, Reminders `/app/reminders` | Calendar `/app/calendar`, Jobs `/app` |
| admin | Users `/app/users`, Applications `/app/applications`, Placement stats `/app/stats`, Saved `/app/saved` | Calendar, Reminders, Jobs |
| master_admin | Room details `/app/room`, Audit logs `/app/audit`, Admins `/app/admins`, Users `/app/users`, Applications, Placement stats | Calendar, Saved, Reminders, Jobs |
Top of the sidebar: avatar + name + role label (TPO / Coordinator / Student) and a Log out button.

## Polling (TanStack Query `refetchInterval`)
Unread count 30 s, announcements 30 s, help panel 20 s.

## Posting form rules
Required (marked with *): company name, role title, description, deadline. Under a "More details" section: package, location, type, link, test date, interview date, criteria (min CGPA, branches as comma list, max backlogs, graduation year), and a CustomFieldsEditor (button "Add field": label + value rows, up to 10, remove button on each).

## States every data view needs
Skeleton while loading; EmptyState with a friendly message; error box with Retry; toast on success/failure of actions.
