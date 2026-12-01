# Senior Design Notebook (CS 5001)

**Student Name:** Jace Schubert  
**Email:** schubejb@mail.uc.edu  
**Project:** Smart Closet Mirror  
**Team:** Bull Riders (Arya Garg, Clare Hooper, Rehman Khalid, Jace Schubert)  
**Faculty Advisor:** Dr. Hrishikesh Bhide  
**Subsystem Ownership:** L4 Wardrobe Ingestion Service, L7 External Connectors, Session Authentication / Glue  
**Repository:** `/notebooks/schubert_notebook.md`  

---

## Weekly Engineering Logs

### Week 1: August 24 – August 30, 2026
- **What I worked on:** Initial course kickoff and team formation discussions with Rehman, Arya, and Clare. Discussed potential capstone concepts focusing on embedded systems, computer vision, and IoT. Drafted and submitted individual Professional Biography (Assignment 1) highlighting my systems programming background in C++, Python, and CAD development at Siemens.
- **Decisions made:** Formed Team "Bull Riders" with Rehman, Arya, and Clare; selected the smart mirror / interactive stylist concept as our primary proposal.
- **Blockers / Challenges:** Balancing hardware feasibility against the timeline; initial ambiguity around whether we would build the mirror chassis from scratch or repurpose existing hardware.
- **Hours spent:** 3.0 hours  

---

### Week 2: August 31 – September 6, 2026
- **What I worked on:** Collaborated on Team Contract and initial Project Description (Assignment 2). Outlined communication cadence (weekly team syncs on Tuesdays, advisor syncs on Thursdays), conflict resolution protocols, and code repository organization on GitHub. Defined high-level team roles based on skill strengths.
- **Decisions made:** Formally assigned my subsystem focus to L4 Wardrobe Ingestion & Data Persistence, L7 External API Connectors (weather/calendar), and user authentication/glue. Agreed to establish an Ubuntu-based local processing architecture to protect user privacy.
- **Blockers / Challenges:** Aligning different schedules for weekly lab work and determining shared storage for heavy CAD/video files.
- **Hours spent:** 3.5 hours  

---

### Week 3: September 7 – September 13, 2026
- **What I worked on:** Assignment 3 - Project Constraints Essay. Analyzed technical, economic, and legal constraints of repurposing a secondhand Gen 1 Lululemon Mirror versus building custom two-way glass. Researched Section 1201 DMCA restrictions regarding access-control circumvention and drafted our mitigation strategy (swapping the mainboard rather than jailbreaking proprietary firmware).
- **Decisions made:** Constrained all raw imagery to local, on-device volatile memory—zero cloud transmission of camera frames. Reusing the secondhand Mirror frame and display saved >$700 of our $200 out-of-pocket budget.
- **Blockers / Challenges:** Legal clarity around testing on non-team members; established that UC Institutional Review Board (IRB) review will be needed before any public testing.
- **Hours spent:** 3.5 hours  

---

### Week 4: September 14 – September 20, 2026
- **What I worked on:** Assignment 4 - User Stories and Use Cases. Authored requirements for wardrobe management (US-02) and private multi-user profile separation (US-05). Expanded UC-01 (Outfit Recommendation) and UC-02 (Decline Camera Capture) into formal Given/When/Then acceptance criteria.
- **Decisions made:** Defined clear boundaries for wardrobe item attributes (category, color, formality, weather rating). Required camera state to be explicitly reported and blocked from image capture unless explicit consent is confirmed.
- **Blockers / Challenges:** Resolving how to handle incomplete wardrobe inventories without generating nonsensical outfit recommendations or hallucinating missing items.
- **Hours spent:** 4.0 hours  

---

### Week 5: September 21 – September 27, 2026
- **What I worked on:** System High-Level Design (D0). Designed the architecture block diagram, mapping hardware layers to software daemons (L1 Capture through L8 Presentation). Defined subsystem interfaces I11 (Wardrobe Query), I12 (Item Mutation), and I14 (External Weather & Calendar Context).
- **Decisions made:** Separated the fast sensor/perception pipeline (L1–L3) from the slower business logic / network services (L4, L6, L7) using an asynchronous Redis message bus and local SQLite store to prevent UI hitching.
- **Blockers / Challenges:** Determining how to interface the Android 6 hardware platform of the Mirror with our external Ubuntu PC "brain" without creating network bottlenecks.
- **Hours spent:** 4.5 hours  

---

### Week 6: September 28 – October 4, 2026
- **What I worked on:** Detailed System Design, Part 1 (D1). Designed the relational database schema for L4 Wardrobe in SQLite, specifying entity relationships, primary keys, and foreign keys for clothing items, categories, color tags, and wear logs. Designed the REST API endpoint specifications for clothing ingestion.
- **Decisions made:** Selected SQLite over PostgreSQL for local storage to minimize daemon overhead and resource contention on the host machine. Defined JSON schemas for L7 external weather payload normalization (caching 60-minute forecasts locally).
- **Blockers / Challenges:** Defining a flexible attribute schema for clothing that accommodates diverse styles without overcomplicating database queries.
- **Hours spent:** 4.5 hours  

---

### Week 7: October 5 – October 11, 2026
- **What I worked on:** Detailed System Design, Part 2 (D2). Authored sequence flows and state machines for outfit generation and user session management. Mapped edge cases: weather service timeouts, duplicate garment uploads, and corrupted SQLite transactions. Participated in formal peer review with Austin Heiss.
- **Decisions made:** Implemented Austin Heiss's review feedback (PR-04) by placing a strict 3.5s timeout on the weather API call (I14d) with an immediate fallback to occasion-only recommendations to protect the 5s outfit display deadline.
- **Blockers / Challenges:** Designing PIN entry on a shared glass interface securely; decided to retain a randomized keypad layout and evaluate phone-based companion unlocking for future iterations.
- **Hours spent:** 4.5 hours  

---

### Week 8: October 12 – October 18, 2026
- **What I worked on:** Assignment 8 - Project Planning and Baselines. Built the detailed Work Breakdown Structure (WBS), task list (identifying tasks T11, T14, and T19 under my primary ownership), PERT effort estimation matrix, and project risk register.
- **Decisions made:** Committed to a 3-tier risk mitigation plan for external API dependencies (Open-Meteo, Google Calendar) by introducing offline mock providers for testing and graceful UI degradation in production.
- **Blockers / Challenges:** Accurately estimating hours for untested hardware integration tasks; used PERT weighted averages `(O + 4M + P) / 6` to account for uncertainty.
- **Hours spent:** 4.0 hours  

---

### Week 9: October 19 – October 25, 2026
- **What I worked on:** Requirements Reconciliation & Technical Specification. Authored Section 3 and Section 5 of the Technical Specification, establishing full bidirectional traceability between requirements (REQ-01 through REQ-14, NFR-01 through NFR-08) and design components.
- **Decisions made:** Mapped each wardrobe requirement to specific automated unit test cases and interface verification scripts to ensure no orphan requirements existed.
- **Blockers / Challenges:** Reconciling differences in component naming across early D0 drafts and the finalized D2 specification (e.g., standardizing "L4 Wardrobe" across all documents).
- **Hours spent:** 3.5 hours  

---

### Week 10: October 26 – November 1, 2026
- **What I worked on:** Test Plan Development (`Test_Plan.md`). Structured the verification and validation strategy for L4 Wardrobe REST endpoints and L7 Connector services. Authored test cases TC-04 (Wardrobe CRUD operations), TC-07 (Weather API timeout failover), and TC-11 (Authentication session invalidation).
- **Decisions made:** Set test criteria ensuring wardrobe database migrations execute cleanly from scratch and mock API servers simulate latency drops up to 10 seconds without crashing the core app.
- **Blockers / Challenges:** Structuring hardware-in-the-loop test criteria for camera capture consent that can be reliably automated in CI without a physical Kinect connected.
- **Hours spent:** 3.5 hours  

---

### Week 11: November 2 – November 8, 2026
- **What I worked on:** Ethics and Responsible-Use Statement. Co-authored the data privacy, ethical boundaries, and AI governance sections. Defined policies for on-device data retention, user consent revocation, and intellectual property attribution for third-party libraries (Kinect SDK, OpenCV, Redis).
- **Decisions made:** Explicitly prohibited persistent storage of unsegmented raw video feeds. Documented our ethical rationale for local execution over cloud APIs, accepting higher local compute costs to protect user dignity in private spaces.
- **Blockers / Challenges:** Addressing ethical concerns regarding body-sizing accuracy and fit verdicts (avoiding negative reinforcement or discriminatory bias in outfit scoring).
- **Hours spent:** 3.5 hours  

---

### Week 12: November 9 – November 15, 2026
- **What I worked on:** Final Design Presentation Preparation. Built the slide deck sections for subsystem architecture, data models, and risk management. Prepared the presentation run sheet, participated in dry-run rehearsals, and co-delivered the presentation to Dr. Bhide. Captured advisor feedback regarding expo demo fallbacks.
- **Decisions made:** Restructured the live demo sequence to prioritize a reliable recorded video fallback on the mirror glass if Wi-Fi or sensor hardware experiences interference at the expo.
- **Blockers / Challenges:** Condensing 70+ pages of detailed engineering specifications into an engaging, strictly timed 15-minute presentation.
- **Hours spent:** 4.5 hours  

---

### Week 13: November 16 – November 22, 2026
- **What I worked on:** Presentation Peer Reviews. Reviewed recorded presentations from three capstone teams (StreetSmart: Pothole Detection, Chess Blunder-Risk Analyzer, and Spinlog: Vinyl Tracker). Evaluated completeness, feasibility, clarity, and risks; formulated constructive technical critiques and submitted comments with my UC email.
- **Decisions made:** Focused critique on real-world edge cases (e.g., weather/lighting variations in pothole detection, time-control normalization in chess blunder analysis, and consumer value propositions in vinyl tracking).
- **Blockers / Challenges:** Analyzing technical trade-offs across wildly different project stacks (computer vision embedded boards vs. web ML baselines) within the peer rubric.
- **Hours spent:** 3.5 hours  

---

### Week 14: November 23 – December 2, 2026
- **What I worked on:** Assignment 14 Final Design Report Assembly. Reconciled all documentation across the repository, verified bidirectional traceability between requirements and test cases, validated README structure against the 10 official sections, compiled the individual design notebook, and completed the team and self-assessment.
- **Decisions made:** Tagged repository release commit `cs5001-final`. Exported high-fidelity PDF artifacts for Canvas submission.
- **Blockers / Challenges:** Performing final audit of repo hyperlinks and cross-referencing all task effort estimates against actual fall semester hours.
- **Hours spent:** 4.5 hours  

---

## Semester Effort Summary
- **Total Documented Hours:** **54.5 Hours**

### Summary Reflection Paragraph
This semester solidified the critical importance of rigorous front-end engineering design and systems architecture before committing to hardware purchases or writing implementation code. Taking ownership of the L4 Wardrobe ingestion service, L7 external connectors, and session authentication challenged me to translate high-level user stories into concrete database schemas, strict interface protocols, and resilient error-handling routines. Working closely with Rehman, Arya, and Clare demonstrated how clear module boundaries and detailed interface contracts prevent architectural drift and eliminate integration friction. Our decision to enforce 100% on-device processing and establish strict API timeout fallbacks reflects our team's commitment to building software that is both technically disciplined and respectful of user privacy. I enter the spring implementation phase with complete confidence in our architectural blueprint and look forward to bringing the Smart Closet Mirror to life.
