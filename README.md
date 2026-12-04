<img src="./assets/banner.svg" alt="Bharath Gopalsamy: business systems developer and application support. Currently Academic Services Assistant (Admissions) at St. Francis Xavier University. React, TypeScript, Node.js, Express, SQL, Power BI. Antigonish, Nova Scotia. Open to full-time roles in Canada." width="100%" />

**[Portfolio](https://bharathgopalsamy.vercel.app)** · **[Resume (PDF)](https://bharathgopalsamy.vercel.app/Bharath_Gopalsamy_Resume.pdf)** · **[LinkedIn](https://linkedin.com/in/bharathgopalsamy)** · **[Email](mailto:bharathgopalswamy09@gmail.com)** · **[Service Desk live demo](https://service-desk-ticketing-system.onrender.com)**

Most of what keeps an organization running isn't its public website. It's the service desk that triages a broken laptop, the form that turns a maintenance report into a work order, the records system an admissions team lives in, and the report a manager reads on Monday. That's where my experience sits:

- **Building** those systems: React and TypeScript interfaces, Node.js/Express APIs, SQL data models, validation and automated tests.
- **Supporting** them: reproducing reported issues, tracing API and state problems, regression checks, documenting fixes.
- **Working inside** them: at StFX Admissions I process applications and keep applicant records accurate in TargetX, a Salesforce-based CRM.

I'm looking for full-time roles as a **junior software developer, application or IT support analyst, or business systems analyst**, in Atlantic Canada, remote within Canada, or elsewhere in Canada for the right role.

---

## Projects

Complete, tested applications, each with an architecture doc and a development log.

### AccessGate: access requests and reviews

Who has access to what, who approved it, and is it still needed? An access request and review system of the kind banks, insurers and universities need for audits.

- Two-step approval (manager, then system owner); nobody can approve their own request
- Segregation-of-duties rules block conflicting access, such as creating and approving payments, including against pending requests
- Temporary access removed automatically by a nightly job
- Access reviews where managers keep or remove each person's access
- Append-only audit trail enforced by the database; CSV reports for auditors
- 40 automated tests against PostgreSQL in GitHub Actions, a Docker image build and an automated UI walkthrough

`Java 21` `Spring Boot 3` `Spring Security` `PostgreSQL` `Flyway` `JUnit 5` `Docker` · **[Source](https://github.com/bharathgopalswamy/accessgate)** · **[Architecture](https://github.com/bharathgopalswamy/accessgate/blob/main/docs/ARCHITECTURE.md)**

<a href="https://github.com/bharathgopalswamy/accessgate"><img src="https://raw.githubusercontent.com/bharathgopalswamy/accessgate/main/docs/screenshots/04-approvals.png" alt="AccessGate approvals queue with access requests waiting for a manager" width="720" /></a>

### DataSteward: CRM data-quality workbench

Validates, cleans and de-duplicates contact and applicant exports in the browser. Built around the record-accuracy work I do in admissions, using fictional demo data only.

- 16 validation rules for Canadian contact data (postal codes, phone numbers, ambiguous dates), with a quality score per record and for the dataset
- Safe one-click fixes; anything else waits for a person and can be edited inline
- Fuzzy duplicate detection with explainable scores (Jaro–Winkler, nicknames, Soundex blocking) and a merge editor
- Bulk merge of likely duplicates with a review step, editable rule profiles (JSON import/export), undo, and an append-only audit trail
- 127 automated tests, about 98% coverage of the core logic, GitHub Actions CI. No backend: data never leaves the browser

`React` `TypeScript` `Vite` `Vitest` · **[Source](https://github.com/bharathgopalswamy/datasteward)** · **[Architecture](https://github.com/bharathgopalswamy/datasteward/blob/main/docs/ARCHITECTURE.md)**

<a href="https://github.com/bharathgopalswamy/datasteward"><img src="https://raw.githubusercontent.com/bharathgopalswamy/datasteward/main/docs/screenshots/02-overview.png" alt="DataSteward overview: dataset quality score and issue counts by rule" width="720" /></a>

### Service Desk Ticketing System

An IT service desk modelled on how internal support teams handle incidents.

- Priority from impact × urgency (P1–P4), following the ITIL matrix approach
- Response and resolution SLA deadlines with breach detection
- Ticket workflow enforced on the server; every change kept in an audit trail
- SQL reporting: SLA compliance, breaches, average resolution time, volumes
- 39 automated tests, GitHub Actions CI, Docker image deployed on Render

`React` `Node.js` `Express` `SQLite` `Zod` `Docker` · **[Live demo](https://service-desk-ticketing-system.onrender.com)** · **[Source](https://github.com/bharathgopalswamy/service-desk-ticketing-system)** · **[Architecture](https://github.com/bharathgopalswamy/service-desk-ticketing-system/blob/main/docs/ARCHITECTURE.md)**

<a href="https://service-desk-ticketing-system.onrender.com"><img src="https://raw.githubusercontent.com/bharathgopalswamy/service-desk-ticketing-system/main/docs/screenshots/ticket-detail.png" alt="Ticket detail with priority, a breached SLA, workflow actions and the audit trail" width="720" /></a>

### MaintainIQ Intake

Turns plain-language maintenance reports into structured work requests. A person reviews every field before anything is submitted.

- Gemini API suggestions validated against a Zod schema; unknown fields stay blank and are flagged, never invented
- Deterministic safety rules (gas, fire, electrical) escalate priority independently of the AI
- Review audit: each field's AI suggestion next to the final value, marked Accepted or Changed
- JSON/CSV export with formula-injection protection; per-client rate limiting and request-ID logging
- 121 automated tests, GitHub Actions CI, two-stage Docker image

`React` `Express` `Gemini API` `Zod` `Vitest` `Docker` · **[Source](https://github.com/bharathgopalswamy/maintainiq-intake)** · **[Architecture](https://github.com/bharathgopalswamy/maintainiq-intake/blob/main/docs/ARCHITECTURE.md)**

<a href="https://github.com/bharathgopalswamy/maintainiq-intake"><img src="https://raw.githubusercontent.com/bharathgopalswamy/maintainiq-intake/main/docs/screenshots/03-verified-export.png" alt="Verified work request with the review audit and JSON/CSV export" width="720" /></a>

### More projects

| Project | What it does | Built with | Links |
|---|---|---|---|
| **Canadian Job Market Reality Check** | Analysis of 2,253 data-analyst job postings to see which skills employers ask for | Python, SQL, MySQL, Power BI | [Source](https://github.com/bharathgopalswamy/job-market-reality-check) |
| **Spotify Music Intelligence** | API to ETL to normalized MySQL to Power BI pipeline covering 10 albums and 124 tracks | Python, Spotipy, MySQL, Power BI | [Demo](https://spotify-music-intelligence-platform.vercel.app) · [Source](https://github.com/bharathgopalswamy/Spotify-Music-Intelligence-Platform) |
| **DermaCure** | Full-stack prototype with patient, doctor and admin roles and JWT authentication. Not clinically validated | React, Node.js, MongoDB, Docker | [Demo](https://derma-ai-psi.vercel.app) · [Source](https://github.com/bharathgopalswamy/DermaAI) |
| **HabitIQ** | TypeScript full-stack habit tracker with analytics dashboards | React, TypeScript, Node.js, MongoDB | [Demo](https://habitiq-blond.vercel.app) · [Source](https://github.com/bharathgopalswamy/smart-ai-habit-tracker) |

---

## Experience

| Dates | Role | Organization |
|---|---|---|
| Nov 2026 – present | **Academic Services Assistant (Admissions)**: applicant records in TargetX CRM, admissions reports, record validation and reconciliation | St. Francis Xavier University |
| Aug 2025 – May 2026 | **Website Coordinator & Technical Support**: raised a page's PageSpeed score from 32 to 93; fixed broken links and layout defects | StFX Students' Union |
| Jan 2025 – Jul 2026 | **Software Developer**: React and TypeScript features on REST APIs; defect investigation; regression testing | FirstLanguage Technologies |
| Jan 2024 – Jul 2024 | **Front-End Developer Intern**: reusable dashboard components; API and state defect tracing | FirstLanguage Technologies |
| May 2023 – Nov 2023 | **React Developer Intern**: responsive forms, tables and dashboards; REST API integration | Banao Technologies |

Master of Applied Computer Science, St. Francis Xavier University (2026) · Bachelor of Engineering, Computer Science, Anna University (2024)

---

## How I work

- **Business rules are tested.** Priority, SLA, validation and workflow logic have unit tests; APIs are tested end to end; UIs with React Testing Library.
- **CI on every change.** Lint, type-check, tests and build on every push and pull request.
- **Decisions are written down.** Each main project has an `ARCHITECTURE.md` and a `DEVLOG.md`.
- **Validate on the server, guide in the UI.** The interface only offers valid actions; the API still enforces them.
- **Open about tooling.** I use AI pair-programming on portfolio projects. I set the requirements, review every pull request and can explain each design decision.

## Skills

| Area | Tools |
|---|---|
| Application development | Java, Spring Boot, React, TypeScript, JavaScript, Node.js, Express, REST APIs, Zod |
| Data and reporting | SQL, PostgreSQL, MySQL, SQLite, MongoDB, Python, Excel, Power BI, data validation and cleaning |
| Quality and support | Vitest, Jest, React Testing Library, Supertest, Postman, regression testing, ITIL fundamentals |
| Delivery and business tools | Git, GitHub Actions, Docker, Vercel, Render, TargetX CRM, Microsoft Teams, SharePoint |

## Now building

- **AccessGate v0.2:** connectors that apply approved access to a directory, and an admin screen for systems and rules
- **DataSteward:** processing files over 10,000 rows in the background, and a browser smoke test in CI
- **Service Desk v0.3:** SLA clock that pauses while a ticket is On Hold, logins with requester, agent and lead roles, business-hours SLA
