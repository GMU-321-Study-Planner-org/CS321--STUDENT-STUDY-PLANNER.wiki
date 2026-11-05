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

