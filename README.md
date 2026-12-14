# Reddy’s CareSuite

Reddy’s CareSuite is a light, role-aware hospital management workspace for Apollo and MediCover. It brings front desk work, clinical work, laboratory work, pharmacy, billing, stores and reports into one connected flow.

> **Prototype notice** This project uses fictional records for demonstrations. It is not approved for real patient care, real payments or production use.

## Open the working demo

| Demo | Address | Use |
| --- | --- | --- |
| Persistent local workspace | `http://127.0.0.1:4300` | Small starter dataset |
| Client presentation workspace | `http://127.0.0.1:4301` | Fresh, larger synthetic dataset |
| Online preview | [reddys-hms.vercel.app](https://reddys-hms.vercel.app/) | Frontend preview while its backend is connected |

Demo sign-in uses hospital **Apollo**, email `demo@demo.test` and password `HarborDemo!26`. The same account combines the available demonstration duties so a client can move through the full story quickly. Use fictional data only.

## The product in one picture

```mermaid
flowchart LR
    A[Sign in] --> B{Choose hospital}
    B --> C[Apollo]
    B --> D[MediCover]
    C --> E{Choose branch}
    D --> E
    E --> F[Central]
    E --> G[North]
    F --> H[Dashboard]
    G --> H
    H --> I[Patients]
    H --> J[Appointments]
    H --> K[OPD]
    H --> L[Laboratory]
    H --> M[Billing]
    H --> N[Pharmacy]
    H --> O[Admissions]
    H --> P[Stores and Purchases]
    H --> Q[Reports and Audit]
```

## A patient’s day

This is the short presentation path. Open each matching menu item in the demo while explaining the hand-off.

```mermaid
sequenceDiagram
    participant R as Reception
    participant D as Doctor
    participant L as Laboratory
    participant C as Cashier
    participant P as Pharmacy
    R->>R: Find or register patient
    R->>R: Book, walk in and check in
    R->>D: Call patient from queue
    D->>D: Record vitals and save notes
    D->>L: Order test
    L->>L: Collect sample and enter result
    L-->>D: Approve result and flag critical calls
    D->>C: Add consultation and test charges
    C->>C: Collect payment and close drawer
    C->>P: Patient needs medicine
    P->>P: Sell from the earliest eligible batch
```

## Services by area

<details>
<summary>Front desk and patient services</summary>

- Register a patient once and find the shared hospital record from either branch.
- Search by name or UHID, check duplicate warnings and open the patient profile.
- Book appointments, accept walk-ins, issue tokens, check in, call, reschedule and mark no-shows.
</details>

<details>
<summary>Clinical care and admissions</summary>

- Maintain doctor departments, consultation fees, visit length and working hours.
- Record vitals, BMI, consultation notes, diagnoses, prescriptions and advice.
- Keep signed notes protected. Corrections are added as amendments with a reason.
- Manage beds, admissions, rounds, transfers, discharge summaries and cleaning status.
</details>

<details>
<summary>Laboratory</summary>

- Move a test through ordered, collected, received, result entry, review and approval.
- Record result flags and keep a follow-up task for critical results until contact is recorded.
</details>

<details>
<summary>Pharmacy, billing and stores</summary>

- Receive medicine batches with expiry, rack, price and quantity.
- Use the earliest eligible expiry batch first and block sales when stock is insufficient.
- Create bills, collect cash, UPI, card or bank payments, split a payment, refund and close the drawer.
- Request supplies, approve purchase orders, receive goods, consume stock and move stock between stores.
</details>

<details>
<summary>Reports, administration and audit</summary>

- Filter operational lists, print records and export report data to Excel.
- Configure hospital details, create staff, choose roles and branches, and deactivate access.
- Review the event history for branch, account, action and time.
</details>

## Architecture

```mermaid
flowchart TB
    UI[React + Vite interface\nResponsive light UI] --> API[NestJS API\nPOST /api/v1]
    API --> AUTH[Session and role checks\nArgon2 + optional TOTP]
    API --> DOMAIN[Domain rules\nqueues, clinical records, stock, billing]
    DOMAIN --> DATA[(PGlite / PostgreSQL)]
    DOMAIN --> AUDIT[Additive event history]
    UI --> EXPORT[Print and Excel export]
    API --> TENANT[Hospital and branch scope]
    TENANT --> DATA
```

The local prototype uses PGlite for a simple self-contained run. A production version should use managed PostgreSQL, separate runtime credentials, backups, recovery testing, stronger role policies and a reviewed deployment configuration.

## Technology choices

| Layer | Choice | Why it is here |
| --- | --- | --- |
| Interface | React, Vite, TypeScript | Fast responsive screens with one shared type system |
| API | NestJS, Express adapter | Clear module boundary and server-side validation |
| Data | PGlite locally, PostgreSQL target | Easy local demonstration with a path to managed data |
| Authentication | Argon2 passwords, secure sessions, optional TOTP | Good baseline for the prototype |
| Exports | Browser print and ExcelJS | Useful client and department outputs |
| Verification | TypeScript checks, API scenarios, Playwright | Tests workflows and responsive layouts |

## Run it locally

Use Node 24 and npm from this directory.

```powershell
npm.cmd ci
npm.cmd run check
npm.cmd run build
npm.cmd test
npm.cmd start
```

Open `http://127.0.0.1:4300` after `npm.cmd start`.

For the client presentation dataset, run this in a second terminal.

```powershell
npm.cmd run build
npm.cmd run showcase
```

Then open `http://127.0.0.1:4301`. The showcase creates a fresh in-memory dataset. Stop it later with `npm.cmd run showcase:stop` or Ctrl+C. Stopping the showcase disposes of that temporary dataset and does not delete the persistent `.data` database.

## Guided client walkthrough

1. Sign in to Apollo and show the dashboard cards, queue, registrations chart and bed occupancy.
2. Open Patients, search for a fictional patient and show the duplicate warning before registering a new one.
3. Open Appointments, use Walk in, Check in and Call.
4. Open OPD, enter Vitals, save a draft, order a test and complete the note.
5. Open Laboratory and move the test through collection, receipt, result and approval.
6. Open Billing, collect a split payment and show the drawer total.
7. Open Pharmacy and receive a batch, then sell a fictional medicine.
8. Open Admissions, Stores, Purchases, Reports, Administration and Audit to show the remaining services.

## Chapter coverage

The project maps to all 15 chapters in the supplied hospital guide.

| Chapter | CareSuite area |
| --- | --- |
| 1 | Sign-in, branches, sessions and MFA enrollment |
| 2 | Dashboard, queues, trends, alerts and occupancy |
| 3 | Patient registration, search and shared identity |
| 4 | Appointments, walk-ins and queue actions |
| 5 | Doctors, fees, durations and hours |
| 6 | OPD, vitals, notes, prescriptions and amendments |
| 7 | Beds, admissions, rounds, transfers and discharge |
| 8 | Laboratory order, sample, result and approval flow |
| 9 | Pharmacy batches, expiry, FEFO and sales |
| 10 | Billing, split payments, refunds and drawer closing |
| 11 | Stores, requisitions, purchase orders and receipts |
| 12 | Filters, print and Excel export |
| 13 | Administration, staff, roles and audit |
| 14 | Connected patient-day demonstration and responsive layout |
| 15 | Tenant scope, role checks, sessions and additive history |

The current implementation is a prototype. The acceptance matrix in [docs/TRACEABILITY.md](docs/TRACEABILITY.md) records what is tested and what still needs work.

## Security and data boundaries

- The sample data is fictional and must stay fictional.
- Hospital and branch are carried through every operation.
- Passwords are hashed with Argon2. Sessions use random cookies and stored digests.
- Two-step sign-in can be enrolled in the account area.
- Signed notes, vitals and issued bills are treated as history. Corrections are additive.
- Real deployment still needs recovery codes, stronger MFA recovery, production TLS, managed secrets, read-audit coverage, backup restore tests, dependency review and a formal security review.

## Project documents

- [docs/SRS.md](docs/SRS.md) contains the full requirements baseline.
- [docs/TRACEABILITY.md](docs/TRACEABILITY.md) maps the 15 chapters to implementation and evidence.
- [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) records workflow scenarios and open items.
- [docs/DELIVERY.md](docs/DELIVERY.md) contains phases 0–13, release gates and Codex prompts.
- [Reddys-CareSuite.pdf](../Reddys-CareSuite.pdf) is the client-friendly visual guide when it is available beside the repository.

## Current status

The local connected prototype is ready for a synthetic client walkthrough. Cloud deployment, durable production data, backup recovery, real patient privacy controls and production acceptance remain open work. The Vercel preview currently serves the frontend while its API backend is being adapted.

