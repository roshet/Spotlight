# Design Notebook: Rohan Shetty

**Project:** Spotlight  
**Team:** Shashwat Mishra, Rohan Shetty  
**Course:** CS5001 Senior Design, Fall 2026  
**Role:** Project Coordinator, Software Developer, Frontend and Planning

## Week 1 (Aug 27 to Sep 2): Course Preparation 

- **Worked on:** Reviewed the senior design course expectations and considered potential software development project areas. Discussed the possibility of developing a practical software tool with a defined user problem.
- **Decisions:** Pursue a software-focused capstone that would allow both team members to contribute to design, development, and validation.
- **Hours:** 2
- **Blockers:** Final project selection and team organization were still pending.

## Week 2 (Sep 3 to Sep 9): Team Formation and Repository Setup 

- **Worked on:** Formed the Spotlight team with Shashwat and participated in establishing the project repository. My GitHub account was used for the initial commit, repository setup, README corrections, and repository renaming on September 9. Contributed to the initial project description and team setup.
- **Decisions:** Use GitHub as the central repository for senior design artifacts. Establish a two-person team with shared responsibility for design and documentation.
- **Hours:** 4
- **Blockers:** Needed to refine the project's scope and identify a faculty advisor.

## Week 3 (Sep 10 to Sep 16): Project Goals and Advisor Coordination 

- **Worked on:** Discussed the project purpose, potential users, and expected deliverables with Shashwat. Considered how Spotlight could reduce the manual effort of finding information across developer tools.
- **Decisions:** Keep the user problem centered on finding and understanding related engineering records rather than developing a general-purpose coding assistant.
- **Hours:** 2
- **Blockers:** Faculty advisor coordination and scope refinement remained open.

## Week 4 (Sep 17 to Sep 23): Team Responsibilities and Constraints 

- **Worked on:** Participated in defining team responsibilities and discussing economic, security, legal, and scheduling constraints. Considered the implications of building a desktop application with a limited team.
- **Decisions:** Take primary responsibility for project coordination and contribute to the desktop interface, local data store, testing, and documentation. Support a local-first system without mandatory cloud hosting.
- **Hours:** 3
- **Blockers:** Balancing coursework deadlines with project planning.

## Week 5 (Sep 24 to Sep 30): User Stories and User Experience

- **Worked on:** Discussed the developer's expected workflow, including connecting sources, searching records, opening original results, and understanding synchronization status. Considered how these actions would be presented in a desktop interface.
- **Decisions:** Prioritize a straightforward interface with clear search results, source references, and visible failure states. Keep AI-assisted responses separate from ordinary search functionality.
- **Hours:** 3
- **Blockers:** The interface was still conceptual, so usability assumptions had not been tested.

## Week 6 (Oct 1 to Oct 7): High-Level Design and Desktop Architecture 

- **Worked on:** Contributed to discussions about how the desktop interface would interact with the backend, database, source adapters, and AI Context Engine. Reviewed the seven-component architecture from the perspective of frontend integration.
- **Decisions:** Use Electron with React and TypeScript as the proposed desktop application stack. Communicate with the local Go backend through well-defined interfaces rather than placing search logic directly in the UI.
- **Hours:** 3
- **Blockers:** Desktop process lifecycle, backend startup, and local API communication still required implementation testing.

## Week 7 (Oct 8 to Oct 14): Database and Interface Design 

- **Worked on:** Considered the structure of the SQLite database, normalized engineering records, synchronization history, and search results. Reviewed how data from the backend would be consumed and displayed in the desktop application.
- **Decisions:** Use a local SQLite store for engineering records and synchronization metadata. Display original source references with each result so users can verify the information.
- **Hours:** 3
- **Blockers:** The database schema and search API had not yet been implemented together.

## Week 8 (Oct 15 to Oct 21): Detailed Design and Failure States 

- **Worked on:** Discussed user-visible behavior for authorization failures, empty search results, unavailable integrations, and synchronization errors. Considered how the UI should distinguish between no results and a failed operation.
- **Decisions:** Provide clear status and error messages, preserve search availability when AI is disabled, and avoid silently ignoring failed synchronization attempts.
- **Hours:** 3
- **Blockers:** Exact frontend interaction patterns and usability expectations required validation.

## Week 9 (Oct 22 to Oct 28): Project Tasks and Timeline 

- **Worked on:** Worked with Shashwat on dividing the proposed development work into responsibilities and milestones. Considered dependencies between the database, desktop interface, integration tests, and final demonstration.
- **Decisions:** Use twelve primary implementation tasks, with six primary responsibilities assigned to each member. My areas of responsibility include the SQLite store, desktop interface, AI user interface, integration tests, documentation, and demo preparation.
- **Hours:** 3
- **Blockers:** Task estimates were based on the design rather than measurements from an implemented prototype.

## Week 10 (Oct 29 to Nov 4): Requirements and Test Planning 

- **Worked on:** Contributed to discussing the expected behaviors and validation strategy for the desktop interface, database operations, search results, and user workflows. Considered how test cases could demonstrate that features meet their requirements.
- **Decisions:** Validate the application using measurable acceptance criteria and integration tests, not just component-level functionality. Include failure cases for missing sources, unauthorized requests, and unavailable AI providers.
- **Hours:** 4
- **Blockers:** No working application was available for executing the proposed test cases.

## Week 11 (Nov 5 to Nov 11): Ethics and User Data Protection 

- **Worked on:** Discussed privacy, repository access, credential handling, and how external AI services could affect confidential engineering data. Reviewed the ethical implications of storing engineering context on a developer's workstation.
- **Decisions:** Support read-only integrations and require explicit authorization before external processing. Ensure users can still access normal search functionality without enabling AI.
- **Hours:** 3
- **Blockers:** Third-party provider policies and implementation-level security controls still required testing.

## Week 12 (Nov 12 to Nov 18): Design Documentation and Presentation Preparation 

- **Worked on:** Coordinated with Shashwat on the completion of the senior design documentation, including the implementation plan, requirements, technical design materials, and test plan. Contributed to preparing the presentation content and discussing how to explain the project to faculty. Many of these group documents were committed through Shashwat's account on November 18.
- **Decisions:** Present Spotlight as a design-stage application with a clearly defined Spring implementation plan. Emphasize the project scope, developer workflow, and division of team responsibilities.
- **Hours:** 7
- **Blockers:** Several assignments had accumulated toward the end of the semester, limiting the time available for revisions.

## Week 13 (Nov 19 to Nov 25): Fall Presentation 

- **Worked on:** Prepared for and participated in the team's live presentation. Presented the project constraints, progress, timeline, and implementation planning portions according to our agreed speaking arrangement. Helped explain the project and its expected Spring outcomes.
- **Decisions:** Keep the presentation focused on what had been designed and what still needed implementation. Describe the proposed Expo demonstration as a future goal rather than a completed prototype.
- **Hours:** 4
- **Blockers:** The implementation had not yet begun, so the presentation relied on architecture and planning rather than measured results.

## Week 14 (Nov 26 to Dec 2): Final Design Review and Spring Planning 

- **Worked on:** Reviewed the overall documentation and considered the development tasks needed for Spring 2027. Discussed priorities for the desktop interface, SQLite integration, project setup, and cross-component testing.
- **Decisions:** Prioritize an end-to-end application foundation before adding optional AI features. Use a shared task-tracking process and more structured check-ins during CS5002.
- **Hours:** 6
- **Blockers:** Converting the documented architecture into a tested application remained the major next step.

---

**Total Hours (Weeks 1 to 14): 50**

**Summary.** My main responsibilities during Fall 2026 involved project coordination, the desktop application and local database design direction, documentation, implementation planning, and the fall presentation. I worked with Shashwat on establishing Spotlight's scope and the proposed integration between the Electron frontend, Go backend, SQLite store, and optional AI Context Engine. We divided our future implementation work into twelve tasks with approximately balanced planned effort. This semester showed me that informal communication alone is not enough to maintain consistent progress and accurate documentation. In CS5002, I intend to track tasks more consistently, record our meetings and work hours as they occur, and focus on delivering a functioning end-to-end prototype early in the semester.