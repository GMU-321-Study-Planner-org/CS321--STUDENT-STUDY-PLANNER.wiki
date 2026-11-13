Student Study Planner

## Project Overview

For our CS 321 project, we're working on a Student Study Planner to help students stay organized with their classes, assignments, and exams.

The idea is to have one place where students can keep track of their schoolwork, see upcoming deadlines, and figure out which assignments they should focus on first. We also want to eventually include features that make studying easier, such as AI-generated study materials and Canvas integration.

## Project Goals

Our main goals for this project are:

- Create a dashboard where students can view their courses and assignments.
- Allow students to add assignments and keep track of due dates.
- Help students prioritize assignments based on deadlines and importance.
- Provide a way for students to organize their weekly study schedules.
- Explore adding AI features to help with studying and exam preparation.
- Find a way to bring coursework information from Canvas into our planner.

## Minimum Viable Product (MVP)

For our first version, we're keeping things simple and focusing on the basic features.

Our MVP will include:

- A basic dashboard for courses and assignments.
- The ability to manually add assignments.
- Tracking upcoming deadlines.
- Organizing assignments by priority.

We want to get these features working before moving on to more advanced functionality like the AI chatbot, study material generation, and Canvas integration.

## Canvas Integration

One of the features we're interested in adding is the ability to pull assignment information from Canvas so students don't have to enter everything manually.Since we don't expect to have access to the Canvas API, we're considering using web scraping to collect information such as assignment names and deadlines. We haven't decided on the exact approach yet, so we'll need to research how to do this while keeping student information secure and following Canvas's access restrictions. For now, students will be able to enter assignments manually, and we'll work on Canvas integration in a later phase.

## Project Structure

We've organized our GitHub repository into a few different folders:

Frontend/ – The dashboard and user interface.
Backend/  – The logic behind the application.
Database/ – Where application data will be stored.
Docs/     – Project documentation and requirements.

## Current Progress

So far, we've created the GitHub repository, set up the basic folder structure, and outlined the features we want to include.

We're currently in the early stages of development and are focusing on planning out the MVP. More functionality will be added as we move through the project.

Our team also meets weekly to discuss progress, divide up tasks, and figure out what needs to be done next.

Diagram:


<img width="437" height="422" alt="image" src="https://github.com/user-attachments/assets/f2c35e9f-bb67-4275-8794-d3e521a80e32" />


Issue: Core UI, Navigation, and Layout
User Story: As a student, I want a clean dashboard and sidebar to switch between views.
Storyboard / Sub-Issue:
Without Feature: The user has to open multiple browser tabs or disparate documents (syllabus PDFs, notes) to access calendar views, course details, and task lists, leading to a cluttered workspace and poor organization.
With Feature: The user opens the web application and sees a clean main dashboard. Using the persistent sidebar navigation, the user seamlessly switches between the Calendar, Course Manager, Task List, and Settings views with single clicks.
Technologies: React, JavaScript, HTML, CSS.

<img width="212" height="171" alt="Screenshot 2026-11-04 191459" src="https://github.com/user-attachments/assets/32f92cbb-18de-49fd-8f8f-9b78b8033cc4" />



Issue: Interactive Academic Calendar
User Story: As a student, I want to view monthly and weekly schedules with color-coded courses and deadline alerts.
Storyboard / Sub-Issue:
Without Feature: The user uses a static paper planner or basic non-academic digital calendar where assignments look identical, deadlines are easily overlooked, and detailed session info cannot be expanded.
With Feature: The user opens the calendar view in FullCalendar. Course events and study blocks appear color-coded by subject with visual warnings for approaching/overdue deadlines. Clicking any event opens a detailed modal displaying task type, priority, and completion status.
Technologies: FullCalendar, React, JavaScript.

<img width="113" height="150" alt="Screenshot 2026-11-04 191515" src="https://github.com/user-attachments/assets/c48c4a5b-7c43-469c-b3f2-aad13857645a" />





----------------------------------------------------------------------------------------------------------------------------------------------

# Project Deliverable 04 — Business Logic Mini-Sprint

## 1. Change Log

During this sprint, our team worked on turning the Student Study Planner from an initial project structure into a functional application with a frontend, backend, and database.

### Calendar Integration
- Added Canvas calendar integration using iCalendar (`.ics`) feeds instead of the Canvas API or web scraping.
- Added functionality to import assignments and calendar events.
- Added support for syncing Canvas information again when assignments or deadlines change.
- Added a weekly calendar view and an assignment queue.
- Added support for course priorities and manually created study sessions.

### Clear Canvas Feature
**Contributor:** Masih Qureshi (`MQ-cmd`)

- Added a **Clear Canvas** button to the user interface.
- Added a confirmation message before deleting imported calendar information.
- Implemented a `DELETE /api/calendar` endpoint in the Express backend.
- Used a SQLite transaction to remove imported Canvas assignments and calendar events.
- Preserved manually added assignments and study sessions.
- Removed the saved Canvas calendar link so the user can connect a new feed.

**Implementation:** [Pull Request #14](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/pull/14)

### Other Features in Development

The team is also working on:

- Assignment editing, deletion, and completed-task management — [PR #13](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/pull/13)
- Onboarding and course-priority setup — [PR #15](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/pull/15)

These features are documented separately because their pull requests have not yet been merged into the main application.

---

## 2. Technologies Used

The implemented calendar MVP uses the following technologies and tools:

| Technology | Purpose |
|---|---|
| HTML | Defines the dashboard, forms, buttons, and calendar layout. |
| CSS | Styles the interface and provides responsive layouts. |
| JavaScript | Handles frontend interactions and application logic. |
| Node.js | Runs the backend application. |
| Express.js | Provides REST API endpoints for the frontend. |
| SQLite | Stores assignments, courses, calendar events, settings, and study sessions. |
| better-sqlite3 | Connects the Node.js backend to SQLite. |
| ical.js | Parses Canvas iCalendar feeds and recurring events. |
| Git and GitHub | Supports version control, feature branches, and code reviews. |

### Application Architecture

The implemented calendar application uses three main layers:

**1. Presentation Layer**
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

Handles the user interface, calendar display, forms, and user interactions.

**2. Application / Business Logic Layer**
- `backend/server.js`
- `backend/canvas.js`
- `backend/priority.js`

Handles API requests, Canvas import and synchronization, assignment ranking, and application rules.

**3. Persistence Layer**
- `database/db.js`
- SQLite database

Handles persistent storage and database schema management.

The layers interact through frontend HTTP requests, Express backend handlers, and database operations. Some SQL operations are currently performed directly in backend route handlers.

---

## 3. Contributions and Design Decisions

### Masih Qureshi — Clear Canvas Calendar

**GitHub:** `MQ-cmd`

**Feature:** Clear Canvas Calendar

**Pull Request:** [PR #14](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/pull/14)

### Implementation

I implemented the Clear Canvas feature to allow users to remove imported Canvas calendar information without having to manually delete their database.

**Files modified:**

- `frontend/index.html` — Added the Clear Canvas button.
- `frontend/app.js` — Implemented the confirmation dialog, API request, and dashboard refresh.
- `backend/server.js` — Implemented the DELETE endpoint and database transaction.

### Design Decisions

**1. Separating imported assignments from manual tasks**

The database already stores a `source` value for assignments. I used this existing field to identify assignments imported from Canvas.

The Clear Canvas operation deletes assignments where `source = 'canvas'`, leaving manually created assignments unchanged.

**2. Using a database transaction**

The backend performs the deletion inside a SQLite transaction. This helps keep the database consistent if an operation fails.

**3. Confirming before deletion**

The frontend displays a confirmation prompt to reduce accidental deletion.

**4. Refreshing the interface**

After the backend completes the operation, the frontend reloads the application state to show the updated assignments and calendar.

### Testing

I tested the feature locally by importing Canvas calendar information, adding a manual assignment, and using the Clear Canvas button.

The imported assignments and events were removed, while the manually created assignment remained.

This was a manual functional test. Automated tests for the new Clear Canvas endpoint have not yet been added.

### Design Diagrams

Four diagrams were created to explain the application structure and feature behavior.

1. **Conceptual Class Diagram** — Shows the relationships between courses, assignments, calendar events, study sessions, and calendar feeds.
2. **Detailed UML / Module Diagram** — Shows the frontend, backend, and database components and their responsibilities.
3. **Canvas Import Sequence Diagram** — Shows how calendar information moves from the frontend through the backend and into the database.
4. **Clear Canvas Sequence Diagram** — Shows the confirmation, DELETE request, database changes, and dashboard refresh.

**Diagram files:** [View UML Diagrams](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/tree/feature/clear-canvas-calendar/docs/design-diagrams)

**Teammate Review:** Pending approval.

### Other Team Members

The remaining team members will document their implemented features, code contributions, four design diagrams per person, design decisions, and shared contribution percentages where applicable.

---

## 4. Software Reuse

Our application uses existing libraries and components rather than building every function from scratch.

### Express.js

**Source:** https://expressjs.com/

We use Express.js to create HTTP endpoints and handle communication between the frontend and backend.

**Benefit:** Simplifies server development and request handling.

### better-sqlite3

**Source:** https://github.com/WiseLibs/better-sqlite3

We use better-sqlite3 to execute SQL queries and manage database transactions.

**Benefit:** Provides a straightforward way to store and retrieve application data.

### ical.js

**Source:** https://github.com/kewisch/ical.js

We use ical.js to parse iCalendar feeds from Canvas, including recurring events and date information.

**Benefit:** Avoids having to implement a calendar parser from scratch.

### Reuse Within Our Application

For the Clear Canvas feature, we reused existing components from the project:

- The frontend API request helper.
- The existing Express application.
- The existing database connection.
- The `source` field in the assignments table.
- The application's state-loading and rendering functions.

This allowed the feature to fit into the existing application without introducing additional dependencies.

---

## 5. Current Implementation Status

The calendar MVP currently includes:

- Canvas iCalendar feed importing and synchronization.
- Assignment and event storage in SQLite.
- A weekly calendar view.
- Manual assignment creation.
- Assignment completion tracking.
- Course priority selection.
- Assignment ranking using a min-heap.
- Study session creation.
- Clear Canvas functionality on its feature branch.
- A local demo feed for testing without a real Canvas account.

**Important:** The calendar implementation is on the `Interactive-Academic-Calender` branch. The Clear Canvas feature is on `feature/clear-canvas-calendar` and is awaiting integration through PR #14.

React, FullCalendar, and AI-generated study tools are not part of the reviewed calendar implementation.
