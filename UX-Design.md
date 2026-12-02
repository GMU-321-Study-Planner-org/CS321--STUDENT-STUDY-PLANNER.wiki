
# UX Design — Student Study Planner (Plan of Study)

**CS 321 Deliverable: User Experience (UX) Design**  
**Repository:** [CS321 Student Study Planner](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER)

## 1. UX overview and goals

Plan of Study gives students one workspace for keeping track of courses, assignments, deadlines, events, study sessions, and goals. The intended users are college students balancing several courses and competing deadlines. The interface should make it easy to answer three questions: **What should I work on next? When is it due, and when can I study? How am I progressing?**

Design goals are (1) clear navigation, (2) easy identification of urgent work, (3) simple and reversible task management, (4) reliable feedback when Canvas is linked or synced, (5) understandable separation between scheduled hours and actual focused time, and (6) accessible interaction across screen sizes.

## 2. Interface structure and user interaction

The existing implementation has a sign-in/create-account screen and the following sidebar pages:

| Page | Main purpose | Primary controls and information |
|---|---|---|
| Dashboard | Quick overview | Course/task/session statistics, **Up next**, study sessions, shortcuts |
| Assignments | Manage coursework | Search, course/status filters, sort, add task, edit/delete manual tasks, complete/restore |
| Calendar | View workload over time | Week navigation, imported events, planned study sessions, add task/session |
| Courses | Prioritize course workload | Per-course priority from 1 to 5 |
| Study Analytics | Review workload and progress | Tracked/completed/overdue tasks, planned hours, course breakdown |
| Goals & Focus | Measure study activity | Weekly goal, actual logged study time, focus timer, saved sessions |
| Settings | Personalization | Profile, academic preferences, appearance, privacy settings |

The persistent sidebar offers predictable navigation. The header identifies the current page and presents Canvas calendar controls and account access. The dashboard puts summary counts above upcoming assignments and study sessions, so students can assess workload before switching to a detailed page. A sidebar toggle helps support narrower screens.

### Core workflow A: Canvas calendar connection

The student selects **Link Canvas calendar**, pastes a Canvas ICS feed URL, and imports events. The server validates the URL, fetches and parses the calendar, saves assignments and events separately, and returns results. The browser refreshes planner state to show imported data. Subsequent Sync and Clear Canvas actions are available after linking. Clear actions should have descriptive confirmation, and errors should explain whether the URL is invalid or the feed cannot be loaded.

### Core workflow B: Task management and prioritization

The student views **Up next**, then searches or filters the assignments page by course, deadline status, and sort order. Manual tasks can be created, edited, deleted with confirmation, marked complete, and restored. Canvas-synced assignments remain managed by Canvas, so editing/deleting them in the planner is intentionally restricted. Course priorities from 1 to 5 affect queue ordering and should be accompanied by clear explanatory text.

### Core workflow C: Schedule and track study time

The student creates a study session and sees it in Calendar. Goals & Focus then allows the student to start, pause, reset, and save a focus session to measure time actually spent studying. Analytics distinguish **planned/scheduled hours** from **actual logged focus hours**; a scheduled session is not proof that the student studied.

## 3. Three design diagrams

These are the project's existing editable diagrams, referenced here rather than recreated inconsistently. Each diagram illustrates a different layer of the UX and supporting design.

### Diagram 1 — Conceptual Class Diagram



[Editable diagram](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/blob/main/docs/design-diagrams/01-conceptual-class-diagram.drawio)

**Explanation:** This diagram models the main academic entities: Canvas Feed, Assignment, Calendar Event, Course, and Study Session, and their associations/multiplicities. Assignment includes title, due date, completion state, and source (Canvas or manual); Course includes course code, name, and priority; Study Session includes start time, duration, and topic. The diagram clarifies the difference between academic deadlines, general calendar events, and study time that the user schedules. It is a conceptual model, not a literal list of JavaScript classes.

### Diagram 2 — Detailed Module / UML Design



**Explanation:** The module view separates the browser UI, Express API, Canvas calendar processing, assignment prioritization, and SQLite database. The interface sends user commands and renders results; backend logic validates actions, processes the calendar feed, ranks assignments, and persists changes. This separation supports consistent experiences across Dashboard, Assignments, and Calendar. **Design-snapshot note:** The diagram shows earlier module paths; current code also appears under `backend/public/` and `backend/server/`. Diagram labels should be reconciled with the current implementation before presenting them as exact source locations.

### Diagram 3 — Canvas Import Sequence Diagram



**Explanation:** The student enters an ICS feed URL in the browser. The browser sends a link request to Express, which validates the input and asks the Canvas module to fetch and parse the feed. The resulting assignments and events are saved in SQLite; the API returns a result; the browser reloads application state and displays the imported tasks and events. This diagram makes the connection between an on-screen action and the visible feedback explicit. It also identifies failure points at which the UI should show actionable errors rather than silently losing data.

**Supplemental existing diagram:** [Clear Canvas Calendar sequence](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/blob/main/docs/design-diagrams/04-clear-calendar-sequence.drawio) documents the destructive reverse workflow. The three diagrams above are the core set for this deliverable.

## 4. Example end-to-end user journey

1. Student signs in and lands on Dashboard.
2. **Up next** displays incomplete tasks and deadlines.
3. Student opens Assignments, filters by course, and checks the due date.
4. Student plans a study session from the task or calendar area.
5. Student views the session in Calendar alongside imported commitments.
6. Student uses Focus Timer to record actual time studied.
7. After finishing the task, student marks it complete and sees the completion state reflected in the dashboard and analytics.

**Desired outcome:** A student can turn a discovered deadline into a concrete study plan without having to copy information across several apps.

## 5. UX decisions and design rationale

**Navigation:** A consistent sidebar lowers the cost of switching between closely related academic workflows. **Information hierarchy:** The dashboard emphasizes immediate obligations before historical analytics. **Task ownership:** Imported Canvas tasks are visibly distinguished from editable manual tasks, preventing confusion about which system owns the source record. **System feedback:** Live status messages, updated counts, clear validation messages, and confirmations prevent uncertainty. **Planning versus measurement:** Scheduled study time is distinct from verified/logged study time, so charts do not overstate progress.

## 6. Accessibility, usability, and error handling

- Make all navigation, dialogs, filters, and actions keyboard accessible, with visible focus states.
- Use meaningful labels for inputs and accessible names for icon-only buttons; do not communicate deadline status by color alone.
- Provide readable contrast, straightforward text, and responsive layouts that avoid horizontal scrolling where practical.
- Announce success/failure feedback in status or alert regions as appropriate.
- Validate manually entered assignment fields and Canvas URLs; preserve previously saved work when a request fails.
- Confirm task deletion and Canvas calendar clearing, explaining exactly what will be removed.
- Show dates and times clearly and consistently, and keep scheduled versus logged hours separate.

These are design criteria; they do **not** imply the complete implementation has passed an accessibility audit.

## 7. Proposed usability tests and acceptance criteria

| Test | What success looks like |
|---|---|
| Find upcoming work | Student identifies their next task from the dashboard without help. |
| Link Canvas | A valid feed loads and its tasks/events become visible; failures show understandable error messages. |
| Manage a manual assignment | Student creates, edits, completes, restores, and deletes a manual task without losing unrelated data. |
| Find a task in a busy semester | Search, filter, sort, and Reset work as their labels imply. |
| Adjust course priority | Student changes 1–5 priority and sees a corresponding queue ordering change. |
| Plan a session | Student schedules a study block and finds it again in Calendar. |
| Interpret analytics | Student correctly distinguishes planned hours from actual time recorded by the Focus Timer. |
| Accessible task flow | Student can reach key actions via keyboard and understand status changes. |

A useful evaluation would observe several students attempting these tasks, note errors and confusing labels, and revise the interface from their feedback. **No user-study results are claimed here.**

## 8. Implementation references

- [Project README](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/blob/main/README.md)
- [Current dashboard markup](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/blob/main/backend/public/index.html)
- [Canvas synchronization design](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/blob/main/docs/canvas-sync.md)
- [Assignment management notes](https://github.com/GMU-321-Study-Planner-org/CS321--STUDENT-STUDY-PLANNER/blob/main/ISSUE-8-CONTRIBUTION.md)
- [All existing design diagrams](https://github.com/GMU-321-Study-Planner-org/CS321-
<img width="1924" height="1874" alt="diagrams drawio" src="https://github.com/user-attachments/assets/82ee5dea-73ba-4783-85b6-a4ba55595e47" />
<img width="1924" height="1874" alt="diagrams drawio" src="https://github.com/user-attachments/assets/2e308c67-206b-4a8a-9a01-236c94c645fe" />
-STUDENT-STUDY-PLANNER/tree/main/docs/design-diagrams)

---

*UX design deliverable prepared from the repository's existing interface and diagrams. Proposed requirements and test procedures are distinguished from verified implementation and testing.*



<img width="597" height="592" alt="Screenshot 2026-12-02 141240" src="https://github.com/user-attachments/assets/8fcccf10-38d5-43e3-a932-ea44c5b39410" />
<img width="1246" height="1108" alt="Screenshot 2026-12-02 141321" src="https://github.com/user-attachments/assets/bd05da41-113b-427b-801f-b48f3dbd6d70" />
<img width="1090" height="739" alt="Screenshot 2026-12-02 141331" src="https://github.com/user-attachments/assets/ba39f178-1bf2-437e-9f4d-7a5492f41e6e" />