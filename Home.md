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
Project Deliverable 04 — Business Logic Mini-Sprint

Change Log

During the November 2026 sprint, we expanded our initial Student Study Planner MVP by adding backend functionality and database storage.

One important change was how we handled Canvas integration. We originally considered using the Canvas API or web scraping, but we ended up using Canvas calendar feeds (.ics) instead. This allowed us to import assignments and calendar events without requiring API access.

We also identified a problem with clearing imported calendar data. Previously, users had to manually delete the local database file to start over.

On November 12, we added a Clear Canvas feature that lets users remove imported Canvas assignments and events directly from the application while keeping manually created tasks and study sessions.

Technology Used

Our calendar MVP uses the following technologies:

JavaScript: Used for frontend functionality and backend application logic.

HTML and CSS: Used to build and style the student dashboard.

Node.js: Runs the JavaScript backend.

Express.js: Handles client-server communication through HTTP API endpoints.

SQLite: Stores courses, assignments, calendar events, and study sessions.

better-sqlite3: Provides SQLite database access from Node.js.

ical.js: Parses imported Canvas calendar feeds.

Git and GitHub: Used for version control, feature branches, pull requests, and documentation.

The application follows a layered client-server architecture. The frontend handles user interactions, the backend manages requests and application logic, and SQLite provides persistent storage.

Contributions and Design Decisions

Clear Canvas Calendar Feature — Masih Qureshi (MQ-cmd)

I worked on the Clear Canvas Calendar feature to improve how users manage imported calendar information.

The feature was implemented across three files:

frontend/index.html — Added the Clear Canvas button.

frontend/app.js — Added the confirmation dialog, DELETE request, and dashboard refresh.

backend/server.js — Added the endpoint that removes imported data using a SQLite transaction.

The main design decision was to distinguish Canvas-imported assignments from manually created assignments using the existing source field.

This allows users to clear imported Canvas information without losing tasks they entered themselves.

I tested the feature locally by importing the sample Canvas calendar, adding a manual assignment, and clearing the imported data. The imported assignments and events were removed, while the manual assignment remained.

Design documents:

Conceptual Class Diagram

Detailed UML / Module Diagram

Canvas Import Sequence Diagram

Clear Canvas Calendar Sequence Diagram

Diagrams: [Design diagram files](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/tree/feature/clear-canvas-calendar/docs/design-diagrams)

Implementation: [Pull Request #14](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/pull/14)

Diagram review: Pending teammate verification and approval.

Other Team Contributions

The team will document the remaining members' implemented features, design diagrams, source code links, and contribution percentages for jointly developed components.

Software Reuse

The calendar implementation reuses several established open-source libraries.

Express.js provides HTTP routing and middleware, reducing the need to build a web server from scratch.

better-sqlite3 provides database access and transaction support, simplifying persistent storage.

ical.js handles iCalendar parsing, including calendar events and recurring event information.

For the Clear Canvas feature, we reused the application's existing API helper, database connection, SQLite schema, and frontend rendering functions.

Reusing these components helped keep the new functionality consistent with the existing implementation and reduced duplicated code.

