# Deliverable 3: MVP

**Project name:** CampusReserve
**Course:** Proyecto Integrador 1 — Universidad EAFIT, Ingeniería de Sistemas
**Team members:** Samuel Ramírez, Samuel Rendón, Juan Pablo Lopera, Juan Diego Albanez, Daniel Muñetón, Tomás Vera

---

## 1. Architecture & Data

### 1.1. Deployment Diagram

_[Insert Deployment Diagram image here]_

The Deployment Diagram shows how CampusReserve is distributed across nodes: the student's browser (Chrome / Firefox / Edge / Safari); a web server running **Nginx 1.25** that serves the **React 18 + Vite** static build and reverse-proxies `/api/*`; an application server running **Gunicorn 22** with **Django 5.0 + Django REST Framework 3.15** (JWT authentication with Simple JWT 5.3); a database server with **PostgreSQL 15**; a message broker with **Redis 7**; and a task worker server with **Celery 5.4** that handles the waiting-list expiration (HU8).

**Changes made in this sprint:**
- No change in the node topology. The MVP is currently run locally and the production environment remains documented as the target architecture.
- Documented the local MVP configuration: the Vite dev server (port 5173) calls the Django API (port 8000), with the origin explicitly allowed through CORS (`django-cors-headers`).
- The database is configured through a `DATABASE_URL` environment variable: PostgreSQL in the target environment, with an automatic SQLite fallback for local development.

### 1.2. Component Diagram

_[Insert Component Diagram image here]_

**General architectural overview:** CampusReserve is a three-tier web application. A React single-page application (presentation layer) consumes a REST API exposed by Django REST Framework (application layer), which persists data in PostgreSQL through the Django ORM (data layer). Business rules live in a **service layer** (`services.py` in each app), and the views are kept thin. Asynchronous work is delegated to Celery through Redis.

| Module | Layer | Description |
|---|---|---|
| `AuthModule` | Frontend | Registration and login screens; stores the JWT and attaches it to every request. |
| `CourtSearchModule` | Frontend | Lists courts, filters by sport, and shows availability status. |
| `ReservationModule` | Frontend | Booking flow, "My reservations" and cancellation. |
| `WaitingListModule` | Frontend | Join the waiting list, see queue position, confirm an offered spot. |
| `accounts` | Backend | User registration, login (`/api/token/`) and JWT validation. |
| `courts` | Backend | Court catalog and sport types. The shared basketball/volleyball court is a single record. |
| `reservations` | Backend | Create/cancel reservations. Rejects overlapping bookings inside a transaction with row locking (`select_for_update`). |
| `waitlist` | Backend | Queue management: waiting → notified → confirmed / expired, with automatic advance to the next student. |
| `waitlist.tasks` (Celery) | Backend | `expire_waitlist_entry`, scheduled after the confirmation window (10 minutes, configurable). |

**Changes made in this sprint:**
- Frontend: the screens were connected to the real API through a single client module (`src/api.ts`), replacing the mock data of the prototype; added registration and "My reservations / My waiting list" views.
- Backend: added the `accounts` registration endpoint and the `service layer` pattern in `reservations` and `waitlist`.
- Added the Celery task `expire_waitlist_entry` as an explicit component.

### 1.3. Data Model

_[Insert Data Model (RDS) image here]_

The relational model keeps the four entities defined in Deliverable 2: `USER`, `COURT`, `RESERVATION` and `WAITING_LIST_ENTRY`. A shared physical court is stored as **one** `COURT` row (`sport = basketball_volleyball`), so the overlap check on `RESERVATION` also enforces the shared-court rule (HU5). `WAITING_LIST_ENTRY.status` takes the values `waiting`, `notified`, `confirmed` and `expired`.

**Changes made in this sprint:**
- No structural changes to the tables or relationships. The model implemented in Django (migrations) was verified against the diagram from Deliverable 2.
- _[If the team added or renamed any field during Sprint 3, list it here.]_

---

## 2. Corporate Image

**Project name / logotype:** CampusReserve — a wordmark where "Campus" is rendered in dark navy and "Reserve" in the accent blue, so the second half (the action of the product) stands out.

_[Insert logo image here]_

**Slogan:** _[Write the team's slogan here, e.g. "Reserve your court. Play on time."]_

**Color palette**

| Role | Color | Hex |
|---|---|---|
| Primary accent (buttons, "Reserve" in the logo) | Blue | `#4A9EE8` |
| Accent hover | Darker blue | `#3A8ED8` |
| Accent tint (backgrounds, badges) | Light blue | `#EAF4FD` |
| Text on accent tint | Deep blue | `#1A5FA0` |
| Headings / main text | Navy | `#111B30` / `#1B2A4A` |
| Secondary text | Slate gray | `#6B7A99` |
| Page background | Off-white | `#F4F6FA` |
| Available / success | Green | `#1A8A4A` (tint `#E8F6EE`) |
| Occupied / error | Red | `#C0392B` (tint `#FDEDEC`) |
| Reserved / warning | Orange | `#D4720A` (tint `#FEF0DC`) |

**Typography:** Inter (400–800), from Google Fonts.

The status colors are used consistently across the product: green for **Available**, orange for **Reserved** and red for **Occupied**, which supports HU3 (view court status clearly).

**Screenshots of the main interfaces**

_[Insert screenshot — Login / Register]_
_[Insert screenshot — Home: courts list with status labels]_
_[Insert screenshot — Booking a court]_
_[Insert screenshot — My reservations]_
_[Insert screenshot — Waiting-list notification with countdown]_

---

## 3. Repository

Repository: https://github.com/Juanp-la/Proyecto-Integrador-1

- **Branching:** `main` is protected (changes only through Pull Request). The team works on `development` and merges to `main` through a PR.
- **Structure:** `backend/` (Django + DRF) and `frontend/` (React + Vite + Tailwind).
- **`requirements.txt`** (in `backend/`): Django, Django REST Framework, Simple JWT, `psycopg2-binary`, `django-cors-headers`, Celery, Redis client, `python-dotenv`, Gunicorn, WhiteNoise.
- **`README.md`:** setup and run instructions.

**Run the program (summary)**

Prerequisites: Python 3.11+, Node.js 20.19+, (optional) Redis for the waiting-list expiration.

```bash
# Backend
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py seed_courts
python manage.py runserver            # http://localhost:8000

# Frontend (new terminal)
cd frontend
npm install
npm run dev                           # http://localhost:5173

# Optional: automatic expiration of waiting-list offers (HU8)
redis-server
celery -A campusreserve worker -l info
```

Environment variables (`backend/.env`): `SECRET_KEY`, `DEBUG`, `DATABASE_URL` (PostgreSQL; SQLite is used if empty), `CORS_ALLOWED_ORIGINS`, `CELERY_BROKER_URL`, `WAITLIST_CONFIRMATION_WINDOW_MINUTES`. Frontend: `VITE_API_BASE_URL` (default `http://localhost:8000/api`).

_[Add a screenshot of the commit history showing commits from each team member.]_

---

## 4. Usability & User Experience Acceptance Test

### 4.1 System Information
- **System Name:** CampusReserve
- **Version:** MVP v1.0 (sports courts: soccer, basketball and volleyball)

### 4.2 General Objective of the Test
Evaluate how effectively, efficiently and satisfactorily a university student can use CampusReserve to complete its key tasks: creating an account, finding a sports court, reserving it, cancelling a reservation and joining a waiting list when a court is fully booked.

### 4.3 Scope of Evaluation
- **Functionalities / modules to evaluate:**
  - Registration and login
  - Court search and status visualization (HU1, HU3)
  - Court reservation, including the shared basketball/volleyball court (HU2, HU5)
  - Cancellation of a reservation (HU4)
  - Joining the waiting list and confirming an offered spot (HU6, HU7)
  - General navigation
- **Out of scope:**
  - Automatic expiration of waiting-list offers (HU8), because it is a background process with no direct user interaction
  - Administrator functions
  - Reservation of classrooms, library spaces and equipment (future modules)
  - Server performance, security and load testing

### 4.4 Input and Output Criteria
- **Input criteria:**
  - The MVP is running (backend, frontend and seeded courts) and reachable from the test computer.
  - Two test accounts are **not** pre-created for the user (registration is part of the test); a second prepared account is used by the evaluator to create the "fully booked" situation.
  - One court and time slot are pre-booked by the evaluator so the user can test the waiting list.
  - Device: laptop with a modern browser and a stable internet connection.
  - Printed or digital task list, a stopwatch, the observation checklist and the SUS questionnaire.
- **Output criteria (expected outcomes):**
  - Task completion rate ≥ 80% per user.
  - Every task completed in less than the target time (see 4.6).
  - No more than 1 critical error per user.
  - SUS score ≥ 68 (above-average usability).
  - Average satisfaction ≥ 4 out of 5.

### 4.5 User Profile Definition
- **Type of user to evaluate:** end user — a university student who books sports courts.
- **Relevant characteristics:**
  - Age range: 17–25 years.
  - Technical skills: basic to intermediate (uses web and mobile apps daily); not necessarily from a technical program.
  - Experience with similar systems: little or none with court reservation systems; familiar with booking apps in general.
  - Context of use: desktop/laptop browser on campus or at home.

### 4.6 Success Metrics

| Metric | Definition | Target |
|---|---|---|
| Task completion rate | Completed tasks / total tasks × 100 | ≥ 80% |
| Time on task | Seconds from the start of the task until it is completed | Register ≤ 90 s · Search ≤ 45 s · Reserve ≤ 90 s · Cancel ≤ 45 s · Join waiting list ≤ 60 s |
| Error rate | Number of wrong actions or failed attempts per task | ≤ 1 per task |
| Satisfaction | SUS score (0–100) and Likert average (1–5) | SUS ≥ 68 · Likert ≥ 4 |

### 4.7 Usability Indicators
- **Learnability:** can the user complete the first task without help?
- **Efficiency:** how long and how many steps does each task take?
- **Error prevention and recovery:** does the system prevent mistakes (e.g., booking an occupied court) and explain what to do next?
- **Memorability:** can the user repeat a task in the second round without instructions?
- **User satisfaction:** perception reported in the SUS and Likert questionnaires.

### 4.8 Scales and Instruments
1. **System Usability Scale (SUS):** 10 standard statements, answered from 1 (strongly disagree) to 5 (strongly agree). Scoring: odd items = answer − 1; even items = 5 − answer; sum all ten values and multiply by 2.5.
2. **Likert scale (1–5)** for specific aspects: ease of finding courts, clarity of court status, clarity of messages, visual design, and overall satisfaction.
3. **Observation checklist** filled in by the evaluator for each task: completed (yes/no), time, errors, hesitations, comments said aloud.
4. **Short post-test interview** with 3 open questions: what was easiest, what was most confusing, what would you change.

### 4.9 Test Procedure Description
1. **Introduction and briefing (3 min):** the evaluator welcomes the user, explains that the system is being evaluated and not the user, and asks for consent to record notes.
2. **Explanation of tasks (2 min):** the user receives the task list. The evaluator explains the scenario without describing how to do it.
3. **Execution of tasks (10–15 min):** the user performs the tasks:
   - **T1.** Create an account and log in.
   - **T2.** Find a basketball court available tomorrow evening and say what its status is.
   - **T3.** Reserve that court for a one-hour slot.
   - **T4.** Cancel the reservation you just made.
   - **T5.** Try to reserve a court that is already booked (pre-booked by the evaluator) and join its waiting list.
4. **Observation and data collection:** the evaluator times each task and records errors, hesitations and comments.
5. **Post-test (5 min):** the user fills in the SUS and the Likert questionnaire, and answers the short interview.

### 4.10 Evaluator Role
- Guide the session and keep the pace.
- Read the instructions and the tasks exactly as written.
- Observe behavior, facial expressions and comments.
- Record time, errors and incidents in the checklist.
- Not help, hint or influence the user's decisions. Only step in if the user is blocked for more than 2 minutes, and record it as a failed task.

### 4.11 Instructions for the User
- Perform the tasks as you would in a real situation.
- Think aloud: say what you are looking for, what you expect and what confuses you.
- Tell us whenever something is confusing or difficult.
- There are no right or wrong answers. We are testing the system, not you.
- You may stop at any moment.

### 4.12 Test Execution Results (Minimum Two Users)

> **Fill in with the real data collected in the sessions.** Do not leave the example values.

#### User 1
- **Profile description:** _[age, program/semester, technical level, device]_

| Task | Completed (Y/N) | Time | Errors | Observations |
|---|---|---|---|---|
| T1. Register and log in | | | | |
| T2. Find a court and read its status | | | | |
| T3. Reserve the court | | | | |
| T4. Cancel the reservation | | | | |
| T5. Join the waiting list | | | | |

- **Metrics:** completion rate = _[ ]%_ · average time = _[ ]_ · total errors = _[ ]_
- **Usability scores:** SUS = _[ ]/100_ · Likert average = _[ ]/5_
- **Observations and issues encountered:** _[ ]_

#### User 2
- **Profile description:** _[age, program/semester, technical level, device]_

| Task | Completed (Y/N) | Time | Errors | Observations |
|---|---|---|---|---|
| T1. Register and log in | | | | |
| T2. Find a court and read its status | | | | |
| T3. Reserve the court | | | | |
| T4. Cancel the reservation | | | | |
| T5. Join the waiting list | | | | |

- **Metrics:** completion rate = _[ ]%_ · average time = _[ ]_ · total errors = _[ ]_
- **Usability scores:** SUS = _[ ]/100_ · Likert average = _[ ]/5_
- **Observations and issues encountered:** _[ ]_

### 4.13 Results Analysis

| Task | User 1 | User 2 |
|---|---|---|
| T1 | _[✔ time, errors]_ | _[ ]_ |
| T2 | | |
| T3 | | |
| T4 | | |
| T5 | | |
| SUS | | |

- **Common usability issues:** _[ ]_
- **Differences in performance:** _[ ]_
- **Strengths of the system:** _[e.g., clear color-coded court status, short booking flow]_
- **Critical pain points:** _[ ]_

### 4.14 Conclusions and Improvement Opportunities
- **Does the system meet the usability expectations?** _[Compare the results with the output criteria in 4.4: completion ≥ 80%, SUS ≥ 68, Likert ≥ 4.]_
- **Key improvements to implement:** _[ ]_
- **Prioritized recommendations for future iterations:**
  1. _[High — problems that blocked a task]_
  2. _[Medium — problems that caused errors or hesitation]_
  3. _[Low — cosmetic or nice-to-have changes]_

---

## 5. Project Management

### 5.1. Backlog

**Sprint 3 — MVP Integration, Branding & Usability.** Goal: deliver a working, end-to-end MVP (frontend connected to the backend), with the corporate image applied and validated through a usability test.

| ID | User story | Acceptance criteria (summary) | Priority | Sprint | Status | Responsible |
|---|---|---|---|---|---|---|
| HU1 | As a student, I want to search for available sports courts by sport and schedule. | The system lists the courts matching sport, date and time. | Must | Sprint 1 | Done | Juan Diego Albanez |
| HU2 | As a student, I want to reserve a sports court. | The slot is marked as reserved and a confirmation with details is shown. | Must | Sprint 1 | Done | Daniel Muñetón |
| HU3 | As a student, I want to see if a court is available, reserved or occupied. | Each court shows a status label; reserved courts show sport and time range. | Must | Sprint 1 | Done | Juan Diego Albanez |
| HU5 | As a student, I want the shared court not to be double-booked across basketball and volleyball. | An overlapping reservation on the shared court is rejected (409) regardless of sport. | Must | Sprint 1 | Done | Daniel Muñetón |
| HU4 | As a student, I want to cancel my reservation. | The reservation is removed and the slot becomes available again. | Should | Sprint 2 | Done | Juan Diego Albanez |
| HU6 | As a student, I want to join a waiting list when a court is fully booked. | I am added to the queue and see my position. | Must | Sprint 2 | Done | Daniel Muñetón |
| HU7 | As a student on a waiting list, I want to be notified when the court is freed. | The first student in the queue is notified and has 10 minutes to confirm. | Must | Sprint 2 | Done | Daniel Muñetón |
| HU8 | As a student on a waiting list, I want the spot to pass to the next person if I don't respond. | When the window expires, the offer moves to the next student. | Should | Sprint 2 | Done | Daniel Muñetón |
| HU9 | As a student, I want to register and log in, so that my reservations are tied to my account. | Registration validates the data; login returns a session; protected screens require login. | Must | Sprint 3 | Done | Daniel Muñetón / Juan Diego Albanez |
| HU10 | As a student, I want to see all my reservations and waiting-list entries in one place, so that I can manage them easily. | "My reservations" lists active reservations with cancel action, and the waiting-list entries with their status. | Should | Sprint 3 | Done | Juan Diego Albanez |
| NFR-1 | As the team, we want the corporate image (logo, palette, typography) applied to the interface. | Colors and logo are consistent in all screens. | Should | Sprint 3 | Done | Tomás Vera |
| NFR-2 | As the team, we want to validate usability with at least two real users. | The test of section 4 is designed and executed with ≥ 2 users. | Must | Sprint 3 | _[In progress / Done]_ | Tomás Vera / Samuel Ramírez |
| HU11 | As a student, I want to leave a waiting list, so that I am not notified about a court I no longer need. | The entry is removed and the queue positions are updated. | Could | Next sprint | To do | — |

**Sprint 3 tasks by member**

| Member | Role | Tasks |
|---|---|---|
| Samuel Rendón | Scrum Master / Analyst | Coordinated the sprint and the weekly meetings, consolidated the Wiki, followed up on the project-management feedback. |
| Samuel Ramírez | Analyst | Acceptance criteria for HU9/HU10 and design of the usability test (sections 4.1–4.11). |
| Juan Pablo Lopera | Architect | Updated Deployment, Component and Data Model diagrams; repository structure, `requirements.txt` and README. |
| Juan Diego Albanez | Developer | Connected the frontend to the API (courts, reservations), HU10 and "My reservations". |
| Daniel Muñetón | Developer | Registration/login (HU9) and the waiting-list flow connected to the frontend. |
| Tomás Vera | Tester / UX | Corporate image on the interface, execution of the usability test with end users. |

### 5.2. Weekly Meetings

Three follow-up meetings were held with the project-management team during this sprint. In all of them the topics were: feedback on the previous sprints, progress on the code, and questions and answers about Deliverable 3.

**Meeting 1 — _[date]_** — Feedback on Sprints 1 and 2, and kick-off of Deliverable 3.

| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Reviewed the feedback received on the previous deliverable and the requirements of Deliverable 3. | Define the acceptance criteria for the Sprint 3 stories and start the usability test design. | None. |
| Samuel Rendón | Presented the sprint feedback to the team and organized the Deliverable 3 tasks. | Coordinate the sprint and keep the Wiki updated. | None. |
| Juan Pablo Lopera | Reviewed the feedback on the diagrams. | Update the Deployment, Component and Data Model diagrams. | None. |
| Juan Diego Albanez | Closed the backend endpoints for courts and reservations. | Connect the frontend screens to the API. | None. |
| Daniel Muñetón | Finished the waiting-list logic. | Implement registration and login and connect the waiting-list screens. | None. |
| Tomás Vera | Reviewed the mockups against the feedback. | Apply the corporate image and prepare the usability test material. | None. |

**Meeting 2 — _[date]_** — Code progress.

| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Wrote the usability test design (tasks, metrics, SUS). | Review the test with the team and look for the two test users. | None. |
| Samuel Rendón | Followed up on each member's progress and the repository organization. | Prepare the demo and the pitch for the Sprint Review. | None. |
| Juan Pablo Lopera | Updated the diagrams and documented the changes. | Finish `requirements.txt` and the README run instructions. | Dependency versions failed to install on some machines (Python 3.13 / Node 18). |
| Juan Diego Albanez | Connected courts, reservation and cancellation to the frontend. | Build "My reservations" and test the full flow. | Needed help with the CORS configuration between the frontend and the API. |
| Daniel Muñetón | Implemented registration/login with JWT and connected it to the frontend. | Test the waiting-list flow end to end. | None. |
| Tomás Vera | Applied the palette and logo on the main screens. | Run the usability test sessions. | None. |

**Meeting 3 — _[date]_** — Questions and answers about Deliverable 3.

| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Clarified with the project managers what the usability test must include. | Consolidate the results of the test (sections 4.12–4.14). | None. |
| Samuel Rendón | Resolved pending questions about the deliverable format (Wiki, repository, review). | Final review of the Wiki and preparation of the Sprint Review. | None. |
| Juan Pablo Lopera | Fixed the dependency and run-instruction issues found by the team. | Push the final changes to `development` and open the Pull Request to `main`. | None. |
| Juan Diego Albanez | Fixed the CORS/port issue and tested the integration. | Support the demo. | None. |
| Daniel Muñetón | Verified the full waiting-list flow with two accounts. | Prepare the demo of the waiting list. | None. |
| Tomás Vera | Ran the usability test with the end users. | Analyze the results and write the conclusions. | None. |

> _Edit the dates and any detail that does not match what each member actually said in the meetings._

### 5.3. Retrospective

| What should we continue doing? (best practices) | What should we start doing? (process improvements) | What should we stop doing? (process problems / bottlenecks) |
|---|---|---|
| Keeping the defined roles and the weekly follow-up with the project-management team. Developing in the `development` branch and merging to `main` only through Pull Requests. Documenting in the Wiki as we go. | Testing the project on every team member's machine early, using the README, to detect version problems sooner. Running usability tests earlier in the sprint, so the findings can be fixed before the review. Writing automated tests for the critical flows (reservation overlap and waiting list). | Leaving the integration between frontend and backend for the last days of the sprint. Committing generated or system files (e.g., `.DS_Store`) to the repository. |

---

## 6. Sprint Review

**1. Pitch (one team member):** _[Name]_ presents the problem (students lose time looking for a sports court and have no fair way to get one that is fully booked) and the solution (CampusReserve).

**2. Demo of functionality (most representative of the problem):**

| Order | Presenter | Functionality | What is shown |
|---|---|---|---|
| 1 | _[Name]_ | HU9 — Registration and login | Create an account and log in. |
| 2 | _[Name]_ | HU1, HU3 — Search and court status | Filter by sport and see Available / Reserved / Occupied. |
| 3 | _[Name]_ | HU2, HU5 — Reserve a court | Reserve basketball; try volleyball at the same time on the shared court and see it rejected. |
| 4 | _[Name]_ | HU6, HU4, HU7 — Waiting list | A second student joins the waiting list, the first one cancels, and the second one is notified and confirms. |
| 5 | _[Name]_ | HU10 — My reservations | Manage reservations and waiting-list entries in one place. |

_Review made during class time._
