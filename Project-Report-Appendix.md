# Appendix A – Mandatory Project Report Supplement Form

> *Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

**Project:** Alumni Information and Management System (Mezun Bilgi Sistemi)

**Course and term:** CENG 407, Fall 2026–2027

**Supervisor:** Abdül Kadir Görür

---

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).

We used topics from the mathematics and computer engineering courses below. The project has no physical component, so no topic from physics was needed.

### CENG 356 Database Management Systems

**Topics:** entity relationship modelling, keys, normalization, constraints and transactions.

**Purpose:** we modelled graduates, degrees, card applications, photo versions and shipments as related tables. Unique keys prevent duplicate graduates when the same OBS batch is imported twice. A status change and its email job are planned as one transaction.

### CENG 396 Software Engineering

**Topics:** requirements analysis, user stories, acceptance criteria, UML, traceability and version control.

**Purpose:** we mapped 18 stakeholder requests to 31 requirements and 16 acceptance scenarios, prepared use case and state diagrams, and followed the work with GitHub issues.

### CENG 124 Discrete Structures and CENG 491 Formal Languages and Automata

**Topics:** sets, relations and finite-state machines.

**Purpose:** the card application is a state machine. Each transition has a permitted starting state and a responsible role. Set operations describe which records belong to a department and to a selected filter.

### CENG 111, CENG 114 Computer Programming I–II and CENG 241 Object Oriented Programming

**Topics:** functions, data types, modularity, encapsulation and interfaces.

**Purpose:** the prototype keeps the state transitions in one group of functions. In the planned system, OBS, the identity provider and the mail service stand behind interfaces, so test providers can replace them.

### CENG 218 Data Structures and CENG 383 Algorithms

**Topics:** lists, maps, sorting, filtering and queues.

**Purpose:** the work queue is ordered by priority and waiting time. Reports filter and group the application records. Email jobs wait in a queue until they are sent.

### CENG 235 Introduction to Probability and Statistics

**Topics:** pseudo-random numbers, weighted selection, averages and ratios.

**Purpose:** the prototype creates 140 fictional applications from a fixed seed with weighted states, so every run gives the same data. The report screen shows the average review time and the photo rejection rate.

### CENG 393 Computer Networks

**Topics:** client–server communication, HTTP, SMTP and timeouts.

**Purpose:** we defined how the system behaves when OBS or the mail service does not answer, and planned email tests over local SMTP.

---

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.

**Federated identity and account recovery:** we studied the NIST Digital Identity Guidelines, e-Devlet documents and research on recovery questions. This is why the design uses personal data only to find a record and not to prove identity.

**Attribute-based access control:** we learned how to combine roles with the assigned department, and applied the rule to screens, totals and downloaded files.

**Personal data protection rules:** we reviewed the parts of KVKK (Law No. 6698) and Law No. 6563 that affect privacy notices, access to exports and benefit messages.

**Data contracts:** we wrote a field-level contract for OBS data, with rules for repeated, late and conflicting records.

**Requirements traceability:** we prepared a matrix that connects each request to a requirement, a measurable outcome, a scenario and the prototype status.

**Repeatable synthetic data:** we used a seeded generator and a fixed reference date to obtain the same records in every demonstration.

**Django 5.2, PostgreSQL 18, Docker Compose and Mailpit:** we studied these tools to choose the architecture and to specify the test environment. They have been used at design level only. Implementation starts in CENG 408.

**Techniques named in the Project Proposal Form:** the form lists three techniques that no course covers. These are Playwright for identity tests, saving a status change and its pending email in one transaction, and checking a versioned photo archive against a manifest. In CENG 407 they are part of the design only. We will learn them in practice and apply them in CENG 408.

**GitHub Issues, Wiki and Markdown with Mermaid diagrams:** we used them for task tracking, documentation and flow diagrams.

---

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.

**The selected technologies did not change.** The Project Proposal Form lists Python, Django 5.2 LTS, Django Templates, Bootstrap, PostgreSQL 18, Docker Compose, Mailpit, openpyxl, pytest-django and Playwright. The design in this report uses the same list. The form also states that these choices may be refined during development. The following points were added or are different from the form.

**A browser prototype was added.** The form does not list a separate prototype technology. We built the prototype as one HTML file with JavaScript and fictional records. Reason: the workflow could be shown and discussed without a server, a university account or live data. The team will continue to improve it until the presentation on 28 December 2026.

**The server tools have not been used in practice yet.** Django, PostgreSQL, Docker Compose, Mailpit, pytest-django and Playwright are specified in the design, but no application code or test uses them. Reason: the fall semester was used for requirements, design and the prototype. This work starts in CENG 408.

**The prototype reads and shows CSV text instead of Excel files.** The form selects openpyxl for Excel. Reason: openpyxl runs on the server, and the prototype has no server.

**Further changes are possible.** If the Alumni Office or the IT department answers an open question differently from our assumption, we will record the change and its reason in the CENG 408 report.

---

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

> What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.

We considered the following limitations while preparing the design.

**No live OBS or e-Devlet access.** Both need authorization from the university. We placed them behind adapters and planned a test identity provider and a local OBS adapter.

**The prototype has no server.** It keeps records in browser memory and loses all changes when the page is reloaded. It cannot prove authorization, persistence, email delivery or file creation. We therefore marked each acceptance scenario as exercised, partly exercised or planned.

**Synthetic data is cleaner than real data.** The generated records do not contain the inconsistent addresses and missing fields expected in old records. In the prototype each graduate has one degree. The case with two degrees is described in the OBS data contract and will be added to the database test data.

**Test services do not prove live behaviour.** As stated in the Project Proposal Form, test providers cannot show that live OBS or e-Devlet access works. Mailpit captures messages locally and cannot confirm delivery to real inboxes. We state this limit next to the planned tests.

**Email is not a strong identity proof.** The lookup route depends on an address that was verified earlier. A graduate without such an address is directed to e-Devlet or to the office.

**Published information about other systems is limited.** University web pages describe what applicants see but say little about staff software. We used them as examples of procedures and not as proof of performance.

**Fourteen questions are still open.** We recorded our assumptions, such as the counting unit and the reminder period, so they can be changed after the office answers.

---

## 5. Addressing Future Requirements (PÇ3)

> Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)

**Maintenance:** the design divides the system into modules, and each record has one owning module. Requirement codes connect the scope, the scenarios and the design, so the effect of a change can be followed.

**Changing external services:** OBS, identity and mail connections are separated by adapters. A new access method, such as an API instead of a file transfer, changes only the adapter.

**Changing rules:** rejection reasons, reminder periods, partner benefits and the newsletter link are planned as settings managed by the office. They are not fixed in the code.

**Growth in use:** large exports and email run in a background process, so they do not block the web pages. Reports read from the alumni database and do not add load to OBS. Expected user numbers are not known yet, and load tests are planned after the core modules are implemented.

**Second term:** shipping, returns, Excel import and partner benefits are already part of the data model or module plan. They can be added after the core card process without changing its states.

**Hardware:** the project has no hardware design. Server capacity will be agreed with the IT department before a pilot.

---

## 6. Realistic Constraints and Conditions (PÇ3)

> Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints. • a. Economic Constraints and Cost: Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations). • b. Environmental Issues and Sustainability: Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals). • c. Manufacturability: Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times). • d. Health and Safety: Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface). • e. Ethical and Legal Dimensions: List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit). • f. Social and Political Dimensions: Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).

The Project Proposal Form identified two constraints: **a. Economic Constraints and Cost** and **e. Ethical and Legal Dimensions**. The other items were considered during the project.

**a. Economic constraints and cost (identified in the form):** the main cost is the time of four students over 14 weeks. The selected server software, Django, PostgreSQL and Mailpit, is open source and has no licence fee. Mailpit replaces a paid mail service during development. Hosting, maintenance and email costs depend on the university infrastructure and have not been calculated. The system does not collect reshipping fees. It only records who pays.

**b. Environmental issues and sustainability:** the product is software and creates no direct material waste. Correct photo versions and checked addresses may reduce reprinted and returned cards. The form did not select this constraint. It relates the project to four UN goals: SDG 4 (cohort comparison by departments), SDG 8 (reaching graduates with career opportunities), SDG 9 (a service layer that exchanges records with OBS) and SDG 16 (recorded decisions and visible rejection reasons). These are expected benefits and have not been measured. Energy use has not been measured either.

**c. Manufacturability:** not applicable, because no hardware is produced or purchased. Card printing stays with the current process of the office.

**d. Health and safety:** the software has no direct physical risk. For ease of use, the graduate sees the current step, the reason for a rejection and the next action on one screen, and the submit button explains why it is disabled. A usability test with graduates and staff has not been done yet.

**e. Ethical and legal dimensions (identified in the form):** the system processes identity, contact and address data and photographs, so KVKK is the most important legal constraint. The design limits access by role and department, checks permissions on the server and again at download, and keeps personal data out of logs. The prototype uses fictional people and synthetic portraits with an MIT licence. Personal data is not sent to external AI services. The privacy notice, retention periods and consent for benefit messages must be confirmed by the university.

**f. Social and political dimensions:** graduates have different ages, live in different cities and may not remember old credentials. The interface is in Turkish, works in a browser and does not require a visit to the office for sign-in. Graduates without access to e-Devlet need the alternative route. Use of e-Devlet and OBS depends on public regulations and university policy.

**Constraints that appeared during the project:** institutional access and answers to the open questions did not arrive during the semester, and the fall term was too short for a complete application. We used synthetic data, separated the external services, limited CENG 407 to the design and a prototype, and divided the remaining work into phases.

---

## 7. Individual Team Member Contributions (PÇ8)

> Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).

### Emre Sarıca

**Role:** backend architecture and integration.

**Tasks:** responsible for the boundaries of the Django modules. Drafted the OBS data contract with import and sign-in rules, documented the development and test environment, and prepared the browser prototype and its setup instructions for the repository.

**Deliverables:** OBS data contract (draft v0.1), development and test environment document, prototype package with README, and contributions to the literature review and the project report.

### Mehmet Mert Abeş

**Role:** user interface and card workflow.

**Tasks:** responsible for the graduate and staff screens and for the model of card states, photo versions and returns. Added the project scope document to the repository, mapped the screens to user roles and expected results, and reviewed the usability of the prototype with sample records.

**Deliverables:** project scope v1.0, portal user guide with 19 screenshots, presentation workflow images, and contributions to the literature review and the project report.

### Abdullah Oytun Dertli

**Role:** requirements, access design and documentation.

**Tasks:** prepared the project plan and the Gantt chart, mapped the 18 stakeholder requests to requirements and scenarios, designed the sign-in and account recovery flows, documented role permissions, reviewed the acceptance scenarios T01–T16 against the prototype, and coordinated the assembly of the project report.

**Deliverables:** Wiki project plan and Gantt chart, requirements traceability matrix, sign-in, recovery and role permissions document, browser check results, acceptance scenario review, and contributions to the literature review and the project report.

### Mehmet Fatih Yılmaz

**Role:** data model and reporting.

**Tasks:** responsible for the graduate and degree data model, the repeatable synthetic dataset, the counting rules, the dashboard filters and the comparison of exports with dashboard results.

**Deliverables:** synthetic demo dataset, and contributions to the literature review and the project report. The ER diagram, the counting rules and the export comparison are in progress (issues #13, #15 and #16).

### Shared Work

All members reviewed the literature, agreed on the architecture and contributed to the acceptance scenarios for their own areas. The final report and the presentation are shared responsibilities of the team.
