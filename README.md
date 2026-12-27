# TaskMatrix

An agile project management app for software teams: Kanban boards, task assignment, deadlines, priorities, roles and an activity feed.

**Track:** Frontend

## Problem

Small software teams lose track of who is doing what and what is late. TaskMatrix shows it on one board.

## Tech Stack

|Area|Choice|
|-|-|
|Framework|Next.js 15 (App Router), React 19|
|Styling|Tailwind CSS, shadcn/ui|
|State|Redux Toolkit|
|Drag and drop|dnd-kit|
|Data|`db.json` seed data, persisted in LocalStorage|
|Testing|Jest, React Testing Library|
|Hosting|Vercel|

## Core Features (prioritized)

**P0: MVP (Sprint 14)**

1. Demo login with a role choice and protected routes.
2. Kanban board with four columns: To Do, In Progress, Review, Done.
3. A user can create, edit, delete, and drag a task. Changes survive a page refresh.

**P1: Full features (Sprint 15)**

4. Assign a task to a member; set priority (Low, Medium, High) and deadline.
5. Roles: Admin manages roles and all tasks; Manager creates and assigns tasks; Developer updates the status of their own tasks.
6. Search, and filter by priority and assignee.
7. Activity feed that records every task change.
8. Overdue badge and alert, checked every minute while the app is open.

**P2: AI and polish (Sprint 16)**

9. AI helper that suggests subtasks from a task title.
10. Dark mode, keyboard-friendly drag and drop, live updates across browser tabs.

## Out of Scope

Real authentication, a backend server, multi-device sync, chat, file uploads and payments.

## Known Limitations

* Login and roles run in the browser, so they are a UI demo and not real security.
* A frontend app cannot run server cron jobs; deadlines are checked only while the app is open.
* "Real-time" means between tabs of the same browser.

## Routes

|Route|Screen|
|-|-|
|`/login`|Auth|
|`/board`|Main dashboard|
|`/tasks/\[taskId]`|Task details|
|`/team`|Members and roles|

## Mock API Endpoints

Implemented as async functions in `lib/mockApi.js` that follow this REST contract.

|Method|Endpoint|Purpose|
|-|-|-|
|POST|`/api/auth/login`|Demo login|
|GET|`/api/projects`|List projects|
|GET|`/api/users`|List members|
|PATCH|`/api/users/:id`|Change role|
|GET|`/api/tasks?projectId=`|List tasks|
|GET|`/api/tasks/:id`|Task details|
|POST|`/api/tasks`|Create task|
|PATCH|`/api/tasks/:id`|Edit, move or assign|
|DELETE|`/api/tasks/:id`|Delete task|
|POST|`/api/tasks/:id/comments`|Add comment|
|GET|`/api/activity?projectId=`|Activity feed|

## State Architecture

!\[Redux state tree](docs/state-tree.png)

## Wireframes

**Figma:** https://www.figma.com/design/XcVF6nnZ8AHBiGUP8F5Iqg/TaskMatrix-Wireframes?node-id=0-1\&p=f

Desktop (1440px) and mobile (390px) frames for Auth, Board and Task Details are in `docs/wireframes/`.

On mobile the board shows one column at a time with tabs, and task properties stack below the description.

