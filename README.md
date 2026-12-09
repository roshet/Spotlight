# Spotlight: Final Design Report

**CS5001 Senior Design, Fall 2026 | University of Cincinnati**  
**Team:** Shashwat Mishra, Rohan Shetty  
**Faculty advisor:** Dr. Hrishikesh Vinayak Bhide  
**Repository:** https://github.com/roshet/Spotlight

This README is Spotlight's Fall Final Design Report. Each section summarizes the design work and links directly to its supporting documents. The application and its acceptance tests are planned for Spring 2027; design targets are not presented as measured results.

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

## 1. Team Names and Project Abstract

| Role | Name | Contact |
|---|---|---|
| Technical lead and backend developer | Shashwat Mishra | mishras8@mail.uc.edu |
| Project coordinator and software developer | Rohan Shetty | shettyrv@mail.uc.edu |
| Faculty advisor | Dr. Hrishikesh Vinayak Bhide | University of Cincinnati |

**Abstract (325 ASCII characters):**

Spotlight is a local-first desktop app that unifies search across authorized Git and GitHub records. It indexes commits, pull requests and issues in SQLite, provides original source links, and offers optional AI answers grounded in retrieved evidence. Read-only integrations and local storage prioritize security and privacy.

## 2. Project Description

Software developers often move between Git history, GitHub pull requests and issue trackers to reconstruct why a change was made. Spotlight addresses this fragmented workflow through a single-user, local-first desktop application. It imports only authorized, read-only engineering records into a searchable local index and helps developers find the original sources behind their work.

**Goal:** Unify authorized engineering context and generate grounded answers from retrieved records. The minimum product allows users to connect local Git and GitHub sources, synchronize commits/PRs/issues, search ranked records, follow original source references and inspect synchronization status. Optional retrieval-augmented generation (RAG) produces cited contextual answers without replacing conventional search.

**Design baseline:** Electron + React + TypeScript desktop client (C1); local Go HTTP/JSON backend; SQLite/FTS5 (C6) with BM25 search (C2); read-only local Git and GitHub adapters (C4); atomic sync (C3); local authorization and OS-vault credentials (C5); and optional local or explicitly permitted cloud model access (C7). This is a designed architecture, not a claim of deployed working software.

**MVP boundaries:** One user, one workstation, initially Git and GitHub only. Hosted team accounts, Slack/Jira/Teams integrations, source-writing agents, mandatory embeddings and model training are out of scope for the initial prototype.

**Full documents:** [Project Description](Project-Description.md) · [Team Contract](Team_Contract.md) · [Requirements Document](Requirements_Document.md) · [Technical Specification](Technical_Specification.md).

**Advisor:** Following Professor Justin Zhan's recommendation, the team shared the Spotlight proposal with Dr. Bhide. He accepted the faculty-advisor role, considered the proposed scope appropriate and offered online consultation during Fall, with in-person meetings possible in Spring. See [Meeting and Correspondence Notes](Meetings.md).

## 3. User Stories and Design Diagrams

### 3.1 User stories

| ID | Stakeholder | Need |
|---|---|---|
| US-01 | Software developer (primary) | Search authorized engineering records from multiple sources. |
| US-02 | Software developer (primary) | Navigate back to the original record and verify context. |
| US-03 | Engineering lead (secondary) | Connect related commits, pull requests and work-item references; optionally request cited context. |
| US-04 | Integration maintainer (secondary) | Understand sync state and diagnose failures without corrupting the index. |
| US-05 | Repository owner / security administrator (hidden) | Prevent the retrieval or external disclosure of unauthorized records. |

Full user stories, use cases and acceptance criteria: [User_Stories.md](User_Stories.md). Proposed AI acceptance criteria extend US-03; security gates remain mandatory whenever AI is enabled.

### 3.2 Design diagrams and notation

| Level | Supporting document | Scope |
|---|---|---|
| D0 | [High-Level System Design](Design_Diagrams/D0_High_Level_Design.md) | Seven components, external dependencies, interfaces I1–I15, decisions D0-01–09, search/sync/AI data flow. |
| D1 | [Detailed System Design](Design_Diagrams/D1_Detailed_Design.md) | SQLite data model, algorithm A1 authorized search, algorithm A2 bounded RAG, local API contracts. |
| D2 | [Detailed Behavioral Design](Design_Diagrams/D2_Detailed_Design.md) | Desktop, synchronization, adapter, access-control behavior; errors and edge cases. |
| Review | [Peer Design Review Notes](Design_Diagrams/Peer_Review_Notes.md) | Documented internal design issues, proposed responses and external review record. |

**Conventions:** D0 distinguishes internal components, external platforms and local storage; labeled arrows I1–I15 represent typed interface boundaries. D1 boxes are SQLite entities with primary/foreign keys and relationships; `RECORD_FTS` is the derived full-text index. D2 blue boxes indicate operations, gold diamonds decisions and red boxes failures. `REQ-`, `NFR-` and `CON-` refer to requirements; `TC-nn.m` refers to individual tests. Times are proposed acceptance targets until verified.

### 3.3 D0: High-level architecture

![Spotlight D0 seven-component block diagram](Design_Diagrams/D0_Block.png)

*Figure D0-1: The desktop UI uses local search, sync, access control and optional context generation; external Git/GitHub providers are read-only sources.*

![Spotlight D0 search and synchronization data flow](Design_Diagrams/D0_Data_Flow.png)

*Figure D0-2: Record retrieval, permission filtering and transactional indexing are separate paths.*

![Spotlight D0 AI context data flow](Design_Diagrams/D0_AI_Flow.png)

*Figure D0-3: Authorized local retrieval precedes bounded, consent-gated model generation.*

Editable originals: [Block](Design_Diagrams/D0_Block.drawio) · [Data Flow](Design_Diagrams/D0_Data_Flow.drawio) · [AI Flow](Design_Diagrams/D0_AI_Flow.drawio).

### 3.4 D1: Relational data model and algorithms

![Spotlight SQLite entity relationship diagram](Design_Diagrams/D1_Data_Model.png)

*Figure D1-1: Sources, canonical engineering records, work-item references and sync runs are held in SQLite. A derived FTS5 index supports keyword retrieval.*

`UNIQUE(source_id, external_id)` prevents duplicate source records. Work-item references model explicit relationships, and sync runs retain failure history independently of the last successful state. The key algorithms are **A1**, which authorizes, searches and deterministically ranks results with FTS5/BM25, and **A2**, which retrieves up to ten authorized records and validates citations for optional RAG. See [D1 design](Design_Diagrams/D1_Detailed_Design.md).

### 3.5 D2: Behavioral diagrams

![Spotlight D2 atomic synchronization lifecycle](Design_Diagrams/D2_Sync_Flow.png)

*Figure D2-1: C3 stages normalized records, checks permissions and commits indexed data and cursor atomically. Incomplete batches are rolled back.*

![Spotlight D2 authorization and AI access flow](Design_Diagrams/D2_Access_Flow.png)

*Figure D2-2: C5 denies unknown or stale source permissions and blocks external AI transmission without explicit consent and approved destination policy.*

D2 also defines UI behavior, source-adapter contracts, safe error responses, source configuration, logging and failure handling. See [D2 Detailed Design](Design_Diagrams/D2_Detailed_Design.md).

### 3.6 Components and responsibilities

| Component | Purpose | Lead for implementation |
|---|---|---|
| C1 Desktop Interface | Electron/React search interface, source setup, original navigation, status and AI consent. | Rohan |
| C2 Search Service | Authorized keyword retrieval, BM25 ranking and explicit work-item relationships. | Shashwat |
| C3 Synchronization Service | Incremental source ingestion, bounded batches, atomic commits and error status. | Shashwat |
| C4 Source Adapters | Normalize local Git commits/files and GitHub PR/issue records through read-only operations. | Shashwat |
| C5 Access Control | Session validation, source permission freshness, vault integration and model-egress authorization. | Shashwat |
| C6 Local Index and State Store | Canonical SQLite data, work-item references, sync metadata and FTS5 index. | Rohan |
| C7 AI Context Engine | Optional bounded evidence retrieval, model adapter, failure handling and citation validation. | Shashwat |

These are primary leads rather than exclusive contributors; integration, testing, writing and presentations are shared.

### 3.7 Requirements, technical specification and test plan

- [Requirements Document, version 0.1](Requirements_Document.md): 11 functional requirements (`REQ-01`–`REQ-11`), 9 non-functional requirements (`NFR-05`–`NFR-13`) and 4 constraints (`CON-01`–`CON-04`). Earlier `NFR-01`–`NFR-04` identifiers were retired and incorporated into constraints.
- [Technical Specification](Technical_Specification.md): implementation stack, local APIs, architecture boundaries, authorization and data model.
- [Test and Validation Plan](Test_Plan.md): 57 planned individual test cases in 24 groups, with fixture data, expected results, metrics, environment and schedule. All cases are **Not Run** in the Fall design record.

### 3.8 Requirements Traceability Matrix

This matrix maps every functional requirement, non-functional requirement, and constraint to its corresponding D0/D1/D2 design elements and planned test cases. Test identifiers refer to cases defined in [Test_Plan.md](Test_Plan.md).

| ID | Requirement Summary | Design Element / Interface | Test Cases |
|---|---|---|---|
| REQ-01 | Search and rank authorized engineering records from multiple sources | C2 search, C6 FTS5; D1 A1 / I2, I7, I8 | TC-01.1, TC-01.2, TC-01.3 |
| REQ-02 | Safely open original engineering records | C1 navigation, C5 access policy; D2 B1 / I11 | TC-02.1, TC-02.2, TC-02.3 |
| REQ-03 | Identify related commits and pull requests using shared work-item references | C2 relationship lookup, C6 WorkItemReference; D1 A1 | TC-03.1, TC-03.2 |
| REQ-04 | Synchronize sources and report synchronization status | C3 sync, C4 adapters, C6 transactions; D2 B2 / I3–I6 | TC-04.1, TC-04.2, TC-04.3 |
| REQ-05 | Prevent duplicate records during synchronization | C3 atomic update, C6 unique composite IDs; D1 store / D2 B2 | TC-05.1, TC-05.2 |
| REQ-06 | Report authentication failures while preserving indexed data | C3 failure handling, C4 API errors, C5 permissions; D2 B2–B4 | TC-06.1, TC-06.2, TC-06.3 |
| REQ-07 | Display an explicit message when no search results exist | C1 empty state, C2 search response; D2 B1 / I2 | TC-07.1, TC-07.2 |
| REQ-08 | Generate optional AI answers grounded in up to 10 authorized records | C7 A2 bounded RAG, C2 retrieval, C5 egress policy; D1 I12–I15 | TC-08.1, TC-08.2 |
| REQ-09 | Avoid model calls when relevant authorized evidence is unavailable | C7 no-context branch, C2 retrieval; D1 A2 / I13 | TC-09.1, TC-09.2 |
| REQ-10 | Reject generated answers containing missing or invalid citations | C7 citation membership check, C1 output; D1 A2 / I14 | TC-10.1, TC-10.2 |
| REQ-11 | Add, reconnect, and disable configured Git or GitHub sources | C1 source setup, C5 permission state, C6 metadata; D2 /api/v1/sources | TC-11.1, TC-11.2 |
| NFR-05 | Return matching records within 2 seconds for an index of 10,000 records | C2 FTS5/BM25, C6 read index; D1 A1 | TC-12.1, TC-12.2, TC-12.3 |
| NFR-06 | Synchronize 100 records within 60 seconds without duplicates | C3 bounded sync, C4 adapters, C6 atomic index; D2 B2 | TC-13.1, TC-13.2 |
| NFR-07 | Return an AI answer or explicit failure within 30 seconds | C7 model deadline and failure envelope; D1 A2 | TC-14.1, TC-14.2 |
| NFR-08 | Reject invalid sessions and exclude unauthorized or unverified records | C5 session/permission freshness, C2 filtering; D2 B4 | TC-15.1, TC-15.2, TC-15.3 |
| NFR-09 | Prevent cloud model requests without explicit consent and approved destination | C5 consent/destination gate, C7 model adapter; D0 I15 / D2 B4 | TC-16.1, TC-16.2, TC-16.3 |
| NFR-10 | Report index failures within 5 seconds without corrupting configuration | C2 error handling, C1 status, C6 index; D1 I2/I7 | TC-17.1, TC-17.2, TC-17.3 |
| NFR-11 | Enable at least 4 of 5 first-time users to search and open a record within 2 minutes | C1 desktop search and navigation; D2 B1 | TC-18.1, TC-18.2 |
| NFR-12 | Preserve ordinary search when the optional AI service is unavailable | C1 search state, C2 isolation, C7 optional provider; D2 B1 | TC-19.1, TC-19.2 |
| NFR-13 | Prevent plaintext credentials and sensitive content from appearing in storage or logs | C5 OS vault, C6 credentialRef, safe logging; D2 B4 | TC-20.1, TC-20.2, TC-20.3 |
| CON-01 | Economic: minimize infrastructure and operating costs | Local Electron/Go/SQLite deployment; D0-01 / D1 §6 | TC-21.1, TC-21.2 |
| CON-02 | Professional: maintain feasible scope and clear responsibilities | Two-person layered architecture, limited scope; D0-02 / planning | TC-22.1, TC-22.2 |
| CON-03 | Legal: respect repository authorization, API terms, and licensing | C4 authorized read adapters; D0-03 / D2 B3 | TC-23.1, TC-23.2 |
| CON-04 | Security: protect credentials, private records, and AI data transmission | C5 authorization, C4 read-only operations, C7 egress gate; D2 B3/B4 | TC-24.1, TC-24.2 |

**Coverage and reverse check:** All **24 of 24** active requirement and constraint IDs have a design mapping and at least one planned test case. All **57 of 57** individual test cases in the Test Plan are mapped to a requirement or constraint, and all seven components (C1–C7) appear in the matrix. No active requirements or planned tests are left unmapped.

## 4. Project Tasks and Timeline

**Source files:** [Task List](Tasklist.md) · [Implementation Plan](Planning/Implementation_Plan.md) · [Milestones](Planning/Milestones.csv) · [Effort Matrix](Planning/Effort_Matrix.csv) · [Timeline](Planning/Timeline.csv) · [Risk Register](Planning/Risk_Register.csv).

The implementation plan divides work into **12 tasks**, with six primary task leads per member and shared reviews. The **Spring 2027 planned task effort** is **427 hours**: Shashwat 219 hours (51.3%) and Rohan 208 hours (48.7%). These future task estimates are distinct from the Fall design notebook hours.

| Workstream | Primary owner | Intended outcome |
|---|---|---|
| Access control, Git/GitHub adapters, atomic sync | Shashwat | Safe and repeatable authorized ingestion. |
| Search service, AI context, technical validation | Shashwat | Ranked search, cited context and security/performance tests. |
| SQLite persistence and desktop interface | Rohan | Indexed records and usable desktop workflows. |
| Integration tests, documentation and Expo demo | Rohan | Validated end-to-end prototype and demonstration. |

| Proposed milestone | Date | Intended result |
|---|---|---|
| Local foundation | Jan 22, 2027 | Desktop shell, SQLite schema, local authentication. |
| Git/GitHub adapters | Feb 5, 2027 | Authorized source connectors and normalized fixtures. |
| Atomic synchronization | Feb 19, 2027 | Consistent imports, rollback and source status. |
| Search MVP | Mar 5, 2027 | Local keyword search, ranked results and navigation. |
| Optional AI context | Mar 26, 2027 | Bounded RAG with citations and permission checks. |
| Validation gate | Apr 9, 2027 | Timed and security-focused test evidence. |
| Final prototype | Apr 23, 2027 | Integrated desktop demonstration. |
| Project handoff | Apr 30, 2027 | Final documentation, project demonstration, and handoff materials. |

**Design-stage progress:** The repository includes the scoped problem statement, user stories, D0–D2 architecture, requirements, implementation plan, technical specification, test plan, ethics statement and presentation materials. Software functionality and performance metrics are Spring implementation and verification goals, not completed Fall demonstrations.

### 4.1 Spring readiness: highest-risk design choices

The most uncertain area is **authorization freshness for locally cached private engineering records**. D2 proposes a five-minute remote permission-freshness window and fail-closed behavior when verification is missing. Its trade-off is a bounded interval in which remote revocation may not yet be known. The initial Spring validation should test expired and revoked permissions, offline behavior, source disabling, consent denial and zero unauthorized external model requests.

Other risks include model latency on the available workstation, GitHub API rate limiting, interrupted ingestion, repository-license compliance and the Electron/backend startup lifecycle. The planned response is to implement a small vertical slice, execute fixture-based error tests before relying on external services, and validate the local-search workflow before enabling AI. The baseline technical specification selects Electron; Tauri remains a considered alternative rather than a second committed implementation.

## 5. ABET Concerns Essay

**Documents:** [Constraints Essay](Constraints_Essay.md) · [Ethics and Responsible-Use Statement](Ethics_Statement.md).

| Concern | Relevant constraint | Consequence for the design |
|---|---|---|
| Economic | CON-01 | Use embedded SQLite and a local Go backend to avoid mandatory infrastructure charges; an optional cloud model can incur separate costs. |
| Professional | CON-02 | A two-student project must use a constrained MVP, existing libraries, clear ownership, risk tracking and milestone reviews. |
| Legal | CON-03 | Only public or explicitly authorized repositories may be indexed, and API terms and third-party licensing must be respected. |
| Security | CON-04 | Read-only integration scopes, OS-protected credentials, authorization checks, local storage and consent before cloud AI egress. |

These constraints create trade-offs: local privacy over hosted collaboration; repeatable keyword retrieval over mandatory embeddings; and safe authorization failures over always showing stale cached records. The ethics statement also addresses ownership, privacy, license attribution and appropriate use of generative AI. The team's assessment of AI contributions and independent design decisions must accurately reflect its drafting process.

## 6. PPT Slideshow

Both draft and final presentation versions are preserved in editable PowerPoint and PDF formats:

- [Draft slide deck, PDF](Presentation/Spotlight_Presentation_Draft.pdf) and [PPTX](Presentation/Spotlight_Presentation_Draft.pptx).
- [Final slide deck, PDF](Presentation/Spotlight_Presentation_Final.pdf) and [PPTX](Presentation/Spotlight_Presentation_Final.pptx).
- [Speaker run sheet and proposed timing](Presentation/Run_Sheet.md).
- [Advisor presentation feedback record](Presentation/Advisor_Feedback.md).
- [Recorded Presentation video](https://mailuc-my.sharepoint.com/:v:/g/personal/mishras8_mail_uc_edu/IQCc0iNvDvSIRoqamXJlln7BAUgDx1uGc0IXTfsyF95W_RY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&amp;e=u59lUW)

## 7. Self-Assessment Essays

- [Shashwat Mishra, individual reflection](Self_Assessments/mishra_reflection.md)
- [Rohan Shetty's individual reflection](Self_Assessments/shetty_reflection.md)

The peer review and ratings from Team and Self Assessment are privately submitted on Canvas and are not included in this repository.

## 8. Professional Biographies

- [Shashwat Mishra](ProfessionalBiography/shashwat-mishra-bio.md), technical lead and backend developer.
- [Rohan Shetty](ProfessionalBiography/rohan-shetty-bio.md), project coordinator and desktop/database developer.

## 9. Budget

**Expenses to date: $0.** The team has not incurred any project-specific expenses during Fall 2026. Spotlight is designed to operate locally without mandatory paid infrastructure.

| Resource | Source | Cost |
|---|---|---|
| Development computers | Team members' existing laptops | No additional cost |
| Development tools | Go, Electron, React, TypeScript, SQLite | Free and open-source |
| Source control | GitHub | Free tier |
| Local AI inference | Ollama (optional) | No mandatory API fees |
| Cloud AI services | Optional future integration | Usage-based, if enabled |

No additional hardware has been purchased for the project. Future expenses, if any, will be documented during implementation.

The local-first architecture supports our goal of minimizing recurring infrastructure costs while keeping the project feasible for a two-person team.

## 10. Appendix

### 10.1 References

- [Electron](https://www.electronjs.org/docs/latest), [React](https://react.dev/), and [TypeScript](https://www.typescriptlang.org/docs/) for the desktop application.
- [Go](https://go.dev/doc/) for backend services.
- [SQLite](https://www.sqlite.org/docs.html) and [FTS5](https://www.sqlite.org/fts5.html) for local storage and search.
- [Git](https://git-scm.com/docs) and [GitHub REST API](https://docs.github.com/en/rest) for source integrations.
- [Ollama](https://docs.ollama.com/) for optional local AI inference.
- [Ethics and Responsible-Use Statement](Ethics_Statement.md).

### 10.2 Repository Links

- **Repository:** https://github.com/roshet/Spotlight
- **Commit history:** https://github.com/roshet/Spotlight/commits/main
- **Project documentation:** [Design Diagrams](Design_Diagrams/), [Planning](Planning/), [Presentation](Presentation/)
- **Individual work:** [Design Notebooks](notebooks/), [Self-Assessments](Self_Assessments/)

### 10.3 Meeting Notes

[Meetings.md](Meetings.md) summarizes the team's weekly informal discussions, design decisions, and advisor correspondence. Shashwat and Rohan coordinated regularly in person as teammates/roommates. Dr. Bhide approved the project scope and agreed to advise the team through email correspondence.

### 10.4 Evidence of Effort (45 Hours per Member)

| Member | Design Notebook | Hours, Weeks 1 to 14 |
|---|---|---|
| Shashwat Mishra | [mishra_notebook.md](notebooks/mishra_notebook.md) | 55 |
| Rohan Shetty | [shetty_notebook.md](notebooks/shetty_notebook.md) | 50 |

Hours are recorded in the individual design notebooks and supported by the [commit history](https://github.com/roshet/Spotlight/commits/main) and project documentation. Most design files were committed through Shashwat's account, including shared work completed with Rohan, so commit authorship alone does not reflect the complete division of contributions.

### 10.5 Document Versions

| Document | Revision | Last Commit | Traces To |
|---|---|---|---|
| Project Description | Initial | Sep 9, 2026 | Project proposal |
| Ethics Statement | Initial | Nov 11, 2026 | Constraints and responsible use |
| D0, D1, D2 Designs | Baseline | Nov 18, 2026 | User stories and architecture |
| Requirements and Test Plan | Initial | Nov 18, 2026 | User stories and technical specification |
| Technical Specification | Updated | Dec 7, 2026 | Requirements and D0–D2 |
| Presentation | Draft and Final | Dec 7, 2026 | Design documentation |
| Final Design Report (README) | Final | Dec 9, 2026 | All design documents |