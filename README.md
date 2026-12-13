# itcc106-3A-pace-club

# MotionX Pace Club (Mobile Sensors)

**Course:** ITCC 106 — Section 3A  
**Repository:** `itcc106-3A-pace-club`  

**MotionX Pace Club** is a mobile fitness tracking and social challenge platform that enables athletes to join club challenges, record physical activities (`run`, `walk`, `hike`, `cycle`) using device sensors, validate telemetry integrity against configurable threshold policies, undergo human moderation when flagged, and earn participation or app-usage badges while maintaining full control over personal history privacy.

---

## Team Roster (Section 3A)
* **Project Lead / System Analyst:** [Full Name]
* **Database Designer (ERD):** [Full Name]
* **Workflow & State Modeler:** [Full Name]
* **Documentation & QA:** [Full Name]

*(See [`docs/team/`](docs/team) for detailed team contributions.)*

---

## Table of Contents
1. [Project Documentation](#project-documentation)
2. [Repository Structure](#repository-structure)
3. [System Features & Business Rules](#system-features--business-rules)
4. [System Workflow Summary](#system-workflow-summary)
5. [Database Architecture (17 Entities)](#database-architecture-17-entities)
6. [System Diagrams](#system-diagrams)

---

## Project Documentation
* **[01 - System Workflow](docs/01-workflow.md):** Step-by-step state transitions, swimlane actor responsibilities (Athlete, System, Moderator), and sensor fallback flows.
* **[02 - Business Requirements](docs/02-business-requirements.md):** Complete functional requirements (`FR-1` to `FR-7`), user roles, business rules (`BR-01` to `BR-06`), and non-functional requirements.
* **[03 - System & Data Analysis](docs/03-analysis.md):** Detailed schema analysis of all 17 normalized database tables, terminal state paths, and technical edge-case handling.

---

## Repository Structure

```text
itcc106-3A-pace-club/
├── docs/
│   ├── team/
│   ├── 01-workflow.md
│   ├── 02-business-requirements.md
│   ├── 03-analysis.md
│   ├── ERD (.png
│   ├── MOTIONX PACECLUB - Pace Club State Diagram (9).png
│   └── SWIMLANE (.jpg
└── README.md
