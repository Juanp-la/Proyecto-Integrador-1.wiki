# Deliverable 1: Project Definition and Software Requirements Specification
 
**Project name:** CampusReserve
**Course:** Proyecto Integrador 1 — Universidad EAFIT, Ingeniería de Sistemas
**Team members:** Samuel Ramírez, Samuel Rendón, Juan Pablo Lopera, Juan Diego Albanez, Daniel Muñetón, Tomás Vera
 
**Note on implementation scope:** This Software Requirements Specification describes the full target product, covering all four resource types identified during requirements elicitation (classrooms, sports courts, library study spaces, and sports equipment). For implementation purposes, the team has scoped the MVP and the first development sprints to the **sports courts module** (soccer, basketball, and volleyball courts) only. Requirements related to the classroom, library study space, and sports equipment modules (FR01-FR05, FR09-FR15) remain part of the documented product vision but are deferred to later iterations, once the sports courts module has been delivered and validated. This does not change the requirements themselves, only the order in which they will be implemented.
 
---
 
## 1. Introduction
 
### 1.1. Product perspective
 
CampusReserve is a new, standalone web-based software product developed for Universidad EAFIT. It is not a component of a larger pre-existing system; it is an independent platform that centralizes the reservation of university resources that are currently managed separately or informally (classrooms, sports courts, library study spaces, and sports equipment).
 
- **System interfaces:** CampusReserve does not depend on any external system to operate. In future iterations it could expose an interface to EAFIT's academic information system to validate student enrollment status, but this is out of scope for the current version.
- **User interfaces:** The product is accessed through a responsive web interface, usable from a desktop browser or a mobile browser. The interface is organized into four independent modules (Classrooms, Sports Courts, Library Study Spaces, Sports Equipment) plus a shared Waiting List and Reservation History view.
- **Hardware interfaces:** None beyond the standard hardware required to run a web browser (computer, tablet, or smartphone with internet access).
- **Software interfaces:** The system requires a web browser (Chrome, Firefox, Edge, or Safari, latest two versions) on the client side, and a web application server plus a relational database on the server side.
- **Communications interfaces:** All communication between client and server occurs over HTTPS. Notifications to students (e.g., waiting list availability) are delivered through the platform's notification channel (in-app and/or email).
- **Memory:** No specific client-side memory constraints; the system must operate within the standard resource limits of a modern web browser.
- **Operations:** The system must remain available during the university's operating hours (6:00 a.m. – 10:00 p.m., Monday to Saturday) with minimal downtime, since reservations are time-sensitive.
- **Site adaptation requirements:** None. The system is designed to be used directly by EAFIT students without additional site-specific configuration.
### 1.2. Product functions
 
CampusReserve allows students to:
 
- Search and reserve classrooms, sports courts, library study spaces, and sports equipment.
- View the real-time availability status of each resource (available, reserved, or occupied).
- Cancel an existing reservation.
- Join a waiting list when a desired resource is fully booked, and be automatically notified if a spot opens up.
- View their personal reservation history.
### 1.3. User characteristics
 
- **Students:** The primary users of the system. They are assumed to be comfortable using standard web and mobile applications, but are not assumed to have any technical or programming background. No specialized training is required to use the platform.
- **Resource administrators (library staff, sports center staff):** Secondary users responsible for keeping resource information up to date (e.g., marking equipment as under maintenance). They are assumed to have basic computer literacy.
- **Accessibility considerations:** The system should be usable by students with varying levels of technical familiarity; no assumption is made about prior experience with reservation systems.
### 1.4. Limitations
 
- **Regulatory policies:** The system must comply with Colombian data protection regulations (Ley 1581 de 2012 — Habeas Data) regarding the storage and processing of students' personal data.
- **Hardware limitations:** None beyond requiring a device capable of running a modern web browser with internet access.
- **Interfaces to other applications:** The current version does not integrate with EAFIT's official academic systems (e.g., enrollment or academic records); this is a limitation to be addressed in a future iteration.
- **Parallel operation:** The system must correctly handle concurrent reservation attempts for the same resource and time slot, guaranteeing that only one reservation is confirmed (no double-booking).
- **Audit functions:** The system keeps a record of reservations and cancellations for traceability purposes, but does not currently implement a full audit trail of every user action.
- **Control functions:** Not applicable beyond standard access control (students can only manage their own reservations).
- **Signal handshake protocols:** Not applicable; the system uses standard HTTPS request/response communication.
- **Quality requirements:** The system must be reliable during peak usage periods (e.g., beginning of the semester), since unavailability directly prevents students from accessing university resources.
- **Criticality of the application:** Medium. The system does not manage safety-critical operations, but its unavailability has a direct operational impact on students' ability to access university spaces.
- **Safety and security considerations:** Only authenticated students may create reservations; a student may only view, modify, or cancel their own reservations.
- **Physical/mental considerations:** None identified beyond standard web accessibility good practices.
---
 
## 2. References
 
**Standards and methodological sources**
 
1. International Organization for Standardization, International Electrotechnical Commission, & Institute of Electrical and Electronics Engineers. (2011). *ISO/IEC/IEEE 29148:2011 — Systems and software engineering — Life cycle processes — Requirements engineering*. ISO/IEC/IEEE. This standard defines the structure of this SRS document (Sections 8.4 and 9.5) and the quality characteristics (necessary, unambiguous, verifiable, singular, etc.) applied to every requirement in Section 3.
2. Mazo, R., & Jaramillo, C. (2019). *Towards a new template for the specification of requirements in semi-structured natural language*. Retrieved from https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language. This reference defines the semi-structured natural-language template ("SHALL" statements, unique requirement codes) used to write the functional, usability, database, and constraint requirements in Section 3.
**Internal project artifacts (developed by the team, Proyecto Integrador 1)**
 
3. CampusReserve Team. (2026). *Product Vision Board*. Universidad EAFIT. Internal document defining the problem statement, target users, and value proposition summarized in Sections 1.2 and 1.3 of this SRS.
4. CampusReserve Team. (2026). *User stories and MoSCoW-prioritized sprint backlog*. Universidad EAFIT. Internal document from which the functional requirements in Section 3.1 were derived; each requirement traces back to a user story with Given/When/Then acceptance criteria recorded in this backlog.
**Problem statement (background for this SRS)**
 
EAFIT students currently lack a unified way to check the availability of, and reserve, classrooms, sports courts, library study spaces, and sports equipment. This results in wasted time and underused resources when reservations are not managed or communicated properly — for example, there is currently no mechanism to notify a student when a resource becomes available after another student cancels a reservation.
 
---
 
## 3. Specific requirements
 
Each requirement below is written using **SHALL** to indicate a mandatory system capability, is singular (one capability per requirement), and is identified with a unique code (`FR` = Functional Requirement, `UR` = Usability Requirement, `DR` = Logical Database Requirement, `CR` = Constraint).
 
### 3.1. Functions (Functional Requirements)
 
**Classroom module**
 
| ID | Requirement | Priority |
|---|---|---|
| FR01 | The system shall allow a student to search available classrooms filtering by date, time range, and building. | Must |
| FR02 | The system shall allow a student to reserve a classroom that is available for the selected time slot. | Must |
| FR03 | The system shall display the status of each classroom as "Available", "Reserved", or "Occupied". | Must |
| FR04 | The system shall allow a student to cancel their own classroom reservation. | Should |
| FR05 | The system shall display the capacity and equipment (e.g., projector, whiteboard) of each classroom in the search results. | Should |
 
**Sports courts module**
 
| ID | Requirement | Priority |
|---|---|---|
| FR06 | The system shall allow a student to search available sports courts filtering by sport type, date, and time. | Must |
| FR07 | The system shall allow a student to reserve a sports court that is available for the selected time slot. | Must |
| FR08 | The system shall allow a student to cancel their own sports court reservation. | Should |
 
**Library study spaces module**
 
| ID | Requirement | Priority |
|---|---|---|
| FR09 | The system shall allow a student to search available study spaces filtering by space type (individual or group) and time slot. | Must |
| FR10 | The system shall allow a student to reserve an available study space. | Must |
| FR11 | The system shall allow a student to cancel their own study space reservation. | Should |
| FR12 | The system shall enforce a maximum reservation duration for library study spaces. | Should |
 
**Sports equipment module**
 
| ID | Requirement | Priority |
|---|---|---|
| FR13 | The system shall allow a student to check the available quantity of a sports equipment item. | Should |
| FR14 | The system shall allow a student to reserve a specific quantity of an available sports equipment item. | Should |
| FR15 | The system shall automatically cancel an equipment reservation, and restore the reserved stock, if the student does not pick it up within 30 minutes of the reserved start time. | Could |
 
**Waiting list (cross-cutting)**
 
| ID | Requirement | Priority |
|---|---|---|
| FR16 | The system shall allow a student to join a waiting list when the requested resource is fully booked for the desired time slot. | Must |
| FR17 | The system shall automatically notify the first student on the waiting list when a reservation for that resource and time slot is cancelled. | Must |
| FR18 | The system shall automatically offer the reservation to the next student in the waiting list if the previously notified student does not confirm within 10 minutes of being notified. | Should |
| FR19 | The system shall display a student's current position in a waiting list. | Should |
 
**Account and history**
 
| ID | Requirement | Priority |
|---|---|---|
| FR20 | The system shall allow a student to register and log in using their EAFIT institutional email address and a password managed by the system (no single sign-on integration with EAFIT's academic system in this iteration). | Must |
| FR21 | The system shall allow a student to view their reservation history across all modules, including past and upcoming reservations. | Could |
| FR22 | The system shall send a confirmation notification to the student immediately after a reservation is created. | Should |
 
*Total: 22 functional requirements (exceeds the minimum of 20 required).*
 
### 3.2. Usability requirements
 
| ID | Requirement |
|---|---|
| UR01 | The system shall allow a first-time student user to complete a resource reservation in no more than 3 steps (search, select, confirm). |
| UR02 | The system shall communicate resource availability status using a color-coded visual indicator that a user can correctly interpret without prior training. |
| UR03 | The system shall display error messages in plain, non-technical language whenever a reservation attempt fails (e.g., resource already booked). |
| UR04 | The system shall achieve a System Usability Scale (SUS) score of at least 75/100, measured through a usability test with at least 10 EAFIT students who have not used the platform before, conducted before the end of the academic term. |
| UR05 | The system's web interface shall be responsive, remaining fully usable on screen widths from 360px (mobile) to 1920px (desktop). |
| UR06 | The system shall allow a student with no prior experience using the platform to complete an equipment reservation in under 2 minutes without external assistance. |
 
*Total: 6 usability requirements (exceeds the minimum of 5 required).*
 
### 3.3. Logical database requirements
 
| ID | Requirement |
|---|---|
| DR01 | The system shall store student data (identification, name, institutional email, and program) required to identify who made each reservation. |
| DR02 | The system shall store resource data (classrooms, sports courts, study spaces, and equipment) including type, location, capacity, and current status. |
| DR03 | The system shall store reservation data (resource, student, date, time range, and status) with high read and write frequency, particularly during peak periods such as the beginning of the academic term. |
| DR04 | The system shall enforce role-based access to data, so that a student can only access and modify their own reservations, while resource administrators can access data for the resources they manage. |
| DR05 | The system shall enforce an integrity constraint preventing two confirmed reservations from overlapping for the same resource and time slot. |
| DR06 | The system shall retain reservation history data for at least 6 months after the reservation date, to support the reservation history feature. |
| DR07 | The system shall maintain the relationships between a resource, its reservations, and its associated waiting list entries, so that a cancellation can be correctly linked to the corresponding waiting list. |
 
*Total: 7 logical database requirements (exceeds the minimum of 5 required).*
 
### 3.4. Constraints
 
| ID | Constraint |
|---|---|
| CR01 | The system shall comply with Colombian data protection regulation Ley 1581 de 2012 (Habeas Data) regarding the collection and storage of students' personal data. |
| CR02 | The system shall be delivered as a web application, deployable within the infrastructure available to the team during the academic term (no paid third-party infrastructure). |
| CR03 | The system shall be developed and delivered within the timeframe of a single academic term, as defined by the Proyecto Integrador 1 course schedule. |
| CR04 | The system shall be accessible from the standard web browsers available in EAFIT's computer labs and personal student devices (Chrome, Firefox, Edge, Safari — latest two versions). |
| CR05 | The system shall not require the purchase of proprietary software licenses beyond those already available to the team through EAFIT or free/open-source alternatives. |
 
---
 
## 4. Video
 
**Video link:** https://youtu.be/W_qvZUnJUuk
**Video link 2:** https://youtu.be/03xmChcUEsc
 
---
 
## 5. Project management
 
### 5.1. GitHub Project
 
**GitHub Project link:** https://github.com/Juanp-la/Proyecto-Integrador-1/projects
 
**Top 10 requirements recorded in the GitHub Project:**
 
| # | ID | Requirement |
|---|---|---|
| 1 | FR01 | Search available classrooms by date, time, and building |
| 2 | FR02 | Reserve an available classroom |
| 3 | FR03 | Display room status (available / reserved / occupied) |
| 4 | FR06 | Search available sports courts by sport type and schedule |
| 5 | FR07 | Reserve an available sports court |
| 6 | FR09 | Search available study spaces in the library |
| 7 | FR10 | Reserve an available study space |
| 8 | FR16 | Join a waiting list when a resource is fully booked |
| 9 | FR17 | Automatically notify the waiting list on cancellation |
| 10 | FR20 | Register and log in with EAFIT institutional credentials |
 
### 5.2. Weekly meetings
 
> Record one entry per student, per week. Duplicate the table below for each weekly meeting.
 
**Week of: _[Sprint 1 kickoff — 2/09/2026]_**
 
| Student | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Samuel Ramírez | Defined the problem/opportunity statement and supported the drafting of the sports courts functional requirements. | Define detailed acceptance criteria for HU1 (search) and HU3 (court status). | None. |
| Samuel Rendón | Coordinated the team as Scrum Master, organized the retrospective, and drafted the SRS Introduction (product perspective, functions, user characteristics, limitations). | Document HU1-HU3 in the Wiki and coordinate the Sprint 1 stand-ups. | None. |
| Juan Pablo Lopera | Defined the proposed solution (value proposition) and the overall design of the four resource modules. | Model the Court entity and the shared basketball/volleyball court constraint. | None. |
| Juan Diego Albanez | Drafted the functional requirements for the sports courts module and the related database requirements. | Implement court search and status display (HU1, HU3). | None. |
| Daniel Muñetón | Drafted the functional requirements for the library and waiting list modules. | Implement the reservation logic and the shared-court validation (HU2, HU5). | Needs the team to finalize the technology stack before starting implementation. |
| Tomás Vera | Defined the usability requirements and reviewed that all functional requirements meet the ISO/IEC/IEEE 29148 quality criteria (unambiguous, verifiable, singular). | Prepare test cases for double-booking and overlapping time slots. | None. |
 
> _Duplicate this table for each subsequent weekly meeting as the project progresses._
 
### 5.3. Retrospective
 
**Sprint 1 retrospective**
 
| What should we continue doing? (best practices) | What should we start doing? (process improvements) | What should we stop doing? (process problems / bottlenecks) |
|---|---|---|
| Keeping a clear division of roles and tasks among team members, which allowed parallel progress without blocking each other. Using Gherkin consistently for user stories and MoSCoW for prioritization, which gave clarity on what to build first. Maintaining constant communication during the sprint and using the GitHub Wiki as the single source of documentation. | Defining the video and other audiovisual deliverables earlier in the sprint instead of leaving them for the end. Distributing development tasks (backend/frontend) from the beginning of the sprint instead of concentrating effort on documentation first. Recording weekly meeting notes and the retrospective as the sprint happens, not only before the deliverable deadline. | Concentrating almost all of the sprint's effort on documentation and leaving the recording of the video, and the population of the Project Management section, for the last few days before the deadline. |
 
### 5.4. Class assignments
 
> Add links to the class assignments developed throughout the course as they are completed.
 
- https://youtu.be/W_qvZUnJUuk
- https://youtu.be/03xmChcUEsc
 