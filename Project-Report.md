## Table of Contents

- [Abstract](#abstract)
- [1. Introduction & Problem Statement](#1-introduction--problem-statement)
  - [1.1. Background and Motivation](#11-background-and-motivation)
  - [1.2. Project Overview](#12-project-overview)
  - [1.3. Core System Approach](#13-core-system-approach)
  - [1.4. Project Objectives](#14-project-objectives)
  - [1.5. Problem Definition](#15-problem-definition)
  - [1.6. Key Design Challenges](#16-key-design-challenges)
    - [1.6.1. Balancing Easy Access and Security](#161-balancing-easy-access-and-security)
    - [1.6.2. Depending on Systems Outside the Team's Control](#162-depending-on-systems-outside-the-teams-control)
    - [1.6.3. Keeping Photo Versions and Decisions Consistent](#163-keeping-photo-versions-and-decisions-consistent)
    - [1.6.4. Producing Reports That Can Be Trusted](#164-producing-reports-that-can-be-trusted)
    - [1.6.5. Protecting Personal Data](#165-protecting-personal-data)
  - [1.7. Proposed Solution](#17-proposed-solution)
  - [1.8. Evaluation and Expected Outcome](#18-evaluation-and-expected-outcome)
  - [1.9. Organization of the Report](#19-organization-of-the-report)
- [2. Project Work Plan](#2-project-work-plan)
- [3. Literature & Technology Review](#3-literature--technology-review)
  - [3.1. Abstract](#31-abstract)
  - [3.2. Introduction](#32-introduction)
  - [3.3. Review Approach](#33-review-approach)
  - [3.4. Alumni Relations and Graduate Monitoring](#34-alumni-relations-and-graduate-monitoring)
    - [3.4.1. Alumni engagement and graduate monitoring](#341-alumni-engagement-and-graduate-monitoring)
    - [3.4.2. Existing alumni information systems](#342-existing-alumni-information-systems)
    - [3.4.3. CRM in higher education and evaluation models](#343-crm-in-higher-education-and-evaluation-models)
  - [3.5. Identity, Authentication and Access Control](#35-identity-authentication-and-access-control)
    - [3.5.1. Limits of the current login](#351-limits-of-the-current-login)
    - [3.5.2. Federated login and e-Devlet](#352-federated-login-and-e-devlet)
    - [3.5.3. Risks of knowledge-based recovery](#353-risks-of-knowledge-based-recovery)
    - [3.5.4. Role-based and attribute-based access](#354-role-based-and-attribute-based-access)
  - [3.6. Data Quality and Record Maintenance](#36-data-quality-and-record-maintenance)
  - [3.7. Process Automation and User Communication](#37-process-automation-and-user-communication)
    - [3.7.1. The card process and event-driven notifications](#371-the-card-process-and-event-driven-notifications)
    - [3.7.2. Preventing incomplete applications and encouraging uptake](#372-preventing-incomplete-applications-and-encouraging-uptake)
  - [3.8. Technology and Deployment Options](#38-technology-and-deployment-options)
    - [3.8.1. Integration and authentication options](#381-integration-and-authentication-options)
    - [3.8.2. Reporting and export](#382-reporting-and-export)
    - [3.8.3. Privacy, security and communication rules](#383-privacy-security-and-communication-rules)
  - [3.9. Comparison of Existing Approaches](#39-comparison-of-existing-approaches)
  - [3.10. Synthesis and Proposed Project Direction](#310-synthesis-and-proposed-project-direction)
  - [3.11. Evaluation and Limitations](#311-evaluation-and-limitations)
  - [3.12. Identified Gaps](#312-identified-gaps)
  - [3.13. Conclusion](#313-conclusion)
- [4. Product Vision & Scope](#4-product-vision--scope)
  - [4.1. Overview](#41-overview)
    - [4.1.1. Purpose](#411-purpose)
    - [4.1.2. Product Summary](#412-product-summary)
  - [4.2. Product Vision](#42-product-vision)
    - [4.2.1. Vision Statement](#421-vision-statement)
    - [4.2.2. Problem and Opportunity](#422-problem-and-opportunity)
    - [4.2.3. Value Proposition](#423-value-proposition)
    - [4.2.4. Contribution to the UN Sustainable Development Goals](#424-contribution-to-the-un-sustainable-development-goals)
  - [4.3. Target Users and Context](#43-target-users-and-context)
    - [4.3.1. Primary Users](#431-primary-users)
    - [4.3.2. Secondary Participants and Stakeholders](#432-secondary-participants-and-stakeholders)
    - [4.3.3. Usage Environment](#433-usage-environment)
  - [4.4. Main Features](#44-main-features)
    - [4.4.1. Sign-in and Account Recovery](#441-sign-in-and-account-recovery)
    - [4.4.2. Card Application and Status Tracking](#442-card-application-and-status-tracking)
    - [4.4.3. Photo Review and Work Queue](#443-photo-review-and-work-queue)
    - [4.4.4. Delivery, Returns and Reshipping](#444-delivery-returns-and-reshipping)
    - [4.4.5. Reporting and Export](#445-reporting-and-export)
    - [4.4.6. Bulk Operations and Alumni Services](#446-bulk-operations-and-alumni-services)
  - [4.5. User Stories](#45-user-stories)
  - [4.6. Scope Boundaries](#46-scope-boundaries)
    - [4.6.1. Development Scope and System Environment](#461-development-scope-and-system-environment)
    - [4.6.2. Release Phases](#462-release-phases)
    - [4.6.3. Prototype Boundaries](#463-prototype-boundaries)
    - [4.6.4. Scope Summary](#464-scope-summary)
  - [4.7. Use Case Model](#47-use-case-model)
  - [4.8. Conclusion](#48-conclusion)
- [5. System Architecture & Design Decisions](#5-system-architecture--design-decisions)
  - [5.1. Overview](#51-overview)
  - [5.2. High-Level Architecture](#52-high-level-architecture)
    - [5.2.1. Architecture Diagram](#521-architecture-diagram)
    - [5.2.2. Layers and Dependencies](#522-layers-and-dependencies)
  - [5.3. Module Design](#53-module-design)
    - [5.3.1. Identity, Access and Graduate Modules](#531-identity-access-and-graduate-modules)
    - [5.3.2. Card and Shipping Modules](#532-card-and-shipping-modules)
    - [5.3.3. Notification and Reporting Modules](#533-notification-and-reporting-modules)
  - [5.4. Data Model](#54-data-model)
    - [5.4.1. Entity Relationship Diagram](#541-entity-relationship-diagram)
    - [5.4.2. Data Ownership](#542-data-ownership)
    - [5.4.3. OBS Import Rules](#543-obs-import-rules)
  - [5.5. Key Flows](#55-key-flows)
    - [5.5.1. Graduate Sign-in](#551-graduate-sign-in)
    - [5.5.2. Phone Number Recovery](#552-phone-number-recovery)
    - [5.5.3. Card Application States](#553-card-application-states)
    - [5.5.4. Report and Export](#554-report-and-export)
  - [5.6. Access Control and Counting Rules](#56-access-control-and-counting-rules)
    - [5.6.1. Role and Department Limits](#561-role-and-department-limits)
    - [5.6.2. Counting Rules](#562-counting-rules)
  - [5.7. Deployment and Runtime Environment](#57-deployment-and-runtime-environment)
  - [5.8. Design Decisions](#58-design-decisions)
  - [5.9. Prototype and Verification Results](#59-prototype-and-verification-results)
    - [5.9.1. Prototype](#591-prototype)
    - [5.9.2. Browser Checks](#592-browser-checks)
    - [5.9.3. Acceptance Scenarios](#593-acceptance-scenarios)
  - [5.10. Risks and Open Points](#510-risks-and-open-points)
  - [5.11. Conclusion](#511-conclusion)
- [6. Conclusion & Discussion](#6-conclusion--discussion)
- [7. References](#7-references)
- [Appendix A: Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)

## Abstract

This report presents the analysis and design of the Alumni Information and Management System (Mezun Bilgi Sistemi), a web application for the graduates and the Alumni Office of Çankaya University. Today, alumni services run inside the Student Information System (OBS). Graduates who have forgotten their student number or changed their phone number cannot sign in, staff follow alumni card applications by hand, and reports cannot be limited to a chosen date range.

The proposed solution is a separate web module with its own database. OBS remains the source of academic records. Graduates sign in through a verified identity instead of old university credentials, each card application moves through explicit states with versioned photos, and the same filters and access rules apply to a report on the screen and in the exported file.

The report covers the problem statement, the work plan, the literature and technology review, the product vision and scope, and the system architecture. The CENG 407 result is a documented design, 16 acceptance scenarios and an interactive browser prototype that uses fictional records. The prototype demonstrates the main card workflow. It has no backend, so database persistence, server-side authorization, live OBS access, e-Devlet sign-in and email delivery have not been tested. These parts belong to the implementation stage in CENG 408.

**Status of this report.** The report describes the project as of 26 December 2026. The team will continue to improve the prototype until the presentation on 28 December 2026. Screens, record counts and scenario results may therefore differ from the ones shown here. The data model and the counting rules are proposals, and their detailed documents are still in progress. The selected technologies and methods may also be refined in CENG 408, as stated in the Project Proposal Form.

## 1. Introduction & Problem Statement

### 1.1. Background and Motivation

Universities stay in contact with their graduates for mentoring, employer relations, events and quality assurance. This contact depends on two conditions: the university must hold current contact data, and graduates must be able to reach the online services years after they leave [2], [3].

At Çankaya University, alumni services are provided by a module inside OBS. The module has no database of its own and was not designed for people who no longer have an active student account. The Alumni Office therefore solves many access problems by hand, combines yearly reports manually and searches several screens to follow alumni card applications.

The project started from a requirements guide written for this system and a meeting with the Alumni Office. The meeting produced 18 requests. The office described reporting and analysis as the most important part.

### 1.2. Project Overview

The project designs a web application with two connected parts. The **graduate portal** lets graduates sign in, update their contact details, apply for an alumni card, replace a rejected photo, choose a delivery method and follow the status of the application. The **staff panel** gives the Alumni Office a work queue, a photo review screen, print and shipping records, bulk operations, reports and exports.

The project follows the CENG 407–408 Project Proposal Form, which defines it as an industry-style project. Both parts share one code base and one database. Academic data comes from OBS through a separate adapter, and the portal never writes academic changes back.

### 1.3. Core System Approach

The design follows four principles:

1. **Verified identity before access.** Personal facts such as a birth date can locate a record, but they do not prove who the user is. A session opens only after the identity is verified and OBS confirms the graduate status.
2. **One explicit state for every application.** A card application always has one current state. Each transition has a responsible role, a date and a defined notification.
3. **A decision belongs to a photo version.** When a graduate replaces a rejected photo, the system stores a new version. Approval of an old version can never release a new one for printing.
4. **One rule for screens and files.** Authorized rows are selected first. The screen, the totals and the exported file are then produced from the same rows.

### 1.4. Project Objectives

The main objective is to design, implement and test a web application that lets graduates return to the system without old credentials and lets the Alumni Office manage cards and reports in one place. The specific objectives are:

- **O1.** Let an eligible graduate sign in without a student number, an old password or access to an old phone.
- **O2.** Show graduates the current state of their card application and the reason for each decision.
- **O3.** Replace repeated approvals and manual searches with a single decision and one work queue.
- **O4.** Produce reports for any date range, faculty and department, with matching totals on the screen and in the exported file.
- **O5.** Keep card, photo, shipping and notification records in a database that belongs to the alumni system.
- **O6.** Protect personal data with role and department limits that are checked on the server.

### 1.5. Problem Definition

The 18 requests can be grouped into three connected problems.

**Access.** The current sign-in needs a student number, a national identity number and an SMS code sent to the phone number on record. It fails for the graduates who most need to update their data, because an outdated phone number cannot receive the code.

**Card process.** Applicants cannot see the status of their application or the reason for a rejection. Staff approve the same application twice, cannot tell which rejected graduates have uploaded a new photo, and have no record of returned cards. In one case reported by the office, a bulk download for 70 approved graduates returned only 50 photos.

**Reporting.** Data can be exported for all time, but not for a selected period. Multi-year reports are combined by hand, and the numbers of local and non-local shipments are not visible.

These problems affect one another. Reports are only as good as the contact and card data behind them, and that data stays current only if graduates can sign in.

### 1.6. Key Design Challenges

#### 1.6.1. Balancing Easy Access and Security

A simpler sign-in must not become an easier way to take over an account. Fixed personal data can be known by other people, and a code sent to a new phone proves only control of that phone. The recovery flow has to separate finding a record from proving ownership.

#### 1.6.2. Depending on Systems Outside the Team's Control

Live OBS access and e-Devlet integration need university authorization. The design must allow development and testing without them, and it must behave safely when OBS is unavailable.

#### 1.6.3. Keeping Photo Versions and Decisions Consistent

A graduate may upload a new photo while staff are looking at the old one. The system has to reject a decision on an outdated version, create exactly one review task for each upload and keep the full history.

#### 1.6.4. Producing Reports That Can Be Trusted

A graduate with two degrees is one person but two graduation records. Card reports use the application date, while shipping reports use the dispatch date. Every number therefore needs a stated counting unit, date field and access scope.

#### 1.6.5. Protecting Personal Data

The system processes identity, contact and address data and photographs. Wider reporting increases the risk of exposure. Access must follow the role and the assigned department, both on the screen and in every downloaded file [35].

### 1.7. Proposed Solution

The project proposes a separate Django web module with its own PostgreSQL database. It reads academic records from OBS through an adapter and keeps card applications, photo versions, decisions, shipments, returns and notifications in its own tables.

Graduates sign in through e-Devlet. A guarded lookup with an email link serves graduates who cannot use it. In both cases the system checks the current graduate status before opening a session. During development, a test identity provider and a local OBS adapter replace the live services.

For staff, one review screen shows the old and new photo versions, and a single decision moves the application to the print queue. A work queue lists every open task with its count. Reports, dashboard totals and exports use the same filter and authorization step.

### 1.8. Evaluation and Expected Outcome

The system will be evaluated against 16 acceptance scenarios (T01–T16) defined in the project scope. They cover sign-in, recovery, photo review, notifications, imports, returns, bulk photo download, reports and access limits. All tests use synthetic records, a test mailbox and a test identity provider.

The Project Proposal Form sets measurable targets for some of them. An Excel import is tested with 100 rows, including invalid ones. A photo package for 70 approved applications must contain 70 photos and a manifest. After one file is removed, it must contain 69 photos and a report that names the missing record. Dashboard counts must match the exports, and each status change must produce one notification. Test results are used to improve the implementation, and the affected scenarios are run again with the same criteria.

In CENG 407, selected interactions were checked in the browser prototype. Section 5.9 lists the results and states what they do not prove. In CENG 408, the full scenarios will be run on the implemented system.

The expected outcome of the project is a working web application in which a graduate and a staff member can follow the same card application from start to finish and an authorized user can export a report for a selected period. The report does not claim that the new system already reduces workload or increases participation. These effects can only be measured in a pilot with the Alumni Office.

### 1.9. Organization of the Report

Section 2 presents the project work plan. Section 3 reviews the literature and the related technologies. Section 4 defines the product vision, users, main features, user stories and scope. Section 5 explains the architecture, data model, key flows, design decisions and prototype results. Section 6 concludes the report and discusses the next steps, and Section 7 lists the references. Appendix A contains the mandatory supplement form.

## 2. Project Work Plan

The work plan covers 14 project weeks, from 28 September to 28 December 2026. It has 36 tasks in six work packages. Figure 1 shows the schedule, and Table 1 lists the work packages.

![Gantt chart with 36 tasks in six work packages between 28 September and 28 December 2026](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-gantt.png)

*Figure 1. Gantt chart of the project work plan.*

| Work package | Dates | Tasks | Expected outcome |
| --- | --- | --- | --- |
| WP01 Discovery | 28 September – 23 October | F01–F04 | The problem, users and constraints are defined |
| WP02 Literature review | 26 October – 15 November | F05–F08 | Existing portals and technical options are compared |
| WP03 Workflow demo | 16–29 November | F09–F13 | An interactive prototype is built and reviewed with synthetic data |
| WP04 Requirements | 30 November – 13 December | F14–F20 | The 18 requests are mapped to requirements and acceptance criteria |
| WP05 Architecture | 7–21 December | F21–F27 | Service boundaries, data ownership and the test environment are specified |
| WP06 Design, report and presentation | 14–28 December | F28–F36 | The report is prepared and the prototype is presented |

*Table 1. Work packages of the fall semester.*

The first seven weeks focus on the problem and the literature. The prototype comes before the detailed requirements, so the workflows could be discussed on real screens. Requirements and architecture overlap in week 11 because access rules and OBS constraints affect both. The last two weeks are used for design, the report, rehearsal and the presentation. The plan reserves 26 and 27 December for selecting the demonstration features, checking the prototype and rehearsing, so the prototype can still change after this report.

| Date | Milestone | Evidence |
| --- | --- | --- |
| 15 November 2026 | Literature review | Comparison of alumni systems and technology choices |
| 29 November 2026 | Scope draft | Project scope v1.0 and stakeholder request mapping |
| 13 December 2026 | Planning review | Work packages, team assignments and Gantt chart |
| 21 December 2026 | Technical design | Data model, service boundaries and test environment |
| 25 December 2026 | Report | Project report and Appendix A |
| 28 December 2026 | Presentation | Slides and prototype demonstration |

*Table 2. Milestones of the work plan.*

One planned item was completed only as a design. The Docker Compose environment of task F27 is specified in Section 5.7, but the repository does not yet contain a Compose file or a Django application. This work moves to the beginning of CENG 408.

## 3. Literature & Technology Review

### 3.1. Abstract

This section reviews the literature and technology relevant to a CENG 407 graduation project that will improve Çankaya University's Alumni Information System (Mezun Bilgi Sistemi). The current system runs inside the Student Information System (OBS) and authenticates graduates with their student number, national identity number and an SMS code sent to the phone number on record. This excludes graduates who forgot their student number or changed their phone number, forces staff to update records by hand, limits reporting to one graduation year at a time, and leaves the alumni card process largely manual. The review covers alumni engagement, existing alumni systems, e-Devlet authentication, account recovery, access control, data quality, workflow automation, reporting and Turkish data protection rules, and compares the card procedures of three Turkish universities. It supports e-Devlet as the primary login, treats fixed personal data as a way to locate a record rather than as proof of identity, and supports an explicit card process in which each review decision belongs to a specific photo version. The expected contribution is an evaluated redesign for one institution, not a new technique.

**Keywords:** alumni information system; graduate tracking; e-Devlet; account recovery; access control; data quality; workflow automation; KVKK; Çankaya University.

### 3.2. Introduction

Universities increasingly treat graduates as long-term stakeholders who support the institution through mentoring, employer contacts and recruitment, and whose career outcomes are evidence of programme quality. All of this depends on the institution holding accurate contact data and on graduates being able to reach its online services years after they leave.

The project starts from a requirements document written by Çankaya University's alumni office, used here as project context rather than as evidence. On the access side, graduates who forgot their student number or changed their phone number cannot pass SMS verification; the university's public card notice directs graduates who have forgotten their student number to Student Affairs [1]. Staff therefore update these records manually, and statistics can only be extracted year by year. The office asks for e-Devlet integration, flexible login parameters, self-service contact updates, cross-year Excel/CSV reporting, preserved department-level access, and a strict rule that only users whose OBS status is "Mezun" (graduated) may log in. On the card side, it asks for staff alerts when a rejected photo is re-uploaded, a clearer photo requirement, status e-mails, a benefits e-mail for graduates who decline the card, same-city/other-city address classification, and bulk downloads by date range.

Some requests interact: a more accessible login can be less secure, and wider reporting exposes more personal data. The guiding questions are:

- Why do universities need reliable alumni data, and what do existing alumni systems show about maintaining it?
- How can returning graduates be identified securely when the contact data on record is out of date?
- How should access to alumni data be divided between the alumni office and departments?
- How can records be kept current, and what delays a card after a rejected photo is replaced?
- Which technical options and legal constraints apply to an implementation integrated with OBS in Turkey?

### 3.3. Review Approach

This is a focused narrative literature and technology review, with source discovery and verification carried out on 15 November 2026. It combines peer-reviewed research in information systems, security, human-computer interaction and higher education management with technical standards, Turkish legislation, official university pages and product pages. Representative English and Turkish queries included "alumni information system," "mezun bilgi sistemi e-Devlet," "mezun kartı," "personal knowledge questions account recovery" and "YÖKAK mezun izleme." Bibliographic details and DOIs were checked against Crossref and publisher pages, and Turkish regulations against their official text where available.

The review does not report an exhaustive database search, a PRISMA process or a meta-analysis. University and product pages describe procedures and advertised capabilities, not staff software or verified performance.

### 3.4. Alumni Relations and Graduate Monitoring

#### 3.4.1. Alumni engagement and graduate monitoring

Mael and Ashforth found that alumni identification with their institution predicted willingness to donate, recommend the institution and take part in its activities [2]. Maintaining engagement requires regular, targeted contact and therefore current contact data filtered by faculty, department and graduation year. Alumni surveys depend on the same data, because outdated contact details lower response rates and bias results [3]. In Turkey, sub-criterion B.6.2 of the 2020 YÖKAK guide, "Mezun izleme sistemi" (graduate monitoring system), describes at its highest maturity level employment information collected systematically and used in institutional strategy [4]. A working alumni system is therefore evidence Çankaya can present in external evaluation; criterion codes may change between guide versions.

#### 3.4.2. Existing alumni information systems

Kılınç and Teke describe MEBİS, a web-based graduate information system at Manisa Celal Bayar University, and use visualisation to analyse records of about 130,000 graduates [5]. It is the closest Turkish precedent for cross-year reporting, but a record count says nothing about how many graduates can still sign in or be contacted. Mijić and Janković deployed an alumni portal at the University of East Sarajevo and evaluated it after real operation through usage data and an online survey [6]. Because they defined a target group, they could measure uptake: 195 of 311 graduates (62.7%) registered, while the historical database held 3,808 records.

A large register and actual participation are therefore different measures. A Çankaya department dashboard needs an explicit denominator: graduates with a verified e-mail address divided by all OBS-confirmed graduates in the selected department and period, not by portal users, which would hide exactly the graduates the office cannot reach.

#### 3.4.3. CRM in higher education and evaluation models

Seeman and O'Hara apply customer relationship management to higher education and argue that it should cover the whole student life cycle, from prospective student to alumnus, integrated with the core student information system [7]. This supports keeping OBS as the source of truth and treating the change of status to "Mezun" as the event that creates the alumni record. For evaluation, the DeLone and McLean model measures information quality, system quality, service quality, use, user satisfaction and net benefits [8]. Login failures and missing notifications are system and service quality problems, outdated data is an information quality problem, and manual staff work is a lack of net benefits.

### 3.5. Identity, Authentication and Access Control

#### 3.5.1. Limits of the current login

The NIST Digital Identity Guidelines separate identity proofing, which establishes once who a person is, from authentication, which confirms at each login that the user is the enrolled person [9]. The university already proofed each graduate's identity at enrolment, so the remaining problem is to link a returning graduate securely to that record and give them a reliable way to log in again.

The current login fails at both. The student number was never designed as a secret and is easily forgotten, and Çankaya's own card notice sends graduates who have lost it to Student Affairs [1]. NIST classifies SMS one-time passwords as a "restricted" authenticator because of SIM swapping and interception [9], and carrier authentication for SIM swaps has been shown to be weak in practice [10]. Above all, if the stored phone number is outdated the code reaches the wrong person or nobody, so the login fails precisely for the graduates who most need to update their data.

#### 3.5.2. Federated login and e-Devlet

Federated identity lets a trusted provider authenticate users for other services, which receive a signed statement of identity and never handle the user's credentials. Carter and Bélanger found that trust and ease of use drive citizens' use of e-government services [11]. Turkey's e-Devlet Kapısı verifies identity through e-Devlet passwords, e-signatures, mobile signatures, the electronic identity card and internet banking [12]. The 2016 e-government regulation requires a data-sharing protocol for each integration and requires public institutions to verify identity for their e-services through the e-Devlet Kapısı [13]; because Çankaya is a foundation university, how this applies must be confirmed with its IT and legal offices.

Atatürk University has graduates register once with their e-Devlet password and then set a local username and password [14], and YÖK's "Mezun Belgesi Sorgulama" service shows graduation records on e-Devlet [15]. A national graduation record does not show Çankaya's local clearance status, however, and e-Devlet establishes only who is present. The portal must still match the verified person to the correct OBS record and admit them only when the status is "Mezun"; a pending clearance or an ambiguous match must remain pending.

#### 3.5.3. Risks of knowledge-based recovery

The requirements also propose logging in with fixed data (identity number, date of birth, graduation year) and a recovery form that checks data such as father's name. Answers to personal questions are often guessable or publicly discoverable [16]. Bonneau et al. analysed one month of recovery claims at Google: SMS recovery succeeded in 80.9% of attempts and e-mail recovery in 74.6%, while the best-performing secret-question group answered correctly in only 60.8%, and many answers were predictable [17]. In Turkey the risk is concrete, because a file reported to contain identity numbers, parents' names and birth details of about 50 million citizens was published online in 2016 [18].

Fixed data can therefore locate a candidate OBS record but cannot prove identity, and a code sent to a newly supplied phone proves only that the requester controls that phone. NIST describes recovery through previously established channels or repeated identity proofing [9]. A graduate with a verified alternate e-mail address could recover through it; one who has lost every channel should pass e-Devlet or an in-person check before a replacement phone is bound. Any remaining fallback should be rate-limited, notify the previous contact address and send uncertain cases to staff review, a trade-off to agree with the alumni office.

#### 3.5.4. Role-based and attribute-based access

Role-based access control (RBAC) assigns permissions to roles rather than individuals [19]. The existing roles (alumni office, department head, alumni coordinator) map directly onto it, and the office's wish to report without other units means giving its role reporting permissions. RBAC alone cannot express "a coordinator sees only their own department": two coordinators can hold the same export permission while being responsible for different graduates. Attribute-based access control evaluates attributes such as department against policies [20], so roles decide which functions a user can use and attributes decide which records they see, on screens and in downloads alike. The "Mezun" rule is also an attribute policy, checked on the server at every login against current OBS data, with access and exports logged.

### 3.6. Data Quality and Record Maintenance

Wang and Strong's framework distinguishes intrinsic, contextual, representational and accessibility dimensions of data quality [21]. The alumni system's problems are timeliness (contact data decays after graduation), completeness (missing phone numbers) and accessibility (data cannot be extracted in the required form). A mandatory first-login update and a yearly confirmation reminder fix the process that creates the data, and recording when each field was last confirmed shows how current it is.

The self-service form must decide whether entered data matches an OBS record, which is a record linkage problem. Fellegi and Sunter's theory classifies pairs as matches, non-matches or possible matches needing clerical review [22], and Christen describes name standardisation [23], relevant to Turkish characters such as ı/i and ş/s. Exact matching on the identity number, with a staff queue for possible matches, is safer than automatic acceptance or rejection.

Shipping lists are split into same-city and other-city addresses by hand. Turkey's National Address Database (UAVT), established under Law No. 5490, structures addresses by province, district, neighbourhood and street [24]. Structured province and district fields make the same-city/other-city column a comparison with Ankara; legacy addresses can be matched against the 81 province names, with unmatched cases flagged for review. Delivery method is a separate question: an Ankara graduate who collects the card at the office belongs in the print batch but needs no shipping label.

### 3.7. Process Automation and User Communication

#### 3.7.1. The card process and event-driven notifications

The card process has clear states and transitions. Business process management analysis typically reveals waste in waiting, manual hand-offs and repeated checking [25], which is what the alumni office describes: after a graduate replaces a rejected photo, the new upload waits until staff find it in a manual search. Van der Aalst et al. catalogue recurring ways of sequencing activities and choosing between alternative paths [26]. Applied here, a single "photo uploaded" flag cannot tell staff whether they have already examined a file, because the review decision belongs to a specific photo version. Recording a replacement as a new version awaiting review opens exactly one review task, and approval of an earlier version can never release a later one for printing.

With the states modelled explicitly (Table 3), each transition can be published as an event that separate handlers turn into an e-mail, a staff alert and an audit record, following the publish/subscribe pattern [27]. A queue with retries [28] keeps the interface responsive when the mail server is unavailable without changing the card's stage, and status messages apply Nielsen's visibility of system status [29] to a process lasting weeks.

| State | Entered when | Automatic action |
| --- | --- | --- |
| Draft | Graduate starts an application | Submit disabled until a valid photo is uploaded, with an explanation |
| Submitted | Photo uploaded and application confirmed | "Application received" e-mail; review task for this photo version |
| Photo rejected | Staff rejects the photo version with a reason | E-mail with the reason and a link to upload a new photo |
| Photo re-uploaded | Graduate uploads a replacement | New version pending review; one staff alert and one task, even if the upload is retried |
| Approved / Printed | Staff approves that version; batch marked printed | Status e-mails; approved version added to the print batch |
| Shipped or ready | Shipping list exported, or card ready at the office | "Card shipped" or "ready for pickup" e-mail; same-city/other-city column from province field |
| Declined | Graduate answers "No" to the card | One benefits e-mail, subject to consent rules (Section 3.8.3) |

*Table 3. Proposed states of an alumni card application and their automatic actions.*

*Note: The states are derived from the requirements document and should be confirmed with the alumni office.*

#### 3.7.2. Preventing incomplete applications and encouraging uptake

Error prevention [29] and forcing functions, which block progress until a required step is done [30], support disabling the submit button until a photo is uploaded, with the same rule enforced on the server. The interface should explain why the button is disabled, show photo requirements before upload and check format and size automatically. Fatih Sultan Mehmet Vakıf University's request form marks the photo as required and states recency, background and face-position criteria [31], and Mimar Sinan Fine Arts University staff can return an unsuitable photo and request a replacement [32]. Graduates who decline the card can receive one message with concrete benefits, a link back to the application and an opt-out; no reviewed source estimates how many such a message persuades.

### 3.8. Technology and Deployment Options

The final technology choices should follow the university IT department's platform and security policies, which this review has not inspected. The options below are presented with their trade-offs.

#### 3.8.1. Integration and authentication options

The alumni system must read status, department and identity data from OBS without creating a diverging copy of master data. An interface owned by OBS is generally preferable to direct access to its tables [7], [28]; Table 4 and Table 5 summarise the integration and login options. E-mail is not accepted by NIST as an out-of-band authenticator [9], so it can notify graduates of account changes but not replace a verified login. Until the IT office confirms the access method, matching identifier, status values and permitted fields, the prototype can test the OBS boundary with synthetic cases: a confirmed graduate, a pending clearance and an unmatched identity. An unavailable OBS service must leave eligibility unconfirmed.

| Option | Basis for consideration | Main issue to evaluate | Project direction |
| --- | --- | --- | --- |
| Module inside OBS (current) | Shares OBS login and data directly | OBS release cycle; reporting load competes with student operations | Keep OBS as the source of truth |
| Separate application using an OBS interface (API) | Clear boundary; alumni features change independently | OBS must expose the data; handling OBS downtime | Preferred if the IT department approves an interface |
| Periodic copy of graduate data (ETL) | Simple; suits reporting | Status changes arrive late | For the reporting store only, not the eligibility check |

*Table 4. Options for integrating the alumni system with OBS.*

| Option | Strength | Weakness | Project direction |
| --- | --- | --- | --- |
| Student no. + identity no. + SMS (current) | Already implemented | Forgotten numbers; outdated phones; SMS is restricted [9], [10] | Retire as the main path |
| e-Devlet login [12], [13] | High-assurance identity; no dependence on stored contacts | Requires protocol and integration; not usable without Turkish ID | Primary path for first login |
| Local username/password after e-Devlet registration [14] | Fast routine logins | Password reset needed | Optional, as at Atatürk University |
| Fixed personal data | Easy for users | Not secret; exposed in the 2016 leak [17], [18] | Record lookup and guarded fallback only |

*Table 5. Authentication options for returning graduates.*

#### 3.8.2. Reporting and export

Transaction processing systems are optimised for many small updates, while analytical processing summarises data along several dimensions [33]. Dimensional modelling, in which facts such as graduations or card applications are analysed by faculty, department, year and province [34], lets flexible filters replace year-by-year extraction, and a reporting copy avoids slowing OBS. Each report should name its unit, date field and filters: a graduate with two degrees counts twice in programme-completion totals but once in a count of people. Reconciling exports against an agreed OBS extract separates real cohort differences from counting errors, and access follows the department scoping in Section 3.5.4.

#### 3.8.3. Privacy, security and communication rules

The Personal Data Protection Law No. 6698 (KVKK) requires lawful, accurate, purpose-limited and proportionate processing, informing data subjects, and appropriate security measures [35]. In practice this means an information notice at first login, a minimal recovery form, and exports limited to authorised roles and necessary fields: a department receives aggregate counts without addresses, while dispatch staff receive only the addresses of approved shipments. A benefits e-mail mentioning partner discounts may count as commercial communication under Law No. 6563 [36], so consent and opt-out handling should be confirmed with the legal office. The OWASP Application Security Verification Standard [37] provides verifiable requirements for authentication, access control and logging that can serve as acceptance criteria.

### 3.9. Comparison of Existing Approaches

Table 6 compares the current system with other alumni systems and with the published card procedures of three Turkish universities. University pages document what applicants see; they give little evidence about staff software, review speed or the effect of automation on workload.

| System | Capability in the reviewed source | Relevance for Çankaya | Not established or still required |
| --- | --- | --- | --- |
| Current Çankaya system in OBS | Login with student no., identity no. and SMS; photo approval; "printed" e-mail | Starting point | e-Devlet login, notifications, cross-year reports, address classification |
| YÖK "Mezun Belgesi Sorgulama" [15] | Graduates view graduation data from the national system | Graduation data is reachable via e-Devlet | Local OBS clearance status; contact data |
| Atatürk University [14] | First registration via e-Devlet, then local username and password | Precedent for the proposed login | Card workflow and reporting not described |
| MEBİS, Manisa Celal Bayar University [5] | Visual analysis of about 130,000 graduate records | Precedent for cross-year reporting | Reachability of graduates; card process |
| East Sarajevo alumni portal [6] | Self-maintained profiles; 62.7% registration in a defined target group | Shows how to measure participation | Turkish identity integration |
| Mimar Sinan Fine Arts University [32] | Graduation checked before access; unsuitable photos returned; e-mails at approval, printing and readiness | Closest precedent for photo correction | Staff alert when the replacement arrives |
| Fatih Sultan Mehmet Vakıf University [31] | Photo required with stated criteria; office pickup or cargo delivery | Precedent for required photo and delivery choice | Status messages after submission |
| Marmara University [38] | Identity-number verification; monthly printing; in-person collection | Precedent for batch printing | Individual status messages |
| Graduway / Gravyty [39] | Online community: networking, mentoring, events, giving (vendor) | Feature scope of commercial platforms | e-Devlet, OBS integration and KVKK hosting unconfirmed |

*Table 6. Existing systems and card procedures compared with Çankaya's needs.*

Commercial platforms mainly target engagement and fundraising, whereas Çankaya's problems concern identity, data maintenance and an internal card workflow tied to OBS. Mimar Sinan shows how a graduate is asked for a new photo; Çankaya's specific gap is the delay after the graduate acts, when staff may miss the new upload.

### 3.10. Synthesis and Proposed Project Direction

The literature points to three connected problems: graduates cannot reliably prove who they are; once inside, their data and applications are not managed in a way that keeps records current and users informed; and the alumni office cannot extract what it needs without other units. Solving one does not solve the others. The intended contribution is an evaluated redesign that integrates e-Devlet-based identity proofing with an OBS eligibility check, attribute-scoped roles, data capture at the point of interaction, a versioned card process with event-driven notifications, and dimensional reporting with explicit denominators (Figure 2). Table 7 maps each requirement to the literature, and Table 8 sets out the scope.

![Planned workflow from sign-in and eligibility check to card review, printing, shipping and notifications](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-workflow.png)

*Figure 2. Intended workflow of the improved alumni system (target design, not current implementation). The dashed fallback is only for graduates who cannot use e-Devlet. Photo review applies to a specific uploaded version, and cards collected at the office skip the shipping list.*

| Requirement | Key sources | Implication for the design |
| --- | --- | --- |
| e-Devlet integration | [11], [13], [14], [15] | Primary login; match to OBS; plan for graduates without Turkish ID |
| Login and recovery with fixed personal data | [16], [17], [18], [9] | Locate the record only; prior channel or re-proofing; guarded fallback |
| Self-service contact update | [21], [22], [23] | Exact ID match; staff queue for possible matches |
| Only "Mezun" may log in; department access | [19], [20] | Server-side policies against current OBS data; audit logs |
| Cross-year reports and exports | [5], [6], [34], [35] | Explicit denominator and counting unit; logged, role-limited exports |
| Photo alerts and status e-mails | [26], [27], [28], [32] | Versioned photo review; one task per upload; states drive e-mails |
| Photo required before submission | [29], [30], [31] | Disabled submit with explanation; server-side check |
| Benefits e-mail for decliners | [38], [36] | Specific message, separate from transactional mail, opt-out |
| Same-city / other-city; date-range downloads | [24], [34] | Structured province field; pickup vs post; ranges across New Year |

*Table 7. Requirements, supporting literature and design implications.*

| Component | Current situation (alumni office) | Intended development |
| --- | --- | --- |
| Login | Student no., identity no. and SMS | e-Devlet login, OBS eligibility check, guarded fallback (semester 1) |
| Contact data | Updated by staff; often outdated | First-login update, self-service form, yearly confirmation (semester 1) |
| Access control | Department-level roles | Same roles enforced server-side; alumni office reporting role (semester 1) |
| Card application | Photo can be skipped in the interface | Explicit states; versioned photo review; submit disabled until photo uploaded (semester 1) |
| Notifications | Only a "printed" e-mail | E-mails and staff alerts for every state (semester 2) |
| Reporting and shipping | Year-by-year data; addresses split by hand | Filtered exports; automatic same-city column; pickup vs post (semester 2) |

*Table 8. Current situation and two-semester scope.*

The semester split in Table 8 records the plan of 15 November. The scope document later moved reporting and status emails to the first implementation phase. Section 4.6.2 gives the current plan.

Live integration with the production e-Devlet gateway and OBS depends on approvals outside the team's control, so development may need a test identity provider and synthetic OBS records.

### 3.11. Evaluation and Limitations

Technical tests derived from this review: a non-"Mezun" user or pending clearance is refused even after identity verification; an impostor who knows a graduate's birth date and graduation year cannot bind a new phone; a coordinator cannot export another department's graduates by changing a request; the fallback locks after repeated failures; a repeated photo upload creates one review task, and approving an older version cannot print its replacement; and every state change produces exactly one e-mail and log entry even when the mail server is briefly down. A dataset with two departments, a two-degree graduate and a pending clearance checks that multi-year exports reconcile with OBS.

With the alumni office, outcomes should be compared against the current procedure: recovery success for a forgotten student number and a lost phone, recorded separately; the share of records confirmed in the last year; median time from photo upload to review and staff searches per review; time to produce a standard report; and remaining manual registrations [8]. The System Usability Scale [40] can measure usability for graduates and staff separately.

The main limitations are approvals for e-Devlet and OBS integration, the accessibility-security trade-off in the fallback, inconsistent legacy addresses and open legal questions. Few evaluated Turkish alumni systems were found, so a measured case study at Çankaya would itself be a contribution.

### 3.12. Identified Gaps

Three gaps can be seen in the reviewed sources.

First, the reviewed Turkish examples solve parts of the problem separately. Atatürk University describes registration through e-Devlet [14], MEBİS describes reporting on a large graduate database [5], and Mimar Sinan Fine Arts University describes photo correction [32]. None of the reviewed sources describes all three in one system.

Second, the public card procedures explain what an applicant should do after a rejection. They do not explain how staff learn that a corrected photo has arrived. This is the delay reported by the Alumni Office.

Third, published record counts do not show how many graduates can still be reached. A report needs a stated counting unit and denominator before its numbers can be compared.

These gaps are limited to the sources reviewed here. They do not show that such systems do not exist elsewhere.

### 3.13. Conclusion

The literature supports the alumni office's direction. Engagement and quality assurance depend on current graduate data, best maintained by graduates themselves; e-Devlet offers a Turkish-precedented answer to the login problem, provided the verified person is matched to OBS and admitted only with "Mezun" status; and workflow and access control research provide patterns for the card process and scoped reporting. Three cautions follow: fixed personal data locates a record but does not prove identity; reports need an explicit denominator and counting unit; and wider reporting and e-mail increase obligations under KVKK and Law No. 6563. The project should be judged by measured improvements in access, data currency, photo review delay and staff workload rather than by feature count.

## 4. Product Vision & Scope

### 4.1. Overview

#### 4.1.1. Purpose

This section defines what the product should achieve, who will use it, which features it contains and where its boundaries are. It is based on the project scope document v1.0 of 29 November 2026 and the requirements traceability matrix. The scope document is a draft that still needs the approval of the Alumni Office.

#### 4.1.2. Product Summary

The product is a web application with a graduate portal and a staff panel. It brings account recovery, alumni card tracking and multi-year reporting into one place. The scope contains 31 requirements in five groups: access and identity (G), graduate portal (M), card operations (A and K), reporting (R) and data infrastructure (D). Of these, 23 have high, 7 have medium and 1 has low priority.

### 4.2. Product Vision

#### 4.2.1. Vision Statement

The vision is an alumni system that graduates can return to at any time without old university credentials, and that gives the Alumni Office reliable, current and authorized data without manual consolidation.

#### 4.2.2. Problem and Opportunity

The current module depends on OBS for its data and on old contact details for sign-in. A separate module can change alumni features without changing OBS. It can also record information that has no place today, such as photo versions, rejection reasons, returns and reshipping decisions. Once these events are recorded, reports become a query instead of a manual task.

#### 4.2.3. Value Proposition

For graduates, the product removes the need to contact the office in order to sign in or learn the status of a card. For staff, it replaces searches and repeated approvals with a work queue and one decision. For managers and department coordinators, it provides date-based reports that match the exported files and stay within their authorization.

#### 4.2.4. Contribution to the UN Sustainable Development Goals

Table 9 links the project to the four goals selected in the Project Proposal Form [49]. The benefits are expectations. They have not been measured.

| Goal | Related project objective | Indicator that can be observed in a pilot |
| --- | --- | --- |
| SDG 4, Quality Education | O4: departments can compare graduating cohorts and plan follow-up with alumni | Number of departments that use a multi-year cohort report |
| SDG 8, Decent Work and Economic Growth | O1 and O5: verified contact details help the university reach graduates with career opportunities through its existing newsletter | Share of graduates with a verified email address |
| SDG 9, Industry, Innovation and Infrastructure | O5: a separate service layer exchanges records with OBS | Share of OBS import batches completed without manual correction |
| SDG 16, Peace, Justice and Strong Institutions | O2, O4 and O6: recorded decisions, visible rejection reasons and authorized reports | Share of decisions shown with a reason; reports whose screen and file totals match |

*Table 9. Relation of the project to the Sustainable Development Goals.*

### 4.3. Target Users and Context

#### 4.3.1. Primary Users

Table 10 lists the users of the system and the limits of their access.

| Role | Main activities | Access limit |
| --- | --- | --- |
| Graduate | Signs in, updates contact details, applies for a card, uploads photos, follows the status, chooses delivery | Own records only |
| Alumni Office manager | Uses reports and the dashboard, imports records, assigns roles, manages partners and the newsletter link | Faculties for which the office is authorized |
| Card and shipping staff | Reviews photos, records printing, shipping and returns, downloads approved photos | Assigned work |
| Department head or coordinator | Views graduate data and reports of the department | Currently assigned departments |

*Table 10. User roles and access limits.*

#### 4.3.2. Secondary Participants and Stakeholders

The Alumni Office is the requesting unit and approves the scope. The university's IT department controls OBS access, e-Devlet integration, the mail service, the server and the domain name. The legal office is expected to confirm the privacy notice, retention periods and consent rules. The project supervisor and the jury evaluate the academic result.

#### 4.3.3. Usage Environment

The product is used in a web browser on a computer or a phone. A separate mobile application is not planned. The interface language is Turkish because the users are graduates and staff of a Turkish university. Until live access is authorized, the system runs with synthetic records, a test identity provider and a test mailbox.

### 4.4. Main Features

#### 4.4.1. Sign-in and Account Recovery

Graduates sign in through e-Devlet. A graduate who cannot use it can be located with a national identity number, date of birth and graduation year, and must then open a link sent to a previously verified email address. The first sign-in requires a phone number and an email address. A recovery form lets a graduate replace a lost phone number after the ownership check.

#### 4.4.2. Card Application and Status Tracking

The graduate sees the application on a timeline with the date of each completed step. The submit button stays disabled until a photo is selected, and the server repeats the same check. A rejected application shows its reason and accepts a new photo on the same screen.

#### 4.4.3. Photo Review and Work Queue

Staff see open work grouped by type: first review, re-uploaded photo, address check, printing, shipping, returns and email problems. The review screen shows photo versions together. One decision approves the profile and the photo. Bulk approval is available for selected records.

#### 4.4.4. Delivery, Returns and Reshipping

A graduate chooses a home address, a work address or, if the office approves the option, pickup from campus. The system separates local and non-local shipments by province and sends incomplete addresses to a check list. A returned card is recorded with its date and reason. A new shipment stores the selected fee option, but the system does not collect payment.

#### 4.4.5. Reporting and Export

Reports can be filtered by date range, faculty, department, card status and delivery type. The dashboard shows applications, approvals, rejection reasons, printed cards, shipments, returns and yearly comparisons. Results can be exported as Excel or CSV files. Large exports are prepared in the background.

#### 4.4.6. Bulk Operations and Alumni Services

Staff can import records from an Excel template with a status and delivery type for each row. A preview lists invalid rows before anything is saved. Approved photos can be downloaded as a ZIP file with a manifest that names every missing photo. The portal also contains a partner benefits page and a newsletter button whose link is managed by the office.

### 4.5. User Stories

The stories below cover the main requirements. T numbers refer to the acceptance scenarios in Section 5.9.3.

**US01 Return to the System**

**Role:** Graduate

**Goal:** Sign in without a student number, old password or old phone.

**Benefit:** Reach alumni services years after graduation.

**Priority:** High (G1, G2, G4)

**AC1:** A verified identity that matches exactly one person with the current status "graduated" opens a session.

**AC2:** A pending clearance, a missing match or more than one match does not open a session.

**AC3:** The first sign-in is completed only after a phone number and an email address are entered. (T01)

**US02 Replace a Lost Phone Number**

**Role:** Graduate

**Goal:** Register a new phone number when the old one is not available.

**Benefit:** Recover the account without visiting the office.

**Priority:** High (G3)

**AC1:** Finding a record with personal data alone gives no access.

**AC2:** After the ownership check, a single-use code verifies the new number. The same code is rejected when used again. (T02)

**US03 Follow a Card Application**

**Role:** Graduate

**Goal:** See the current state, the dates and the reason for each decision.

**Benefit:** Know what to do next without contacting the office.

**Priority:** High (M1, M2, M3)

**AC1:** The screen shows the current state and a dated entry for every completed step.

**AC2:** A rejected application shows the reason chosen by staff and any added note.

**AC3:** If a correction is not made in the agreed time, one reminder is created. (T10)

**US04 Replace a Rejected Photo**

**Role:** Graduate

**Goal:** Upload a new photo to the same application.

**Benefit:** Continue without starting again.

**Priority:** High (K1, K2)

**AC1:** An application without a photo cannot be submitted from the interface or directly to the server. (T04)

**AC2:** The new photo is stored as a new version and creates one review task.

**AC3:** Only the current version can be approved, printed or added to a photo package. (T05)

**US05 Review Applications Once**

**Role:** Card and shipping staff

**Goal:** Approve or reject the profile and photo with one decision.

**Benefit:** Avoid repeated approval and manual searches.

**Priority:** High (A1, A2, A3)

**AC1:** One approval moves the application to the print queue.

**AC2:** Re-uploaded photos appear in their own filter and in the work queue count. (T11)

**US06 Record Shipping and Returns**

**Role:** Card and shipping staff

**Goal:** Record dispatch, return and reshipping.

**Benefit:** Know where each card is and why it came back.

**Priority:** High (K5, A7), Medium (A5, M4)

**AC1:** Shipments are classified as local or non-local, and incomplete addresses go to a check list. (T08)

**AC2:** A return keeps its date and reason, and the new shipment keeps the selected fee option. (T13)

**AC3:** A shipment to a workplace includes the employer and the recipient. (T16)

**US07 Report on a Selected Period**

**Role:** Alumni Office manager

**Goal:** Prepare a report for a chosen date range, faculty and department.

**Benefit:** Replace the manual combination of yearly files.

**Priority:** High (R1, R3, R4)

**AC1:** The screen and the exported file contain the same records, including both boundary dates.

**AC2:** Dashboard totals equal the row counts of the file for the same filters. (T03, T15)

**US08 See Only the Assigned Department**

**Role:** Department head or coordinator

**Goal:** View and export the data of the assigned department.

**Benefit:** Use graduate data without exposing the records of other departments.

**Priority:** High (R2)

**AC1:** Rows, totals and files contain only currently assigned departments. (T03)

**AC2:** A direct request for another department or an old download link returns no protected data. (T09)

**US09 Import and Download in Bulk**

**Role:** Card and shipping staff, Alumni Office manager

**Goal:** Import many records and download all approved photos.

**Benefit:** Prepare a print batch without processing records one by one.

**Priority:** High (A6, K6), Medium (A4)

**AC1:** Imported rows and reported errors add up to the number of rows in the file. (T12)

**AC2:** The photo package contains every selected photo, or a list that names each missing photo and its cause. (T14)

### 4.6. Scope Boundaries

#### 4.6.1. Development Scope and System Environment

The project develops a separate web module with synthetic data. If the university provides session transfer and a data service, the module can be connected to OBS. The source code of OBS is not changed.

#### 4.6.2. Release Phases

The scope document divides the work into four phases. Phase 0 prepares the scope, the data contract and the test environment. Phase 1 contains the core processes and reporting: the alumni database, OBS adapter, sign-in, status tracking, photo review, photo download and reports. Phase 2 adds shipping classification, Excel import, returns, delivery choices, partner benefits and the newsletter link. Phase 3 is a pilot with one selected artificial intelligence feature and, if authorized, live connections. The feature will be chosen after the core workflows pass their acceptance tests, based on needs identified during development and feedback from the Alumni Office.

CENG 407 covers Phase 0 and an interactive prototype of selected Phase 1 and Phase 2 screens. Implementation begins with Phase 1 in CENG 408. Phase 1 covers the minimum work defined in the Project Proposal Form: graduate-only access, verified phone recovery, a card application with a required photo, rejection and resubmission, staff review, status emails, bulk photo export and multi-year reports restricted by department.

#### 4.6.3. Prototype Boundaries

The prototype is a single HTML page. It simulates sign-in, OBS checks and email messages, and it keeps its records in browser memory. It was built to discuss the workflow and will not become the production code. The team will continue to develop it until the presentation, so its features may go beyond the version described in this report.

#### 4.6.4. Scope Summary

| In scope | Out of scope | Depends on authorization |
| --- | --- | --- |
| Graduate portal and staff panel with synthetic data. Separate alumni database. Versioned photo review, card states, shipping, returns, notifications, Excel import, filtered reports, exports and role limits. | Changes to OBS source code. Payment collection. Automatic integration with carriers or card printers. Newsletter content and platform. Contracts with partner institutions. A mobile application. Sending personal data to external AI services. | Live OBS access, live e-Devlet sign-in, institutional email service, server and public domain. |

*Table 11. Scope summary.*

### 4.7. Use Case Model

Figure 3 shows the use case model. The graduate uses the portal. Card and shipping staff, the Alumni Office manager and the department coordinator use the staff panel. The identity provider and OBS are external actors that take part in sign-in. OBS also supplies the academic import. Every staff use case includes the authorization check described in Section 5.6.

![Use case diagram with four user roles and two external systems](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-use-case.png)

*Figure 3. Use case model of the alumni system.*

### 4.8. Conclusion

The product vision combines three needs that were raised separately: access, card tracking and reporting. The scope gives priority to reporting and to the core card process, and it moves features that depend on other parties to later phases. Fourteen questions are still open for the Alumni Office and the IT department. Section 5.10 lists the ones with the largest effect on the design.

## 5. System Architecture & Design Decisions

### 5.1. Overview

This section describes the planned system and the prototype separately. The planned system is a Django application with a PostgreSQL database. The prototype is a browser page that demonstrates selected workflows. Unless a paragraph refers to the prototype, it describes the design that will be implemented in CENG 408.

### 5.2. High-Level Architecture

#### 5.2.1. Architecture Diagram

Figure 4 shows the main parts of the system and their connections.

![Layered architecture with the two user interfaces, Django modules, data stores, background worker and external services](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-architecture.png)

*Figure 4. High-level architecture of the planned system.*

#### 5.2.2. Layers and Dependencies

The system has four layers:

- **Presentation:** the graduate portal and the staff panel, built with Django Templates and Bootstrap.
- **Application modules:** the business rules for identity, cards, shipping, notifications and reports.
- **Data:** PostgreSQL for records and a protected file area for photos.
- **Integration:** adapters for the identity provider, OBS and the mail service.

The presentation layer sends requests to the modules and shows the result. It does not decide who may see a record or whether a transition is valid. The modules reach external systems only through adapters, so a test provider can be replaced by a live service without changing the card or reporting rules. A background worker runs from the same code base and handles email, reminders and large exports.

Table 12 lists the selected technologies.

| Area | Choice | Reason |
| --- | --- | --- |
| Application | Python and Django 5.2 LTS [41] | One code base for both interfaces, with built-in authentication, forms, migrations and administration tools. LTS means long-term support. |
| Database | PostgreSQL 18 [42] | Transactions, unique constraints and relational queries for card history and reports |
| Interface | Django Templates and Bootstrap | Responsive pages without a separate front-end application |
| Files and export | Protected file area, openpyxl [45], Python CSV and ZIP libraries | Versioned photos, Excel and CSV reports, photo packages |
| Test environment | Docker Compose [43], Mailpit [44] | Repeatable setup and email checks without sending real messages |
| Automated tests | pytest-django [47], Playwright [46] | Rule tests on the server and complete workflows in the browser |

*Table 12. Selected technologies.*

### 5.3. Module Design

Table 13 shows which module owns each record and which modules contact external services. Only the owning module changes a record. Other modules use its functions.

| Module | Responsibility | Records it owns | External service |
| --- | --- | --- | --- |
| Identity and access | Sign-in, recovery, sessions, roles and assignments | Staff accounts, assignments, recovery requests | Identity provider |
| Graduates | Academic import, eligibility check, contact details | Graduates, degrees, academic units, contact details, addresses | OBS adapter |
| Cards | Applications, photo versions, decisions, status history, work queue | Applications, photo versions, review decisions, status events, work items | None |
| Shipping | Address classification, dispatch, returns, reshipping | Shipments and returns | None (staff record carrier events) |
| Notifications | Email rules, reminders and retries | Email jobs | Mail service |
| Reporting | Filters, totals, dashboard and exports | Export jobs | None |
| Catalogue | Partner benefits and newsletter link | Partners and portal settings | None |

*Table 13. Modules, record ownership and external services.*

#### 5.3.1. Identity, Access and Graduate Modules

The identity module answers the question "who is this person?". The graduate module answers "is this person a graduate?". They are separate because e-Devlet can verify an identity but does not know the local clearance status. The identity module opens a session only after both answers are positive.

#### 5.3.2. Card and Shipping Modules

The card module contains the state machine of an application. A transition is accepted only if it is allowed from the current state and the user has the required role. The status change, the history entry and the related email job are saved in one database transaction. The shipping module starts after printing and keeps every shipment as a separate record, so a return does not overwrite the first delivery attempt.

#### 5.3.3. Notification and Reporting Modules

The notification module sends saved email jobs through the background worker. If the mail service is unavailable, the job stays in the database and is tried again. A unique key for the event and message type prevents a second message for the same transition. The reporting module only reads data. It applies the authorization scope first, then the filters, and passes the same result to the screen and to the export.

### 5.4. Data Model

#### 5.4.1. Entity Relationship Diagram

Figure 5 shows the proposed data model. It follows the OBS data contract, draft v0.1. The table and column names are proposals and will be fixed with the first database migration.

![Entity relationship diagram of graduates, degrees, card applications, photo versions, decisions, shipments, events and assignments](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-er.png)

*Figure 5. Proposed entity relationship diagram.*

The most important constraints are:

- `obs_person_id` is unique. One person has one graduate profile, even with several degrees.
- A degree is unique by graduate and `obs_degree_id`. Importing the same batch again creates no new rows.
- A photo version number is unique within its application, and a version has at most one decision.
- A shipment stores a copy of the address used at dispatch. A later address change does not alter the history.
- An email job is unique by status event and message type.

#### 5.4.2. Data Ownership

| Owner | Records | Rule |
| --- | --- | --- |
| OBS | Person identifier, name, academic status, degrees, graduation dates, academic units | The portal reads these records and never writes them back |
| Alumni system | Applications, photo versions, decisions, shipments, returns, notifications | An academic import never deletes or changes these records |
| Not decided | Authority to update phone numbers and email addresses | Collected separately and excluded from the import until ownership is agreed |

*Table 14. Ownership of records.*

#### 5.4.3. OBS Import Rules

The adapter converts each source record to one person with a list of degrees. The import validates the complete record before saving. It matches people and degrees by stable identifiers and never by name. An identical record is skipped, an older record is ignored, and two different records with the same timestamp are marked for review. A missing row is not treated as a deletion. If OBS is unavailable, the last successful import stays valid for reports, but it cannot authorize a new session.

### 5.5. Key Flows

#### 5.5.1. Graduate Sign-in

Figure 6 shows the sign-in flow. Both routes end with the same OBS check.

![Flowchart of the graduate sign-in with e-Devlet, the lookup route and the OBS eligibility check](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-sign-in.png)

*Figure 6. Graduate sign-in and eligibility check.*

1. The graduate chooses e-Devlet or the alternative lookup.
2. The lookup finds a candidate with the national identity number, date of birth and graduation year. The graduate must then open a link sent to the previously verified email address.
3. The system asks OBS for the current status. Exactly one person with the status `GRADUATED` is required. Several degrees of the same person are valid.
4. If OBS does not answer, the system opens no session and asks the graduate to try again later.
5. At the first sign-in, the graduate enters a phone number and an email address before continuing.

#### 5.5.2. Phone Number Recovery

The recovery form uses the same identity and eligibility checks. A single-use code is then sent to the new number. The code belongs to one person, one number and one request. Wrong, expired and used codes are rejected. If the new number cannot be saved, the old number stays and a new code is required. Recovery never opens a session, so the graduate returns to the normal sign-in. A graduate without any usable channel is directed to the Alumni Office. The office review alone does not give access.

#### 5.5.3. Card Application States

Figure 7 shows the states of a card application. Table 15 lists who is responsible for each transition.

![State diagram of a card application from draft to delivery, with rejection, resubmission and return paths](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/figure-card-states.png)

*Figure 7. State diagram of a card application.*

| Transition | Role | Condition or effect |
| --- | --- | --- |
| Draft → In review | Graduate | A valid photo is attached. Version 1 and one review task are created. |
| In review → Ready to print | Card staff | One decision approves the profile and the current photo version |
| In review → Correction required | Card staff | A reason is mandatory and is shown to the graduate |
| Correction required → Resubmitted | Graduate | A new photo version is stored. The old version can no longer be approved. |
| Resubmitted → Ready to print or Correction required | Card staff | The decision applies only to the current version |
| Ready to print → Printing → Printed | Card staff | The application is added to a print batch, and the finished batch is confirmed |
| Printed → Shipped or Ready for pickup | Shipping staff | The delivery choice of the graduate decides the path |
| Shipped or Ready for pickup → Delivered | Shipping staff | Delivery is recorded by hand because there is no carrier integration |
| Shipped → Returned | Shipping staff | The return date and reason are mandatory |
| Returned → Shipped or Ready for pickup | Shipping staff | A new shipment stores the corrected address and fee option |

*Table 15. Transitions of a card application.*

The prototype implements nine of these states. It starts with a submitted application, so it has no draft state, and it treats printing as one step.

#### 5.5.4. Report and Export

1. The user selects a date range, faculty, department and other filters.
2. The server reads the active role and assignments of the user and removes rows outside the scope.
3. The filters are applied to the remaining rows. Both boundary dates are included.
4. The screen and the file are produced from this result.
5. For a background export, the system stores the requester, the filters and the selected record identifiers. It checks the permission again when the file is created and at every download. If any row is no longer authorized, the file is blocked.

### 5.6. Access Control and Counting Rules

#### 5.6.1. Role and Department Limits

The design combines roles with attributes [19], [20]. A role decides which functions a user can open. The assigned department or faculty decides which records the user can see. A role selected in the browser gives no permission, because the server checks the role and assignment on every request.

The rule is applied to each degree and not to the person. If a graduate has degrees from two departments, a coordinator of the first department sees only the first degree, both on the screen and in the export.

#### 5.6.2. Counting Rules

Table 16 gives the proposed counting unit and date field for each report. The Alumni Office has not yet decided whether the main graduate count should show people or degrees (question S10), so the design shows the unit next to every total.

| Report | Counting unit | Date field |
| --- | --- | --- |
| Graduates | Distinct persons | Graduation date |
| Graduations | Degrees | Graduation date |
| Card applications, decisions and rejection reasons | Applications or photo decisions, stated on the screen | Application date |
| Shipments and returns | Shipments | Dispatch date |

*Table 16. Counting units and date fields.*

The example record in the OBS data contract shows the effect. One fictional graduate has a degree from `TEST-CENG` (2023) and another from `TEST-DATA` (2026). For 2023–2026, a manager who is authorized for both departments should see one person and two degrees. A coordinator of `TEST-CENG` should see one person and one degree.

### 5.7. Deployment and Runtime Environment

The planned local environment uses Docker Compose with five services: the Django application (`web`), PostgreSQL (`db`), the test identity provider (`test-idp`), the background process (`worker`) and Mailpit (`mailpit`). The OBS test adapter runs inside the application and supplies eligible, ineligible and missing graduates as well as a simulated outage.

The proposed startup order is:

1. Select the test configuration and keep live integrations disabled.
2. Start PostgreSQL, Mailpit and the test identity provider.
3. Run the database migrations and load the synthetic records.
4. Start the application and the background worker.

The production server, domain name and mail service depend on the IT department. The current prototype needs none of these services. It opens as a local HTML file in a browser.

### 5.8. Design Decisions

| Decision | Alternative | Reason |
| --- | --- | --- |
| Separate module with its own database | Continue inside OBS | Alumni records need their own history, and alumni features can change without an OBS release |
| OBS stays the academic source | Copy and edit academic data in the portal | Two editable copies would diverge |
| One Django application with modules | Separate services | A four-person team can develop, test and deploy one application more easily |
| Relational database | Document database | Reports, unique constraints and transactions are central requirements |
| e-Devlet as the main sign-in route | Student number and SMS code | It does not depend on forgotten numbers or outdated phones |
| Personal data only locates a record | Personal data as proof of identity | These facts can be known by others [16], [17] |
| Versioned photos | Replace the old file | A decision must stay connected to the photo that was reviewed |
| Email job saved with the status change | Send the email during the request | A mail failure must not lose the message or block the card process |
| Test providers behind adapters | Wait for live access | Development can continue while authorization is pending |

*Table 17. Main design decisions.*

### 5.9. Prototype and Verification Results

#### 5.9.1. Prototype

The prototype is a single HTML file with an interface in Turkish. It creates 140 fictional applications from a fixed random seed and adds one fixed graduate, Deniz Yıldırım. The reference date is always 17 December 2026, so every run starts with the same 141 records. The portraits are synthetic faces from the SFHQ dataset [48].

The screens and results in this section belong to the version in the repository on 26 December 2026. The team will improve the prototype until the presentation on 28 December, so the presented version may look or behave differently.

Figure 8 shows the graduate's view of a rejected photo. Figure 9 shows how staff compare the old and new versions. Figure 10 shows the work queue, and Figure 11 shows the report screen.

![Graduate screen with a rejected photo, the reason, the photo rules and the message history](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/screen-graduate-status.png)

*Figure 8. Graduate view: rejected photo, reason and replacement controls (role: graduate).*

![Review window with the rejected first version and the second version waiting for a decision](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/screen-photo-review.png)

*Figure 9. Photo review with two versions and one decision (role: office staff).*

![Office dashboard with counts of open work and a task list](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/screen-dashboard.png)

*Figure 10. Office dashboard with the work queue (role: office staff).*

![Report screen with date and faculty filters, totals and charts](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/main/Documents/report-images/screen-reports.png)

*Figure 11. Report for 1 January – 17 December 2026 (role: office staff).*

#### 5.9.2. Browser Checks

Selected checks were run on 21 December 2026 in a local browser session. Table 18 summarizes the results.

| Check | Observed result |
| --- | --- |
| Open the rejected application | The reason "Arka plan beyaz değil" was visible. The submit button was disabled until a photo was selected. |
| Submit a new photo | Version 2 appeared for the graduate. The re-upload filter showed 3 records. |
| Approve the new photo once | The filter count fell from 3 to 2. The graduate saw the status "Basım bekliyor" and a new message. |
| Report for the last 30 days | The dashboard showed 40 applications, and the export preview contained 40 data rows. |
| Prepare the photo package | The preview listed 116 file names for 116 approvals. No ZIP file was created. |
| Preview the sample CSV import | Seven of 8 rows could be updated. One row had an unknown student number. |

*Table 18. Results of the browser checks on 21 December 2026.*

A second set of checks was run on 26 December 2026 for the review of the acceptance scenarios. A script operated the prototype's own buttons and fields in a browser, and each check started with a fresh page. Table 19 summarizes the results.

| Check | Observed result |
| --- | --- |
| Compare the report screen with the export for four filters | Application, delivery, local, non-local and office pickup counts were equal. The two-year report contained 141 applications and 141 rows. |
| Set the start and end date to existing application dates | Records from both boundary dates were included |
| Preview and apply an import with 100 rows | 40 rows were valid and 60 were listed with a reason. Exactly 40 records received an update. |
| Send the waiting reminders | 14 graduates received one reminder each. The button was then disabled. |
| Mark one card as printed | One message was recorded |
| Record a return and ship the card again | The return kept its date and reason, and the history kept the fee option "recipient pays" |
| Compare shipping counts for December, January and both months | December and January add up to the combined period |

*Table 19. Results of the scenario checks on 26 December 2026.*

The checks also found five problems in the prototype:

1. The "last 30 days" button selects 17 November – 17 December, which is 31 days when both dates are included.
2. A shipment to a workplace uses the province of the home address. A graduate with a home in İzmir and a workplace in Ankara is counted as non-local, and the export shows İzmir.
3. If a student number appears twice in one import file, the update is applied twice and the graduate receives two messages.
4. An unknown status text in an import file, such as "İptal", is not reported. The row receives the default status "Basıldı".
5. Shipping a returned card again replaces the first dispatch date, so the first shipment disappears from the count of its period.

The planned data model prevents the last problem because each shipment is a separate record. The other four are used as test cases for the implementation. Some of them may be corrected in the prototype before the presentation.

#### 5.9.3. Acceptance Scenarios

Table 20 shows how far the 16 scenarios could be exercised in CENG 407. "Partly" means that only the visible part of the scenario was checked in the prototype.

| Scenario | Requirement | Expected result | CENG 407 status |
| --- | --- | --- | --- |
| T01 | G1, G4 | Only an eligible graduate can sign in | Partly: simulated successful sign-in only |
| T02 | G2, G3 | A new phone is saved after verification, and a used code is rejected | Planned |
| T03 | R1, R2 | Screen and file match, and a coordinator sees only the assigned department | Partly: two-year screen and export match; no coordinator role |
| T04 | K1 | An application without a photo is refused by the interface and the server | Partly: interface only |
| T05 | K2 | Only the current photo version is approved and packaged | Partly: only version 2 approved and listed for the package; no concurrent review or ZIP |
| T06 | K3 | Every transition keeps one email job during a mail failure | Partly: one message per transition; mail failure not tested |
| T07 | K4 | A graduate who declines the card receives one benefits message | Planned: no option to decline the card |
| T08 | K5, K6 | No record is lost at the year boundary, and incomplete addresses are separated | Partly: December and January counts are consistent; no incomplete addresses |
| T09 | R2, K6 | Unauthorized files and expired assignments return no content | Planned |
| T10 | M1–M3 | The reason and timeline are visible, and one reminder is created | Partly: reason, messages and one manual reminder; no schedule |
| T11 | A1–A3 | One decision approves the application, and the re-upload appears in the queue | Exercised with sample data |
| T12 | A4 | Valid rows are imported and invalid rows are listed | Partly: 100-row CSV applied; no Excel file or delivery type; problems 3 and 4 |
| T13 | A5 | A return and the fee option remain in the history | Partly: return and fee option recorded; no address correction; problem 5 |
| T14 | A6 | The ZIP contains every photo or names the missing one | Planned: file name preview only |
| T15 | R3, R4, A7 | Dashboard totals equal the exported rows | Partly: totals match for four filters; no Excel file is created |
| T16 | M4 | A workplace shipment includes the employer and recipient | Partly: address type recorded, but the province is wrong and the employer is missing (problem 2) |

*Table 20. Acceptance scenarios and their status.*

One scenario was exercised with sample data, 11 were partly exercised and four are planned. The [acceptance scenario review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Acceptance-Scenario-Review.md) lists the sample input for each scenario. None of these results proves server-side behaviour, because the prototype has no server.

### 5.10. Risks and Open Points

| Risk | Effect | Measure |
| --- | --- | --- |
| OBS and e-Devlet access is delayed | Live sign-in and tests with real data are not possible | Develop with test providers behind adapters and leave live connections to the last phase |
| Old address data is inconsistent | Local and non-local counts are wrong | Match addresses with a province and district list and send unclear records to a check list |
| The scope grows | The core process is delayed | Accept no new feature, including the AI pilot, before the core workflows pass their acceptance tests |
| Test providers and Mailpit differ from the live services | Live access and delivery to real inboxes remain unproven | State the limit with every result and repeat the affected scenarios when access is authorized |
| Personal data is exposed | Legal and reputational damage | Server-side access checks, no personal data in logs, synthetic test data |
| Open questions are answered late | Screens and rules have to be changed | Collect the questions in one meeting and record the assumptions |

*Table 21. Main risks and measures.*

Fourteen questions (S1–S14) are waiting for an answer from the Alumni Office or the IT department. Four of them can change the design:

- **S1:** One meeting note can be read as a request to avoid an SQL database. The team interpreted it as search engine visibility. A different answer would reopen the database decision.
- **S2:** If the profile and the photo must be approved by different people, the single decision has to be split.
- **S10:** The office has to choose whether the main count shows people or degrees.
- **S14:** The authorized OBS access method and e-Devlet rights decide when live integration can start.

### 5.11. Conclusion

The architecture keeps academic data in OBS and gives the alumni system its own records, rules and history. Adapters separate the business rules from services that are not yet available. Photo versions, single transactions and unique keys address the consistency problems in the current card process, and one authorization step serves both screens and files.

The prototype showed that the main workflow can be followed by both roles. The rules that protect data still have to be proven on the server.

## 6. Conclusion & Discussion

This report presented the design of an alumni information system for Çankaya University. The project started from 18 requests of the Alumni Office. They were grouped into three connected problems: graduates cannot return to the system, staff cannot follow the card process, and reports cannot be limited to a period. The proposed answer is a separate web module that verifies identity, records every step of a card application and uses one set of rules for screens and exports.

The literature review shaped several decisions. Research on account recovery showed that personal questions are a weak proof of identity, so the design uses them only to locate a record. Work on data quality and dimensional reporting led to explicit counting units and date fields. The comparison with other universities showed useful examples for photo correction and delivery, but the reviewed sources did not describe how staff are informed about a new upload. The versioned review process addresses this gap.

At the time of writing, the project has a requirements baseline, an OBS data contract draft, access rules, a data model proposal, 16 acceptance scenarios and a browser prototype. The traceability matrix rates the prototype against the 18 requests: one is implemented with sample data, 12 are partly covered, three are simulated and two are outside the prototype. The Django application, the database and the Docker environment have not been built.

The results have clear limits. The prototype uses fictional records and has no server, so it cannot confirm authorization, persistence or email delivery. It has not been evaluated with graduates or office staff. The scope still needs the approval of the Alumni Office, and live OBS and e-Devlet access depend on the university. The prototype will also change before the presentation, so its results describe the version of 26 December 2026 only.

In CENG 408, the work will start with the Docker environment, the database migrations and the OBS test adapter. The sign-in, card review and reporting modules will follow, because they contain the highest priority requirements. Shipping, returns and bulk import come next. The acceptance scenarios will be run on the implemented system, and a pilot can then measure sign-in success, review time and the time needed to prepare a report.

## 7. References

[1] Çankaya Üniversitesi, Kariyer Planlama ve Mezun İlişkileri, "Mezun Kartı Hakkında" [About the alumni card]. University notice. Accessed: Nov. 15, 2026.

[2] F. Mael and B. E. Ashforth, "Alumni and their alma mater: A partial test of the reformulated model of organizational identification," Journal of Organizational Behavior, vol. 13, no. 2, pp. 103-123, 1992. DOI: 10.1002/job.4030130202.

[3] A. F. Cabrera, D. J. Weerts, and B. J. Zulick, "Making an impact with alumni surveys," New Directions for Institutional Research, vol. 2005, no. 126, pp. 5-17, 2005. DOI: 10.1002/ir.144.

[4] Yükseköğretim Kalite Kurulu (YÖKAK), Alt Ölçütler Rehberi [Sub-criteria Guide], 2020. Sub-criterion B.6.2, "Mezun izleme sistemi." Official document, yokak.gov.tr. Accessed: Nov. 15, 2026.

[5] M. Kılınç and İ. Teke, "Veri görselleştirmenin bilgi sistemlerinde kullanımı: Web tabanlı mezun bilgi sistemi örneği" [Use of data visualization in information systems: A web-based graduate information system example], Celal Bayar Üniversitesi Sosyal Bilimler Dergisi, vol. 18, no. 1, pp. 96-109, 2020. DOI: 10.18026/cbayarsos.584804.

[6] D. Mijić and D. Janković, "Using ICT to support alumni data collection in higher education," Croatian Journal of Education, vol. 16, no. 4, pp. 1147-1172, 2014. DOI: 10.15516/cje.v16i4.613.

[7] E. D. Seeman and M. O'Hara, "Customer relationship management in higher education: Using information systems to improve the student-school relationship," Campus-Wide Information Systems, vol. 23, no. 1, pp. 24-34, 2006. DOI: 10.1108/10650740610639714.

[8] W. H. DeLone and E. R. McLean, "The DeLone and McLean model of information systems success: A ten-year update," Journal of Management Information Systems, vol. 19, no. 4, pp. 9-30, 2003. DOI: 10.1080/07421222.2003.11045748.

[9] D. Temoshok et al., Digital Identity Guidelines, NIST Special Publication 800-63-4 (with companion volumes SP 800-63A-4, 800-63B-4 and 800-63C-4). National Institute of Standards and Technology, 2025. DOI: 10.6028/NIST.SP.800-63-4.

[10] K. Lee, B. Kaiser, J. Mayer, and A. Narayanan, "An empirical study of wireless carrier authentication for SIM swaps," in Proc. Sixteenth Symposium on Usable Privacy and Security (SOUPS 2020). USENIX Association, 2020.

[11] L. Carter and F. Bélanger, "The utilization of e-government services: Citizen trust, innovation and acceptance factors," Information Systems Journal, vol. 15, no. 1, pp. 5-25, 2005. DOI: 10.1111/j.1365-2575.2005.00183.x.

[12] e-Devlet Kapısı, "Site hakkında" and "Sıkça sorulan sorular," turkiye.gov.tr. Official information pages. Accessed: Nov. 15, 2026.

[13] "E-Devlet Hizmetlerinin Yürütülmesine İlişkin Usul ve Esaslar Hakkında Yönetmelik" [Regulation on the procedures and principles for e-government services], Resmî Gazete, no. 29820, Sep. 3, 2016.

[14] Atatürk Üniversitesi, "Mezun Bilgi Sistemi kayıt adımları" [Alumni information system registration steps], mezun.atauni.edu.tr/dosya/MezunKayit.pdf. Accessed: Nov. 15, 2026.

[15] Yükseköğretim Kurulu, "Mezun Belgesi Sorgulama" [Graduate certificate query] service on the e-Devlet Kapısı, turkiye.gov.tr. Accessed: Nov. 15, 2026.

[16] S. Schechter, A. J. B. Brush, and S. Egelman, "It's no secret: Measuring the security and reliability of authentication via “secret” questions," in Proc. 30th IEEE Symposium on Security and Privacy, 2009, pp. 375-390. DOI: 10.1109/SP.2009.11.

[17] J. Bonneau, E. Bursztein, I. Caron, R. Jackson, and M. Williamson, "Secrets, lies, and account recovery: Lessons from the use of personal knowledge questions at Google," in Proc. 24th International Conference on World Wide Web, 2015, pp. 141-150. DOI: 10.1145/2736277.2741691.

[18] Euronews, "Turkey: Personal data of 50 million citizens leaked online, hackers claim," Apr. 6, 2016. News report. Accessed: Nov. 15, 2026.

[19] R. S. Sandhu, E. J. Coyne, H. L. Feinstein, and C. E. Youman, "Role-based access control models," Computer, vol. 29, no. 2, pp. 38-47, 1996. DOI: 10.1109/2.485845.

[20] V. C. Hu et al., Guide to Attribute Based Access Control (ABAC) Definition and Considerations, NIST Special Publication 800-162. National Institute of Standards and Technology, 2014. DOI: 10.6028/NIST.SP.800-162.

[21] R. Y. Wang and D. M. Strong, "Beyond accuracy: What data quality means to data consumers," Journal of Management Information Systems, vol. 12, no. 4, pp. 5-33, 1996. DOI: 10.1080/07421222.1996.11518099.

[22] I. P. Fellegi and A. B. Sunter, "A theory for record linkage," Journal of the American Statistical Association, vol. 64, no. 328, pp. 1183-1210, 1969. DOI: 10.1080/01621459.1969.10501049.

[23] P. Christen, Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection. Berlin, Germany: Springer, 2012.

[24] "Nüfus Hizmetleri Kanunu" [Population Services Law], Law No. 5490, Resmî Gazete, 2006.

[25] M. Dumas, M. La Rosa, J. Mendling, and H. A. Reijers, Fundamentals of Business Process Management, 2nd ed. Berlin, Germany: Springer, 2018.

[26] W. M. P. van der Aalst, A. H. M. ter Hofstede, B. Kiepuszewski, and A. P. Barros, "Workflow patterns," Distributed and Parallel Databases, vol. 14, no. 1, pp. 5-51, 2003. DOI: 10.1023/A:1022883727209.

[27] P. T. Eugster, P. A. Felber, R. Guerraoui, and A.-M. Kermarrec, "The many faces of publish/subscribe," ACM Computing Surveys, vol. 35, no. 2, pp. 114-131, 2003. DOI: 10.1145/857076.857078.

[28] G. Hohpe and B. Woolf, Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions. Boston, MA, USA: Addison-Wesley, 2003.

[29] J. Nielsen, "Enhancing the explanatory power of usability heuristics," in Proc. SIGCHI Conference on Human Factors in Computing Systems (CHI '94), 1994, pp. 152-158. DOI: 10.1145/191666.191729.

[30] D. A. Norman, The Design of Everyday Things, revised and expanded ed. New York, NY, USA: Basic Books, 2013.

[31] Fatih Sultan Mehmet Vakıf Üniversitesi, "Mezun Kart Talep Formu" [Alumni card request form]. Official university form. Accessed: Nov. 15, 2026.

[32] Mimar Sinan Güzel Sanatlar Üniversitesi, "Genel Bilgiler" [General information], alumni card application and preparation instructions. Official university page. Accessed: Nov. 15, 2026.

[33] S. Chaudhuri and U. Dayal, "An overview of data warehousing and OLAP technology," ACM SIGMOD Record, vol. 26, no. 1, pp. 65-74, 1997. DOI: 10.1145/248603.248616.

[34] R. Kimball and M. Ross, The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling, 3rd ed. Indianapolis, IN, USA: Wiley, 2013.

[35] "Kişisel Verilerin Korunması Kanunu" [Personal Data Protection Law], Law No. 6698, Resmî Gazete, no. 29677, Apr. 7, 2016.

[36] "Elektronik Ticaretin Düzenlenmesi Hakkında Kanun" [Law on the Regulation of Electronic Commerce], Law No. 6563, Resmî Gazete, 2014.

[37] OWASP Foundation, "Application Security Verification Standard (ASVS)," owasp.org. Official project documentation. Accessed: Nov. 15, 2026.

[38] Marmara Üniversitesi, Mezunlar Ofisi Koordinatörlüğü, "Mezun Kart" [Alumni card]. Official university page, updated Sep. 21, 2026. Accessed: Nov. 15, 2026.

[39] Gravyty, "Alumni engagement, community & mentoring platform | Graduway," gravyty.com/graduway. Official product page. Accessed: Nov. 15, 2026.

[40] J. Brooke, "SUS: A ‘quick and dirty’ usability scale," in Usability Evaluation in Industry, P. W. Jordan, B. Thomas, B. A. Weerdmeester, and I. L. McClelland, Eds. London, UK: Taylor & Francis, 1996, pp. 189-194.

[41] Django Software Foundation, "Django 5.2 documentation." [Online]. Available: <https://docs.djangoproject.com/en/5.2/>. Accessed: Dec. 26, 2026.

[42] PostgreSQL Global Development Group, "PostgreSQL 18 documentation." [Online]. Available: <https://www.postgresql.org/docs/18/index.html>. Accessed: Dec. 26, 2026.

[43] Docker Inc., "Docker Compose." [Online]. Available: <https://docs.docker.com/compose/>. Accessed: Dec. 26, 2026.

[44] Mailpit, "Mailpit: email and SMTP testing tool." [Online]. Available: <https://mailpit.axllent.org/>. Accessed: Dec. 26, 2026.

[45] openpyxl, "openpyxl documentation." [Online]. Available: <https://openpyxl.readthedocs.io/en/stable/>. Accessed: Dec. 26, 2026.

[46] Microsoft, "Playwright for Python." [Online]. Available: <https://playwright.dev/python/>. Accessed: Dec. 26, 2026.

[47] pytest-django, "pytest-django documentation." [Online]. Available: <https://pytest-django.readthedocs.io/en/stable/>. Accessed: Dec. 26, 2026.

[48] SelfishGene, "SFHQ-dataset: Synthetic Faces High Quality dataset." GitHub repository. [Online]. Available: <https://github.com/SelfishGene/SFHQ-dataset>. Accessed: Dec. 26, 2026.

[49] United Nations, "The 17 Goals: Sustainable Development." [Online]. Available: <https://sdgs.un.org/goals>. Accessed: Dec. 26, 2026.

### Project Documents

- CENG 407–408 Project Proposal Form, *Alumni Information System (Mezun Bilgi Sistemi)*, Fall 2026–2027
- [Project plan](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/wiki/Project-Plan) and [Gantt chart](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Gantt.xlsx)
- [Literature and Technology Review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Literature%20and%20Technology%20Review.docx), 15 November 2026
- [Project scope v1.0](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Mezun_Bilgi_Sistemi_Proje_Kapsami.docx), 29 November 2026
- [Requirements traceability matrix](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Requirements_Traceability_Matrix.md), December 2026
- [OBS data contract, draft v0.1](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/OBS-Data-Contract.md), 22 December 2026
- [Sign-in, account recovery and role permissions](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Sign-in-Recovery-and-Role-Permissions.md), 22 December 2026
- [Browser checks of 21 December 2026](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Demo_Test_Results.md)
- [Acceptance scenario review](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Acceptance-Scenario-Review.md), 26 December 2026
- [Development and test environment](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/blob/main/Documents/Development-and-Test-Environment.md), December 2026
- [Prototype](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Alumni-Information-and-Management-System/tree/main/demo)

## Appendix A: Mandatory Project Report Supplement Form

The completed form is on the [Project Report Appendix](Project-Report-Appendix) page.
