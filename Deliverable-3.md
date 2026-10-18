# Deliverable 3: MVP

**Project name:** CampusReserve
**Course:** Proyecto Integrador 1 — Universidad EAFIT, Ingeniería de Sistemas
**Team members:** Samuel Ramírez, Samuel Rendón, Juan Pablo Lopera, Juan Diego Albanez, Daniel Muñetón, Tomás Vera

---

## 1.1. Deployment Diagram
 
```mermaid
flowchart LR
    classDef node fill:#dae8fc,stroke:#6c8ebf,color:#111
    classDef exec fill:#d5e8d4,stroke:#82b366,color:#111
    classDef new fill:#c8f7c5,stroke:#1a8a4a,stroke-width:3px,color:#111
    classDef ext fill:#f8cecc,stroke:#b85450,stroke-width:3px,color:#111
 
    subgraph CLIENT["«device» Student Device"]
        BROWSER["«artifact»<br/>Web Browser<br/>(Chrome / Firefox / Edge / Safari)"]
    end
 
    subgraph WEB["«device» Web Server"]
        NGINX["«artifact»<br/>Nginx 1.25<br/>(reverse proxy)"]
        REACT["«artifact»<br/>React 18 build<br/>(Vite static bundle)"]
    end
 
    subgraph APP["«execution environment» Application Server"]
        GUNICORN["«artifact»<br/>Gunicorn 22 (WSGI)"]
        DJANGO["«artifact»<br/>Django 5.0 + DRF 3.15<br/>(JWT auth)<br/>+ apps: recommendations, weather"]
    end
 
    subgraph DB["«device» Database Server"]
        PG[("«artifact»<br/>PostgreSQL 15<br/>campusreserve_db")]
    end
 
    subgraph BROKER["«device» Message Broker / Cache Server"]
        REDIS["«artifact»<br/>Redis 7<br/>(task queue broker + cache)"]
    end
 
    subgraph WORKER["«execution environment» Task Worker Server"]
        CELERY["«artifact»<br/>Celery 5.4 worker<br/>(waiting-list expiration)<br/>+ weather-check and<br/>recommendation tasks"]
        BEAT["«artifact»<br/>Celery Beat<br/>(scheduler: weather check<br/>every 30 min, recommendations daily)"]
    end
 
    subgraph EXT1["«external system» AI Provider"]
        LLM["«service»<br/>LLM API<br/>(text generation)"]
    end
 
    subgraph EXT2["«external system» Weather Provider"]
        WEATHER["«service»<br/>Open-Meteo API<br/>(hourly forecast)"]
    end
 
    BROWSER <-->|"«HTTPS» 443"| NGINX
    NGINX --- REACT
    NGINX <-->|"«HTTP» /api/* :8000"| GUNICORN
    GUNICORN --- DJANGO
    DJANGO <-->|"«SQL / TCP 5432»"| PG
    DJANGO <-->|"«Redis / TCP 6379»<br/>enqueue + cache"| REDIS
    REDIS <-->|"«Redis»<br/>consume task"| CELERY
    BEAT -->|"«Redis»<br/>schedule task"| REDIS
    CELERY <-->|"«SQL / TCP 5432»"| PG
    CELERY -->|"«HTTPS» 443<br/>aggregated usage data"| LLM
    CELERY -->|"«HTTPS» 443<br/>forecast request"| WEATHER
 
    class CLIENT,WEB,DB,BROKER node
    class APP,WORKER exec
    class BEAT,LLM,WEATHER new
    class EXT1,EXT2 ext
```
 
**Changes**
- **Two new external systems:** an AI provider (LLM API) and a weather provider (Open-Meteo), both reached over HTTPS from the Celery worker, never directly from the browser. This keeps the API keys on the server.
- **Celery Beat** added to the Task Worker Server to schedule the periodic weather check and the daily recommendation generation.
- **Celery worker** now also runs the weather-check and recommendation tasks (besides the waiting-list expiration).
- **Redis** is now also used as a cache for recommendations and forecasts, to avoid repeated calls to the external APIs.
- **Django** now hosts two new apps: `recommendations` and `weather`.
---
 
## 1.2. Component Diagram
 
```mermaid
flowchart TB
    classDef fe fill:#dae8fc,stroke:#6c8ebf,color:#111
    classDef be fill:#d5e8d4,stroke:#82b366,color:#111
    classDef db fill:#fff2cc,stroke:#d6b656,color:#111
    classDef new fill:#c8f7c5,stroke:#1a8a4a,stroke-width:3px,color:#111
    classDef ext fill:#f8cecc,stroke:#b85450,stroke-width:3px,color:#111
 
    subgraph FE["Frontend (React SPA)"]
        AUTHFE["AuthModule"]
        COURTFE["CourtSearchModule"]
        RESFE["ReservationModule<br/>(incl. My reservations)"]
        WLFE["WaitingListModule"]
        RECFE["RecommendationsModule<br/>(popular courts, free time slots)"]
        WXFE["WeatherAlertModule<br/>(forecast badge + alert banner)"]
    end
 
    subgraph BE["Backend (Django apps exposed via DRF)"]
        ACC["accounts"]
        CRT["courts<br/>(+ location of each court)"]
        RES["reservations"]
        WL["waitlist"]
        REC["recommendations<br/>(usage statistics + AI client)"]
        WX["weather<br/>(forecast client + alert rules)"]
        TASKS["Celery tasks<br/>(expire_waitlist_entry,<br/>check_weather_alerts,<br/>generate_recommendations)"]
    end
 
    ORM[("PostgreSQL<br/>(Django ORM)")]
    CACHE[("Redis<br/>(cache + broker)")]
    LLM["LLM API<br/>(external)"]
    METEO["Open-Meteo API<br/>(external)"]
 
    AUTHFE -->|REST| ACC
    COURTFE -->|REST| CRT
    RESFE -->|REST| RES
    WLFE -->|REST| WL
    RECFE -->|REST| REC
    WXFE -->|REST| WX
 
    RES -->|validate availability| CRT
    WL -->|triggered on cancellation| RES
    REC -->|read reservation history| RES
    REC -->|read courts| CRT
    WX -->|read upcoming reservations| RES
    WX -->|court coordinates| CRT
    TASKS --> WL
    TASKS --> REC
    TASKS --> WX
 
    ACC -.->|JWT validation| CRT
    ACC -.->|JWT validation| RES
    ACC -.->|JWT validation| WL
    ACC -.->|JWT validation| REC
    ACC -.->|JWT validation| WX
 
    REC -->|"HTTPS: aggregated usage → text"| LLM
    WX -->|"HTTPS: hourly forecast"| METEO
    REC -->|cache results| CACHE
    WX -->|cache forecasts| CACHE
    TASKS --- CACHE
 
    ACC --> ORM
    CRT --> ORM
    RES --> ORM
    WL --> ORM
    REC --> ORM
    WX --> ORM
 
    class AUTHFE,COURTFE,RESFE,WLFE fe
    class ACC,CRT,RES,WL be
    class ORM,CACHE db
    class RECFE,WXFE,REC,WX,TASKS,LLM,METEO new
```
 
**Changes**
- **Frontend:** two new modules, `RecommendationsModule` (shows popular courts and low-demand time slots when searching) and `WeatherAlertModule` (forecast badge on each reservation and a warning banner).
- **Backend:** two new Django apps.
  - `recommendations` computes usage statistics from `reservations`/`courts` and asks the LLM API to phrase the recommendation.
  - `weather` fetches the forecast for the court location and date/time of each upcoming reservation and applies the alert rules.
- **`courts`** now stores the location (coordinates) of each court, needed to query the weather.
- **Celery tasks:** two new scheduled tasks (`check_weather_alerts`, `generate_recommendations`) next to `expire_waitlist_entry`.
- **Redis** is also used to cache AI results and forecasts.
- Existing modules (`accounts`, `reservations`, `waitlist`) keep the same responsibilities; `accounts` still validates the JWT for all new endpoints.
---
 
## 1.3. Data Model (Relational)
 
```mermaid
erDiagram
    USER ||--o{ RESERVATION : makes
    USER ||--o{ WAITING_LIST_ENTRY : joins
    COURT ||--o{ RESERVATION : "is booked in"
    COURT ||--o{ WAITING_LIST_ENTRY : "has queue"
    COURT ||--o{ RECOMMENDATION : "is subject of"
    RESERVATION ||--o{ WEATHER_ALERT : "may generate"
    USER ||--o{ WEATHER_ALERT : receives
 
    USER {
        int id PK
        string email UK
        string password_hash
        string first_name
        string last_name
    }
    COURT {
        int id PK
        string name
        string sport "soccer | basketball_volleyball | volleyball"
        decimal latitude "NEW"
        decimal longitude "NEW"
        boolean is_outdoor "NEW"
    }
    RESERVATION {
        int id PK
        int user_id FK
        int court_id FK
        datetime start_time
        datetime end_time
        string status
        datetime created_at
    }
    WAITING_LIST_ENTRY {
        int id PK
        int user_id FK
        int court_id FK
        datetime start_time
        datetime end_time
        string status "waiting | notified | confirmed | expired"
        datetime notified_at
        datetime created_at
    }
    RECOMMENDATION {
        int id PK "NEW"
        int court_id FK "nullable"
        string type "popular_court | low_demand_slot"
        text content "AI-generated text"
        json source_stats "aggregated numbers used"
        datetime generated_at
        datetime expires_at
    }
    WEATHER_ALERT {
        int id PK "NEW"
        int reservation_id FK
        int user_id FK
        string condition "rain | storm | heat | wind"
        int precipitation_probability
        decimal temperature_c
        datetime forecast_time
        string severity "info | warning"
        boolean is_read
        datetime created_at
    }
```
 
**Changes**
- **New table `RECOMMENDATION`:** stores the AI-generated recommendation together with the aggregated numbers it was based on (`source_stats`) and an expiration time, so it is only regenerated when it expires. It is general (not per user) and contains no personal data.
- **New table `WEATHER_ALERT`:** one alert per risky forecast on a reservation, linked to the reservation and the student, with a read flag.
- **`COURT`** gets three new columns: `latitude`, `longitude` and `is_outdoor` (alerts are only generated for outdoor courts).
- No changes to `USER`, `RESERVATION` or `WAITING_LIST_ENTRY`.

## 2. Corporate Image

**Project name / logotype:** CampusReserve — a wordmark where "Campus" is rendered in dark navy and "Reserve" in the accent blue, so the second half (the action of the product) stands out.

<img width="578" height="296" alt="Screenshot 2026-10-18 at 10 24 47 AM" src="https://github.com/user-attachments/assets/246274ee-7562-437e-992b-658da7bfe2c2" />

**Iconography & Symbolism**
The Arch Structure (Campus Connection):
The sweeping arch on the left represents classic university architecture and campus gateways. It grounds the brand in an academic setting and gives a sense of structure, community, and belonging.

The Letter 'R' (Action & Utility):
Seamlessly integrated into the arch is a stylized letter "R" for Reserve. The overlapping geometric lines evoke the boundary lines of sports courts (tennis, basketball, soccer) while creating an upward, dynamic flow that feels active and athletic.

Open Geometry (Ease & Accessibility):
The clean, minimalist line art avoids a heavy or cluttered feel, signaling that booking a court on campus is smooth, fast, and frictionless.

**Typography Strategy**
Wordmark Division (Campus + Reserve):

"Campus" is set in a bold, dark navy to emphasize stability, authority, and the university institution.

"Reserve" is set in the vibrant light blue accent to immediately highlight the core action and value of the app—reserving a court.

**Slogan:** Your time, your space, your campus.

Core Meaning & Value Proposition
**🕒 "Your time"** (Control & Efficiency)
What it means: Students and university staff have busy, unpredictable schedules.

The message: Instead of wasting time walking across campus only to find a court or classroom occupied, the app gives users total control over their time. It eliminates waiting lines, back-and-forth emails, and scheduling conflicts.

**📍 "Your space"** (Flexibility & Ownership)
What it means: Campus facilities exist for students, but access can often feel restricted or confusing.

The message: Whether someone needs a basketball court for an hour of stress relief, a quiet classroom for a group project, or a study hall before exams, this phrase promises that the right space is always available and reserved specifically for them.

**🏛️ "Your campus"** (Belonging & Empowerment)
What it means: The university isn't just a collection of buildings; it's a community ecosystem.

The message: It shifts the perspective from "using university facilities" to "owning your university experience." It makes the platform feel like a key tool that unlocks the full potential of campus life.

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


**Screenshots of the main interfaces**

https://future-glyph-74303426.figma.site/

In the link are found the main interfaces in which you can interact with.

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


---

## 4. Usability & User Experience Acceptance Test
 
### 4.1 System Information
- **System Name:** CampusReserve
- **Version:** MVP v1.0 (sports courts: soccer, basketball and volleyball)
### 4.2 General Objective of the Test
Evaluate how effectively and efficiently a user can complete the primary tasks of the system: creating an account, finding a court, reserving it, and joining a waiting list.
 
### 4.3 Scope of Evaluation
- **Functionalities / modules to evaluate:**
  - Registration and login
  - Viewing and reserving a court
  - Joining a waiting list
- **Out of scope:**
  - Server performance
  - Cancellation of a reservation
### 4.4 Input and Output Criteria
- **Input criteria:**
  - The local server is running.
  - A court is already reserved beforehand, so the waiting list can be tested.
  - A device to access the system.
- **Output criteria:**
  - The test is considered finished even if the user has only managed to reserve a court, since most of the necessary data would already have been collected.
### 4.5 User Profile Definition
- **Type of user to evaluate:** Student.
- **Relevant user characteristics:**
  - Technological experience: basic.
  - Age: between 17 and 25 years old.
  - Previous knowledge: basic.
### 4.6 Success Metrics
- Success rate of 80–100%.
- Total time of around 3–4 minutes.
- Number of errors: 0–1.
### 4.7 Usability Indicators
- **Effectiveness and efficiency:** how many steps it takes the user to complete each task.
- **Learnability:** whether the user can complete the first task without help.
- **Satisfaction:** Likert scale from 1 to 5, expecting an average higher than 4.
### 4.8 Scales and Instruments
- Likert scale (1–5).
- An observation checklist, filled in by the evaluator while the user completes the tasks.
### 4.9 Test Procedure Description
1. The evaluator briefly explains how the system works and what is going to be evaluated.
2. The user is asked not to try to rush.
3. The user performs the tasks while the evaluator takes the time of each one.
4. When the tasks are finished, they are evaluated.
5. The user answers a Likert-type questionnaire and answers the final questions.
### 4.10 Evaluator Role
- Guide the user.
- Read the instructions and explain what is happening.
- Observe the user's behavior.
- Record the times.
- Intervene as little as possible.
### 4.11 Instructions for the User
- Use the system as if you were using it in a real situation.
- Say out loud what you are thinking while using it.
- Tell us if something is difficult for you.
- Do not rush: this is not a test that evaluates your performance.
### 4.12 Test Execution Results (Minimum Two Users)
 
The test was applied to two end users. Both are Systems Engineering students in their fifth semester, with intermediate technical knowledge and previous experience.
 
#### User 1
- **Profile description:** Yesid Montoya, 19 years old, Systems Engineering student (5th semester), intermediate technical knowledge and experience.
- **Tasks performed:**

|Task|Completed (Y/N)|
|---|---|
| T1. Register and log in | Yes |
| T2. Find a court and read its status | Yes |
| T3. Reserve the court | Yes |
| T4. Join the waiting list | Yes |
 
- **Metrics collected:** completion rate = 100% (4/4 tasks) · total time = 3.02 minutes · errors = none observed.
- **Usability scores:** Likert average = 4.2/5
- **Observations and issues encountered:** No issues were observed; the user found everything very clear.
- **Improvement suggested by the user:** the ability to cancel (leave) a waiting list. This is already defined as a user story in the project backlog.
#### User 2
- **Profile description:** John Pulgarín, 19 years old, Systems Engineering student (5th semester), intermediate technical knowledge and experience.
- **Tasks performed:**

| Task | Completed (Y/N) |
|---|---|
| T1. Register and log in | Yes |
| T2. Find a court and read its status | Yes |
| T3. Reserve the court | Yes |
| T4. Join the waiting list | Yes |
 
- **Metrics collected:** completion rate = 100% (4/4 tasks) · total time = 4.03 minutes · errors = none observed.
- **Usability scores:** Likert average = 5/5
- **Observations and issues encountered:** No issues were observed; the user found the system clear and intuitive.
- **Improvement suggested by the user:** none.
### 4.13 Results Analysis
 
| Metric | User 1 | User 2 |
|---|---|---|
| Completion rate | 100% (4/4) | 100% (4/4) |
| Total time | 3.02 min | 4.03 min |
| Errors | None observed | None observed |
| Likert average | 4.2 / 5 | 5 / 5 |
| Improvements suggested | Leave a waiting list | None |
 
- **Common usability issues:** none. Neither user had difficulty completing any task, and both described the flow as clear.
- **Differences in performance:** both users completed every task. The only difference was the total time: User 2 took about one minute longer than User 1 (4.03 vs 3.02 minutes). Neither user reported any difficulty, so the difference is not linked to a specific problem in the system.
- **Satisfaction:** both users rated the system above the target of 4 (4.2 and 5), with User 2 giving the maximum score.
- **Strengths of the system:** the main flow (register, find a court, reserve it, and join a waiting list) was completed by both users with a 100% success rate and without errors; the interface was described as clear and intuitive.
- **Critical pain points:** none were identified. The only improvement requested was the ability to leave a waiting list, which is a missing feature and not a usability problem of the existing flow.
### 4.14 Conclusions and Improvement Opportunities
- **Does the system meet the usability expectations?** Yes. The success-rate target (80–100%) and the error target (0–1) were met by both users, and the total time was around the expected 3–4 minutes (3.02 and 4.03 minutes). The Likert satisfaction target (average above 4) was also met: 4.2 for User 1 and 5 for User 2, an overall average of 4.6.
- **Key improvements to implement:** allow a student to leave a waiting list (HU11), requested by User 1.
- **Prioritized recommendations for future iterations:**
  1. **High:** implement HU11, "Leave a waiting list", so a student is not notified about a court they no longer need.
  2. **Medium:** repeat the test with users who have a basic technical level (the profile defined in 4.5), since both participants had intermediate experience, and include the cancellation of a reservation, which was out of scope in this test.
  3. **Low:** add a "Log out" button to the interface, which the current MVP does not have.
 

## 5. Project Management

### 5.1. Backlog

Backlog link: https://github.com/users/Juanp-la/projects/2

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
| HU12 | As a student, I want to see the most used courts recommended. | AI-generated text based on the last 30 days of reservations; hidden if the AI service fails. | Should | Sprint 4 | To do | Daniel Muñetón / Juan Diego Albanez |
| HU13 | As a student, I want to be recommended the least busy time slots. | Least used available slots per sport; selecting one pre-fills the booking. | Should | Sprint 4 | To do | Daniel Muñetón / Juan Diego Albanez |
| HU14 | As a student, I want to see the weather forecast for my reservation. | Condition, temperature and chance of rain for the reservation time; works without data if the service fails. | Should | Sprint 4 | To do | Daniel Muñetón / Juan Diego Albanez |
| HU15 | As a student, I want to be alerted if bad weather is expected for my reservation. | Check every 30 min for the next 48 h; one alert per reservation and condition; option to cancel. | Should | Sprint 4 | To do | Daniel Muñetón / Juan Diego Albanez |
| NFR-1 | As the team, we want the corporate image (logo, palette, typography) applied to the interface. | Colors and logo are consistent in all screens. | Should | Sprint 3 | Done | Tomás Vera |
| NFR-2 | As the team, we want to validate usability with at least two real users. | The test of section 4 is designed and executed with ≥ 2 users. | Must | Sprint 3 | _[In progress / Done]_ | Tomás Vera / Samuel Ramírez |
| HU11 | As a student, I want to leave a waiting list, so that I am not notified about a court I no longer need. | The entry is removed and the queue positions are updated. | Could | Next sprint | To do | Daniel Muñetón / Juan Diego Albanez |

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

**Meeting 1 — 09/16/2026** — Feedback on Sprints 1 and 2, and kick-off of Deliverable 3.

| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Reviewed the feedback received on the previous deliverable and the requirements of Deliverable 3. | Define the acceptance criteria for the Sprint 3 stories and start the usability test design. | None. |
| Samuel Rendón | Presented the sprint feedback to the team and organized the Deliverable 3 tasks. | Coordinate the sprint and keep the Wiki updated. | None. |
| Juan Pablo Lopera | Reviewed the feedback on the diagrams. | Update the Deployment, Component and Data Model diagrams. | None. |
| Juan Diego Albanez | Closed the backend endpoints for courts and reservations. | Connect the frontend screens to the API. | None. |
| Daniel Muñetón | Finished the waiting-list logic. | Implement registration and login and connect the waiting-list screens. | None. |
| Tomás Vera | Reviewed the mockups against the feedback. | Apply the corporate image and prepare the usability test material. | None. |

**Meeting 2 — 09/23/2026** — Code progress.

| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Wrote the usability test design (tasks, metrics, SUS). | Review the test with the team and look for the two test users. | None. |
| Samuel Rendón | Followed up on each member's progress and the repository organization. | Prepare the demo and the pitch for the Sprint Review. | None. |
| Juan Pablo Lopera | Updated the diagrams and documented the changes. | Finish `requirements.txt` and the README run instructions. | Dependency versions failed to install on some machines (Python 3.13 / Node 18). |
| Juan Diego Albanez | Connected courts, reservation and cancellation to the frontend. | Build "My reservations" and test the full flow. | Needed help with the CORS configuration between the frontend and the API. |
| Daniel Muñetón | Implemented registration/login with JWT and connected it to the frontend. | Test the waiting-list flow end to end. | None. |
| Tomás Vera | Applied the palette and logo on the main screens. | Run the usability test sessions. | None. |

**Meeting 3 — 09/30/2026** — Questions and answers about Deliverable 3.

| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Clarified with the project managers what the usability test must include. | Consolidate the results of the test (sections 4.12–4.14). | None. |
| Samuel Rendón | Resolved pending questions about the deliverable format (Wiki, repository, review). | Final review of the Wiki and preparation of the Sprint Review. | None. |
| Juan Pablo Lopera | Fixed the dependency and run-instruction issues found by the team. | Push the final changes to `development` and open the Pull Request to `main`. | None. |
| Juan Diego Albanez | Fixed the CORS/port issue and tested the integration. | Support the demo. | None. |
| Daniel Muñetón | Verified the full waiting-list flow with two accounts. | Prepare the demo of the waiting list. | None. |
| Tomás Vera | Ran the usability test with the end users. | Analyze the results and write the conclusions. | None. |


### 5.3. Retrospective

| What should we continue doing? (best practices) | What should we start doing? (process improvements) | What should we stop doing? (process problems / bottlenecks) |
|---|---|---|
| Keeping the defined roles and the weekly follow-up with the project-management team. Developing in the `development` branch and merging to `main` only through Pull Requests. Documenting in the Wiki as we go. | Testing the project on every team member's machine early, using the README, to detect version problems sooner. Running usability tests earlier in the sprint, so the findings can be fixed before the review. Writing automated tests for the critical flows (reservation overlap and waiting list). | Leaving the integration between frontend and backend for the last days of the sprint. Committing generated or system files (e.g., `.DS_Store`) to the repository. |

---

## 6. Sprint Review

The Sprint Review was held with the project management team on 14/10/2026.

**1. Pitch:** Samuel Rendon presented the problem (students lose time looking for a sports court and have no fair way to get one that is fully booked) and the solution, CampusReserve.

**2. Demo of functionality:** the team presented the requirements developed in this sprint, the ones with the greatest value for the final product:

| Functionality | What was shown |
|---|---|
| HU9 — Registration and login | Creating an account and logging in. |
| HU1, HU3 — Search and court status | Filtering by sport and seeing Available / Reserved / Occupied. |
| HU2, HU5 — Reserve a court | Reserving basketball and seeing volleyball rejected at the same time on the shared court. |
| HU6, HU4, HU7 — Waiting list | A second student joins the waiting list, the first one cancels, and the second one is notified and confirms. |
| HU10 — My reservations | Managing reservations and waiting-list entries in one place. |

The team also presented the new user stories defined after the professor's recommendation, and how they will be developed in the next sprint:
- **HU12 and HU13:** AI-based recommendations of popular courts and low-demand time slots.
- **HU14 and HU15:** weather forecast on reservations and automatic bad-weather alerts, using an external weather API.

**Feedback received from the project management team:**
- The new user stories (HU12–HU15) were considered correct, and the team was told that the way they will be developed was clear.
- No suggestions or changes were requested; everything was clear.
