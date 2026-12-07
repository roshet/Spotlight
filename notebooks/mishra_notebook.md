# Design Notebook: Shashwat Mishra

**Project:** Spotlight  
**Team:** Shashwat Mishra, Rohan Shetty  
**Course:** CS5001 Senior Design, Fall 2026  
**Role:** Technical Lead, Backend Developer, System Architecture

## Week 1 (Aug 27 to Sep 2): Professional Biography

- **Worked on:** Prepared my professional biography and reviewed the expectations for the two-semester senior design project. Considered how to select a project that combined software engineering, system integration, and developer productivity.
- **Decisions:** Focus on a software development project with clear technical components and a feasible semester-long implementation scope.
- **Hours:** 2
- **Blockers:** The project topic and team structure still needed to be finalized.

## Week 2 (Sep 3 to Sep 9): Team Formation and Project Description 

- **Worked on:** Formed the project team with Rohan Shetty and developed the initial concept for Spotlight. Prepared project-description material and professional biographies for the repository. The repository was renamed Spotlight, and initial files were committed on September 9.
- **Decisions:** Build a developer productivity application that helps engineers access information distributed across software development tools. Begin with a two-person team and a limited prototype rather than the broader collection of features originally considered.
- **Hours:** 4
- **Blockers:** Needed to refine the project scope and identify a faculty advisor.

## Week 3 (Sep 10 to Sep 16): Advisor Selection and Project Scope 

- **Worked on:** Developed the project's purpose and goals and considered what would constitute a meaningful senior design deliverable. Contributed to defining the distinction between a full developer command center and a smaller engineering search application.
- **Decisions:** Focus Spotlight on a manageable MVP emphasizing retrieval of engineering context. Keep additional productivity features outside the initial implementation scope.
- **Hours:** 2
- **Blockers:** Advisor coordination and detailed scope definition remained open.

## Week 4 (Sep 17 to Sep 23): Constraints and Team Contract 

- **Worked on:** Considered the project's economic, professional, legal, and security constraints. Worked through responsibilities for backend development, frontend development, documentation, and coordination with Rohan.
- **Decisions:** Prefer a local-first architecture with no mandatory hosted infrastructure. Prioritize authorized, read-only integrations and protect confidential source data.
- **Hours:** 3
- **Blockers:** Balancing project ambition with the available development time for two students.

## Week 5 (Sep 24 to Sep 30): User Stories and Requirements 

- **Worked on:** Helped develop the stakeholder needs that became Spotlight's five main user stories. Considered the requirements for cross-source search, original source navigation, synchronization status, and confidential data protection.
- **Decisions:** Treat unified search and source verification as core features, with AI-assisted context generation as an optional enhancement. Include repository owners and maintainers as stakeholders affected by authorization and synchronization behavior.
- **Hours:** 3
- **Blockers:** Translating broad developer productivity goals into specific, measurable requirements.

## Week 6 (Oct 1 to Oct 7): D0 High-Level System Design 

- **Worked on:** Developed the proposed system architecture and component boundaries reflected in our D0 high-level design. Considered desktop-to-backend communication, source adapters, local indexing, access control, and AI integration.
- **Decisions:** Organize the system into seven components: C1 Desktop Interface, C2 Search Service, C3 Synchronization Service, C4 Source Adapters, C5 Access Control, C6 Local Index and State Store, and C7 AI Context Engine. Prefer a layered local application over independently deployed microservices.
- **Hours:** 4
- **Blockers:** Maintaining clear interfaces between components while limiting implementation complexity.

## Week 7 (Oct 8 to Oct 14): D1 Detailed Design

- **Worked on:** Developed the technical direction for the Search Service, local data model, and AI Context Engine. Considered SQLite schemas, normalized engineering records, full-text indexing, and the retrieval pipeline.
- **Decisions:** Use SQLite with FTS5 and BM25 relevance ranking. Represent records with source-qualified identifiers and explicit work-item references. Use retrieval-augmented generation instead of training a custom language model.
- **Hours:** 4
- **Blockers:** Selecting implementation details that would support both search performance and strict authorization.

## Week 8 (Oct 15 to Oct 21): D2 Behavior and Error Handling 

- **Worked on:** Developed detailed behavior for synchronization, source adapters, and access control. Considered error handling for expired credentials, interrupted synchronization, unavailable sources, and unauthorized access.
- **Decisions:** Use atomic synchronization so failed operations preserve previously indexed data. Require authorization checks before returning records and explicit consent before sending private context to an external AI provider.
- **Hours:** 3
- **Blockers:** Determining a practical policy for refreshing remote repository permissions.

## Week 9 (Oct 22 to Oct 28): Implementation Planning 

- **Worked on:** Helped translate the proposed architecture into development tasks, milestones, and ownership assignments. Considered technical dependencies between the database foundation, source adapters, synchronization, search, and AI features.
- **Decisions:** Divide the implementation into twelve primary tasks, with six assigned to each teammate. Take primary responsibility for access control, source adapters, synchronization, search, AI orchestration, and technical validation.
- **Hours:** 3
- **Blockers:** Estimating the integration effort before implementing an end-to-end prototype.

## Week 10 (Oct 29 to Nov 4): Requirements, Specification, and Test Planning 

- **Worked on:** Developed the technical requirements and proposed implementation approach for Spotlight. Considered local API boundaries, search behavior, data consistency, and measurable validation criteria.
- **Decisions:** Establish proposed acceptance targets of two seconds for searching 10,000 indexed records, sixty seconds for synchronizing 100 records, and thirty seconds for an AI answer or explicit failure. Ensure these remain proposed targets until measured.
- **Hours:** 5
- **Blockers:** Performance, security, and usability targets could not be experimentally validated before implementation.

## Week 11 (Nov 5 to Nov 11): Ethics and Responsible Use 

- **Worked on:** Prepared the ethical considerations surrounding private repositories, cloud AI processing, authentication, credential storage, licensing, and source authorization. The Ethics and Responsible-Use Statement was committed on November 11.
- **Decisions:** Keep integrations read-only, store credentials outside the indexed database, restrict external AI processing, and preserve ordinary search when AI is unavailable. Identify AI-assisted drafting and design support as work requiring human review and disclosure.
- **Hours:** 4
- **Blockers:** Exact provider policies, permission-refresh behavior, and dependency licensing still required verification.

## Week 12 (Nov 12 to Nov 18): Documentation Consolidation and Design Checkpoint 

- **Worked on:** Consolidated and committed the user stories, D0/D1/D2 documentation, requirements, technical specification, implementation plan, risk register, and test plan. A substantial group of these documents was committed on November 18 through my GitHub account. Worked with Rohan to align the project scope, component descriptions, and proposed Spring implementation milestones.
- **Decisions:** Retain Git and GitHub as the initial supported sources, use Go for backend services and SQLite for persistence, and separate the optional AI Context Engine from ordinary search. Maintain an approximately balanced planned workload of 219 hours for me and 208 hours for Rohan.
- **Hours:** 9
- **Blockers:** Several deliverables had accumulated near the design checkpoint, creating limited time for detailed cross-document review.

## Week 13 (Nov 19 to Nov 25): Final Presentation Preparation and Delivery 

- **Worked on:** Prepared to explain Spotlight's problem statement, architecture, technical stack, and project scope during the fall presentation. Worked with Rohan on the presentation content and the division of speaking responsibilities. We delivered our presentation to the instructor during the fall presentation period.
- **Decisions:** Emphasize the distinction between completed design documents and future implementation. Explain Spotlight as an engineering context retrieval application rather than another code-generation assistant.
- **Hours:** 3
- **Blockers:** The application had not yet been implemented, so performance and usability claims remained design targets.

## Week 14 (Nov 26 to Dec 2): Semester Review and Spring Readiness 

- **Worked on:** Reviewed the semester's architecture, documentation, implementation priorities, and remaining design risks. Considered the technical work required to move from a documented system to a functioning desktop application. Discussed the need to prepare development tooling and implementation tasks for Spring 2027.
- **Decisions:** Prioritize a working local application foundation, Git ingestion, and searchable engineering records before introducing AI-generated answers. Keep the initial implementation limited to the Spotlight MVP rather than expanding the project into a broader developer productivity platform.
- **Hours:** 6
- **Blockers:** Maintaining consistent progress and validating the architecture through working software remained the primary challenges.

---

**Total Hours (Weeks 1 to 14): 55**

**Summary.** My primary contribution to Spotlight during Fall 2026 was helping establish its technical direction, architecture, requirements, and implementation strategy. I focused particularly on the seven-component design, local-first data handling, full-text search, synchronization, access control, and optional RAG-based AI context generation. Rohan contributed to the project planning, documentation, user-facing application direction, and presentation, while we discussed decisions collaboratively. The biggest weakness in my process was inconsistent progress and leaving too much documentation work until the end of the semester. In CS5002, I intend to establish a consistent development workflow, maintain a current notebook, and validate our core architecture through an end-to-end prototype before expanding features.