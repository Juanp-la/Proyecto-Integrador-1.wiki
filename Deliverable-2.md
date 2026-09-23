# Deliverable 2: Solution Design + Functionality Preview
 
**Project name:** CampusReserve
**Course:** Proyecto Integrador 1 — Universidad EAFIT, Ingeniería de Sistemas
**Team members:** Samuel Ramírez, Samuel Rendón, Juan Pablo Lopera, Juan Diego Albanez, Daniel Muñetón, Tomás Vera
 
---
 
## 1. Architecture & Data
 
### 1.1. Deployment Diagram
 
https://drive.google.com/file/d/1pY3JLACGnJeucP8GODn_aZ-iX8y0TBtG/view?usp=sharing
 
The Deployment Diagram shows how CampusReserve is physically distributed across nodes. On the client side, the student's browser runs the React 18 SPA (built with Vite). Requests reach a web server (Nginx), which serves the static frontend build and reverse-proxies API calls to the application server, where Django 5.x and Django REST Framework run under Gunicorn. The application server talks to a PostgreSQL 15 database for all persistent data, and to a Redis message broker to enqueue asynchronous tasks. A separate task worker node, running Celery, consumes those tasks — this is what powers the automatic waiting-list expiration (HU8) and notification logic (HU7) without depending on a student refreshing the page. Each communication path is labeled with its protocol and port (HTTPS, HTTP, SQL/TCP 5432, Redis/TCP 6379).
 
### 1.2. Component Diagram
 
https://drive.google.com/file/d/10UQp3uI0P8KJeXAxAxnB6p0bo8I-NNyP/view?usp=sharing
 
The Component Diagram separates the system into a frontend layer and a backend layer. On the frontend, four React modules map directly to the sports-courts user stories: `AuthModule` (login/registration), `CourtSearchModule` (search and status), `ReservationModule` (reserve/cancel), and `WaitingListModule` (join/notify/confirm). On the backend, each module is backed by an independent Django app exposed through a REST API: `accounts`, `courts`, `reservations`, and `waitlist`. The diagram also shows the internal backend dependencies: `reservations` depends on `courts` to validate availability (and, since a shared court is modeled as a single row, this is also where the basketball/volleyball constraint from HU5 is enforced); `waitlist` depends on `reservations` because a cancellation is what triggers the notification flow; and all four apps depend on `accounts` for authentication and write to the shared PostgreSQL database through the Django ORM.
 
### 1.3. Data Model
 
https://drive.google.com/file/d/1fm8dhhimFxnctNcLBoVDFtQR__uJWxAk/view?usp=sharing
 
The relational model is built around four entities: `USER`, `COURT`, `RESERVATION`, and `WAITING_LIST_ENTRY`. A student (`USER`) can have many reservations and many waiting-list entries. Each `COURT` can have many reservations and many waiting-list entries. The key design decision is that a physically shared court (e.g. basketball/volleyball) is modeled as a **single** `COURT` row rather than one row per sport — this means the existing "no overlapping reservation for the same court" rule automatically prevents a volleyball reservation from double-booking a court that is already reserved for basketball at the same time, with no extra logic required. `WAITING_LIST_ENTRY` carries a `status` field (`waiting` / `notified` / `expired` / `confirmed`) that drives the automatic notification and expiration flow (HU7/HU8).
 
---
 
## 2. Mockups
 
https://future-glyph-74303426.figma.site
 
The mockups cover the Sprint 2 screens: the student's reservation list with a cancel action, the cancellation confirmation modal, the "court fully booked → join waiting list" flow, and the waiting-list notification screen with a countdown to confirm the offered spot. They were built as a clickable React/Tailwind prototype (via Figma Make) so the team could validate the flow before wiring it to the real backend.
 
---
 
## 3. Repository
 
The CampusReserve backend was implemented as a Django project with four apps — `accounts`, `courts`, `reservations`, and `waitlist` — exposing a REST API consumed by the React frontend. The `requirements.txt` lists all backend dependencies (Django, Django REST Framework, Simple JWT, PostgreSQL driver, Celery, Redis, CORS headers), and the `README.md` documents the setup and run instructions for both the backend and the frontend, including environment variables and the commands to start the Django server and the Celery worker.
 
All eight Sprint 1 + Sprint 2 user stories (HU1–HU8) were implemented and verified end-to-end against the running API: searching courts, reserving a court, viewing court status, the shared-court constraint, cancelling a reservation, joining a waiting list, automatic notification on cancellation, and automatic advance of the queue when an offer expires.

https://github.com/Juanp-la/Proyecto-Integrador-1/projects
 
---
 
## 4. Video
 
https://youtu.be/03xmChcUEsc
 
---
 
## 5. Project Management
 
### 5.1. Weekly meetings (columns are questions asked by the project management team)
 
**Week of: _[9/09/2026 — Deliverable 2, week 1]_**
 
| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Reviewed Deliverable 2's requirements with the team and discussed the scope of the Architecture & Data section. | Support the definition of the Deployment and Component diagrams. | None. |
| Samuel Rendón | Coordinated the meeting, walked the team through the Deliverable 2 guide document, and organized the tasks by section (diagrams, mockups, repository, video). | Follow up on each team member's progress and update the Wiki. | None. |
| Juan Pablo Lopera | Discussed the technology stack (React, Django/DRF, PostgreSQL, Celery/Redis) to use as the basis for the Deployment Diagram. | Build the Deployment and Component diagrams. | None. |
| Juan Diego Albanez | Reviewed progress on the Sprint 1 user stories (HU1, HU2, HU3, HU5) and discussed how to structure the backend apps. | Start implementing the courts search and reservation endpoints. | None. |
| Daniel Muñetón | Reviewed the Sprint 2 user stories (HU4, HU6, HU7, HU8) and how the waiting list should behave. | Start implementing the reservation cancellation and waiting-list endpoints. | Needed guidance on how to schedule the automatic expiration of a waiting-list offer. |
| Tomás Vera | Discussed the mockup screens needed for Sprint 2 and the evidence the video should show. | Build the mockups for the cancellation and waiting-list screens. | None. |
 
**Week of: _[16/09/2026 — Deliverable 2, week 2]_**
 
| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Checked in on the diagrams and mockups progress and helped review consistency with the SRS from Deliverable 1. | Help prepare the pitch and requirements explanation for the video. | None. |
| Samuel Rendón | Followed up with each team member on their assigned section of Deliverable 2 and consolidated everything into the Wiki draft. | Finish the Project Management section and do a final review of the Wiki before submission. | None. |
| Juan Pablo Lopera | Finished the Deployment and Component diagrams and started the Data Model. | Finish the Data Model diagram and review it against the actual backend implementation. | None. |
| Juan Diego Albanez | Finished the courts search, status, and reservation endpoints (HU1, HU2, HU3), including the shared-court constraint (HU5). | Support end-to-end testing of the reservation flow. | None. |
| Daniel Muñetón | Finished the cancellation and waiting-list endpoints (HU4, HU6, HU7), and got guidance on using Celery to auto-expire an offer (HU8). | Support end-to-end testing of the waiting-list flow. | None. |
| Tomás Vera | Finished the mockups for the cancellation and waiting-list screens. | Prepare the demo/evidence to record for the video. | None. |
 
### 5.2. Sprint retrospective
 
| What should we continue doing? (best practices) | What should we start doing? (process improvements) | What should we stop doing? (process problems / bottlenecks) |
|---|---|---|
| Keeping a clear division of roles and tasks among team members, which allowed parallel progress without blocking each other. Using Gherkin consistently for user stories and MoSCoW for prioritization, which gave clarity on what to build first. Maintaining constant communication during the sprint and using the GitHub Wiki as the single source of documentation. | Showing real evidence of functionality implemented (screenshots or live demo) instead of staying only at the design level (diagrams and mockups). Distributing backend and frontend implementation work from the start of the sprint instead of concentrating it near the end. | Concentrating almost all of the sprint's effort on documentation and leaving implementation and video recording for the last few days before the deadline. |
 
### 5.3. Requirements — updated status, sprint, and responsible individuals
 
| ID | Requirement | Status | Sprint | Responsible |
|---|---|---|---|---|
| HU1 | Search available courts | Done | Sprint 1 | Juan Diego Albanez |
| HU2 | Reserve a court | Done | Sprint 1 | Daniel Muñetón |
| HU3 | View court status clearly | Done | Sprint 1 | Juan Diego Albanez |
| HU4 | Cancel a court reservation | Done | Sprint 2 | Juan Diego Albanez |
| HU5 | Shared court constraint (basketball/volleyball) | Done | Sprint 1 | Daniel Muñetón |
| HU6 | Join a waiting list for a court | Done | Sprint 2 | Daniel Muñetón |
| HU7 | Automatic notification on cancellation | Done | Sprint 2 | Daniel Muñetón |
| HU8 | Auto-advance the queue | Done | Sprint 2 | Daniel Muñetón |
 
### 5.4. Class assignments
 
- _[Assignment 1 — link]_ https://github.com/Juanp-la/Proyecto-Integrador-1/wiki / https://youtu.be/W_qvZUnJUuk
- _[Assignment 2 — link]_ https://github.com/Juanp-la/Proyecto-Integrador-1/wiki/Deliverable-2 / https://youtu.be/03xmChcUEsc
 