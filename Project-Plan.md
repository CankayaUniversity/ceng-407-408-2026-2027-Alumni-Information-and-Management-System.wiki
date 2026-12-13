**Alumni Information and Management System (Mezun Bilgi Sistemi)** · Çankaya University · Computer Engineering  
**CENG 407** · Fall 2026 · **28 September – 28 December 2026** · **Supervisor** Abdül Kadir Görür

## 1. Project Overview

Graduates who lose access to their student accounts often need staff assistance. Alumni Relations also combines annual reports manually and tracks card corrections across multiple screens. The project brings account recovery, card tracking and multi-year reporting into one web application.

## 2. Project Scope

**CENG 407** covers the literature review, requirements, technical design, prototype and acceptance test plan. The team will select the core features for the live demonstration during rehearsal, based on which workflows are ready to show with synthetic data.

Reporting is the unit’s first priority. A department coordinator must see the same authorized records on screen and in exported files.

OBS remains the authoritative source for academic records. The test environment will use a simulated identity provider and Mailpit for email checks. Live OBS and e-Devlet connections, institutional email and a public domain depend on university authorization. Staff record printing and shipping events manually. The system records a reshipment fee option without collecting payment. Personal data stays out of external AI services.

## 3. Work Packages

| ID | Work package | Expected outcome |
| --- | --- | --- |
| WP01 | Discovery | Define the problem, users and constraints. |
| WP02 | Literature review | Compare at least three portals and justify the technical approach. |
| WP03 | Workflow demo | Build an interactive prototype and review selected workflows using synthetic data. |
| WP04 | Requirements | Map the 18 requests to requirements and acceptance criteria. |
| WP05 | Architecture | Specify service boundaries, data ownership and the test environment. |
| WP06 | Design, report and presentation | Submit the report, rehearse the demo and present the prototype. |

## 4. Team Members and Responsibilities

| Team member | Fall semester responsibilities |
| --- | --- |
| Emre SARICA | Define Django service boundaries, draft the OBS data contract and configure the Docker environment with test providers. |
| Mehmet Mert ABEŞ | Design the graduate portal and staff review screens. Model card application states, photo versions and return handling. |
| Abdullah Oytun DERTLİ | Map stakeholder requests to requirements. Design the sign-in and account recovery flows, document access rules and specify expected behavior for email retries and audit logs. |
| Mehmet Fatih YILMAZ | Model graduate and degree records in PostgreSQL, prepare synthetic data and define counting rules, dashboard filters and Excel export layouts. |

**Shared responsibilities**

The team reviews the literature and agrees on the architecture. Emre and Mehmet Fatih check the database schema against the OBS contract. Each member drafts the acceptance scenarios for their area. Together, the team reviews T01–T16, builds the interactive prototype and checks the selected workflows with sample data. All four members contribute to the Wiki, final report and presentation.

## 5. Project Schedule

The 36 tasks span **14 project weeks**, from **28 September to 28 December 2026**. The report is due on 25 December in week 13. The team will select the features, check the demo and rehearse on 26–27 December, then present the prototype on 28 December in week 14. All dates are inclusive.

| Work package | Start | End | Tasks |
| --- | --- | --- | --- |
| WP01 · Discovery | 28 Sep | 23 Oct | F01–F04 |
| WP02 · Literature review | 26 Oct | 15 Nov | F05–F08 |
| WP03 · Workflow demo | 16 Nov | 29 Nov | F09–F13 |
| WP04 · Requirements | 30 Nov | 13 Dec | F14–F20 |
| WP05 · Architecture | 07 Dec | 21 Dec | F21–F27 |
| WP06 · Design, report and presentation | 14 Dec | **28 Dec** | F28–F36 |

## 6. Gantt Chart

### 6.1. Visual Project Schedule

The chart shows 36 tasks across 14 project weeks. Select the image to view the full schedule.

[![Alumni Information System — Fall 2026 Gantt chart, 28 September to 28 December](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/Gantt.png)](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/Gantt.png)

### 6.2. Detailed Gantt Chart File

[Download the detailed Gantt chart (.xlsx)](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/Gantt.xlsx)

### 6.3. Legend and Abbreviations

| Color | Activity |
| --- | --- |
| Teal | Discovery and research |
| Blue | Prototype and requirements |
| Purple | Architecture, design, review and rehearsal |
| Red | Report submission and final presentation |

**WP01–WP06** identify work packages, **F01–F36** identify tasks and **W1–W14** identify project weeks.

## 7. Project Milestones

| Date | Milestone | Evidence |
| --- | --- | --- |
| 15 Nov 2026 | Literature review | Comparison of alumni systems and technology choices |
| 29 Nov 2026 | Scope draft | Version 1.0 and stakeholder request mapping |
| 13 Dec 2026 | Planning review | Work packages, team assignments and Gantt chart |
| 21 Dec 2026 | Technical design | Schema, service boundaries and test environment |
| 24 Dec 2026 | Final team review | Checked report and appendices |
| **25 Dec 2026** | **Fall report upload deadline** | **Submission receipt** |
| **28 Dec 2026** | **Final Presentation & Prototype Demonstration** | Slides and live prototype walkthrough |

## 8. Deliverables

- Literature and Technology Review and the project scope document
- Requirements specification and acceptance scenarios T01–T16
- Data model and OBS data contract
- Wiki Project Plan and Gantt chart
- Final report with appendices and submission receipt
- Presentation slides and an interactive prototype demonstrating selected system features

## 9. Project Monitoring and Updates

At each weekly meeting, the team reviews progress against the planned dates and links the relevant document, issue or pull request. The team records blockers and revises affected dates in the Wiki. Open institutional decisions remain in the S1–S14 log.

For each acceptance scenario, the team records the relevant requirement, sample inputs and expected result. During rehearsal, the team selects the prototype workflows that are ready for the live demonstration.

## 10. Related Documentation

- *Literature and Technology Review – Mezun Bilgi Sistemi*, 15 November 2026
- *Mezun Bilgi Sistemi – Project Scope*, draft v1.0, 29 November 2026
- *Mezun Bilgi Sistemi Rehberi* and technical design presentation
- Project Tracking Form (CENG-03)
