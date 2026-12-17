# MaxGPA: Portfolio Showcase

> **About this repository.** This is a portfolio summary of a team project. It
> contains **no source code** from the project. The original source code stays
> in a private collaborative repository owned by the course organization. This
> page describes the project and my part in it, based on the project's
> documentation and Git history.

---

## Project overview

**MaxGPA** is a web application that shows University of Oregon students the
grades awarded in every required class of a major. It shows grades for all
instructors together and for each instructor, so students can plan a major and
choose instructors to maximize their grade point average (GPA).

It was Project 1 for **CS 422 Software Methodologies**, built by a four-person
team (Group Soar) in October 2026.

Public grade records are hard to use for planning: they're one long table of
class sections and say nothing about which classes a major requires. MaxGPA
combines them:

- **Students** choose a major and a range of years. They see a grade
  distribution for every required class, in degree-plan order.
- **Administrators** load the data the reports need: the grade history, a
  degree plan for each major, and rules that match renamed course codes.

The team followed a full software process: a Software Requirements
Specification (SRS), a Software Design Specification (SDS), a Project Plan with
a work breakdown and logged hours, iterative builds, and a final working system.

## Key features

- **Student grade report:** choose a major and see every required class,
  grouped by year and term in degree-plan order.
- **Per-instructor breakdown:** each class shows a combined chart for all
  instructors, then one chart per instructor, sorted from most A grades to
  fewest.
- **Grade distribution charts:** the share of students who received an A, B,
  C, or did not pass (DNF), drawn as custom SVG bar charts.
- **Year-range filter:** narrow a report to selected academic years.
- **Safe data import:** administrators upload CSV files and check a preview of
  the parsed data. They then confirm to store it or cancel to leave the system
  unchanged.
- **Course reconciliation:** rules match renamed course codes (for example,
  `CIS 210` to `CS 210`), so older grade records line up with today's degree
  plans.
- **Privacy-aware processing:** rows redacted by the Registrar under FERPA are
  left out of the results.
- **Printable reports:** the print layout hides the navigation and controls.
- **One-command setup:** the whole system runs in Docker containers.

## Technologies used

| Area | Technologies |
| --- | --- |
| Front end | React 19, Vite, JavaScript, custom SVG charts (no charting library) |
| Back end | Python 3.12, Flask, Flask-RESTful, PyMongo |
| Database | MongoDB |
| Web server | nginx (serves the React app and proxies `/api` to the back end) |
| Infrastructure | Docker and Docker Compose (three containers) |
| Testing | pytest with mocked modules (back end), Node's built-in test runner (front end) |
| Code quality | Prettier with a pre-commit formatting hook |
| Design and documentation | UML diagrams, Typst (SDS and Project Plan), pandoc |
| Collaboration | Git, GitHub issues, pull requests, issue and PR templates, a GitHub project board |

## Software architecture

MaxGPA is a three-tier web application. Each module has one responsibility, as
defined in the SDS:

```mermaid
flowchart LR
    student["Student<br/>(browser)"]
    admin["Administrator<br/>(browser)"]

    subgraph asset["AssetServer: nginx container"]
        sv["StudentView<br/>(React)"]
        av["AdministratorView<br/>(React)"]
    end

    subgraph apiC["GradeAPI container: Flask-RESTful"]
        api["GradeAPI<br/>REST endpoints"]
        norm["grade_normalizer<br/>parse and clean CSVs"]
        ana["grade_analyzer<br/>compile reports"]
        store["grade_store<br/>database access"]
    end

    db[("MongoDB<br/>container")]

    student --> sv
    admin --> av
    sv -- "JSON over HTTP (/api)" --> api
    av -- "CSV uploads, preview, confirm" --> api
    api --> norm
    api --> ana
    api --> store
    ana --> store
    store --> db
```

| Module | Responsibility |
| --- | --- |
| **StudentView** | Major and year-range selection; displays the report and its charts. |
| **AdministratorView** | Three upload panels (grade history, degree plans, reconciliation rules) with a preview, confirm and cancel workflow. |
| **AssetServer** | nginx serves the built React app and passes `/api` requests on to GradeAPI. |
| **GradeAPI** | The single entry point to the back end: receives HTTP requests, validates input, sends work to the right module, and returns JSON and errors. |
| **grade_normalizer** | Parses grade-history, degree-plan and reconciliation CSVs, applies reconciliation rules and drops redacted rows. |
| **grade_analyzer** | Builds the report: matches required classes to grade records and computes combined and per-instructor grade distributions. |
| **grade_store** | All MongoDB reads and writes, including a staging area for previews that is committed or discarded. |
| **MongoDB** | Stores grades, degree plans, reconciliation rules and pending previews in a persistent Docker volume. |

## My contributions

I was the team's **Software Engineer**, responsible for SDS Section 4
(Software Modules). The team divided the build by layer of the system, and I
owned the **API and integration layer**. Everything below
comes from commits I authored, the Project Plan's record of delivered work, and
the SDS revision history.

### Back end: GradeAPI

- **Designed and built the GradeAPI**, the Flask-RESTful layer that connects
  the React front end to the back-end modules. It grew from my first resource
  skeleton into the eight resources of the final system:
  - the student report
  - preview, confirm and cancel endpoints for grade-history, degree-plan and
    reconciliation uploads
  - lists of available majors and years of data
- **Wrote nearly all of the final GradeAPI code,** according to Git line
  history for the final version.
- **Validation and error handling:** consistent JSON error responses
  (400 for missing input, 404 for missing data or previews), so the front end
  can show clear messages.
- **Integration as the design settled:** reworked the API's calls to match the
  final interfaces of `grade_store` and `grade_analyzer`, fixed the report
  endpoint's arguments, and added the endpoints the student page needed to
  fill its dropdowns. It also takes a major's name from the uploaded
  degree-plan file's name.

### Testing

- **GradeAPI unit tests (pytest):** wrote the API's test suite, with fixtures
  that mock the database and parsing modules. The tests cover missing-input
  errors on every endpoint and success paths for reports, majors and years.
  The suite is part of the final project.
- **Integration tests:** wrote a first set of end-to-end integration tests and
  fixed their test discovery. These stayed on a separate branch and were not
  merged into the final submission.

### Infrastructure

- **Containerised the GradeAPI:** wrote its Dockerfile and its Docker Compose
  service (pull request #40).

### Data and documentation

- **Degree-plan data:** created the degree-plan CSV files for four majors
  (Business BA, Computer Science BA, Computer Science BS and Mathematics BS)
  from the UO Catalog. They ship with the final system.
- **Degree-plan instructions:** wrote the guide for building degree-plan files
  from the catalog. Most of the final version's text is mine.
- **SDS:** wrote the original Software Modules section (Section 4) and its
  diagrams. The team later updated it to match the final implementation.

## Technical challenges and solutions

- **Joining modules built in parallel.** All four members built their layers
  at the same time against interfaces in the SDS, and some of those interfaces
  changed during implementation. *Solution:* I kept the GradeAPI a thin layer
  that delegates to the other modules, and changed its calls whenever an
  interface settled. Unit tests with mocked modules let me check the API on
  its own while the other modules were still changing.
- **Replacing data without mistakes.** A wrong upload could wipe out good
  grade data. *Solution:* a two-step import. Each upload is parsed into a
  staging area and shown to the administrator as a preview. Separate API
  endpoints then confirm it into permanent storage or discard it.
- **Testing an API without a database.** *Solution:* pytest fixtures replace
  the database and parsing modules with test doubles, so the API's routing,
  validation and error responses can be tested quickly and reliably.
- **Real-world data (team challenge).** Course codes change over the years
  (for example, CIS to CS) and some grade rows are redacted for privacy. The
  team handled this with reconciliation rules applied during import and by
  dropping redacted rows. I supported it with the degree-plan data the rules
  match against.

## Software engineering practices

- **A documented process:** SRS, SDS with UML diagrams, and a Project Plan with
  a work breakdown, milestones, estimated and actual hours, and meeting logs.
- **Interface-first, parallel development:** the SDS defined module interfaces
  so each member could build their layer at the same time.
- **GitHub workflow:** feature branches, issues, pull requests, issue and PR
  templates, and a project board for tracking tasks.
- **Automated testing:** back-end unit tests with pytest, front-end tests with
  Node's test runner, and a single script that runs both.
- **Consistent formatting:** Prettier, enforced by a pre-commit hook.
- **Separation of concerns:** each back-end module has a single job (API,
  parsing, analysis or storage).
- **Reproducible environments:** the whole stack starts with one
  `docker compose up` command.

## Screenshots and demonstrations

> _Screenshots and a short demo are coming. Placeholders below._

| Screen | Image |
| --- | --- |
| Student report: major and year selection | `![Student report](screenshots/student-report.png)` |
| Per-instructor grade charts | `![Instructor charts](screenshots/instructor-charts.png)` |
| Administrator upload panels | `![Administrator view](screenshots/admin-uploads.png)` |
| Upload preview before confirming | `![Upload preview](screenshots/upload-preview.png)` |
| Architecture diagram (from the SDS) | `![Architecture](screenshots/architecture.png)` |

- **Demo video:** _link to be added_

## Source code availability

The original source code, documentation and history of MaxGPA remain in a
**private collaborative repository** owned by the course organization and
shared with my teammates. This showcase repository is independent of it. It
contains only this summary and, later, my own screenshots. I can walk through
the code on request where course and team policies allow.

---

_CS 422 Software Methodologies · Group Soar · 2026_
