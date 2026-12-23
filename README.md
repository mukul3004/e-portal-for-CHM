# e-Portal for Facilitating Case Management Hearing (CMH) of Various Types of Cases

[![CI/CD Pipeline](https://github.com/mukul3004/e-portal-for-CHM/actions/workflows/ci.yml/badge.svg)](https://github.com/mukul3004/e-portal-for-CHM/actions/workflows/ci.yml)
[![PyTest Status](https://img.shields.io/badge/PyTest-43%20Passed-brightgreen)](https://github.com/mukul3004/e-portal-for-CHM)
[![Vite Build](https://img.shields.io/badge/Vite%208.3-Compiled%20Clean-blue)](https://github.com/mukul3004/e-portal-for-CHM)
[![Git Branching](https://img.shields.io/badge/Git%20Workflow-Main%20%7C%20Develop%20%7C%20Feature-orange)](https://github.com/mukul3004/e-portal-for-CHM)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-Multi--Party-333333?logo=webrtc&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?logo=nginx&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20%7C%20bcrypt-000000?logo=jsonwebtokens&logoColor=white)

> **Specialized Judicial Workflow Platform under Order XV-A of the Code of Civil Procedure (CPC) & Commercial Courts Act, 2015**

**Department of Computer Science & Engineering, SVIIT, SVVV, Indore**  
**Course:** Major Project (2025–2026) | **Course Code:** `BTCS706N` | **Team ID:** `SVVV-CSE-2026-MP-14`  
**Project Guide:** Prof. Shweta Pandey  

**Team Members:**
1. **Mukul Bhamgare** - *Team Lead & Full-Stack Architect*
2. **Rashi Kashiv** - *Frontend & UI/UX Specialist*
3. **Sakshi Singh** - *Backend & Database Engineer*
4. **Kanishk** - *QA & Compliance Analyst*

---

## 🏛️ Executive Summary

The **Case Management Hearing (CMH) e-Portal** modernizes judicial administration for Indian commercial and civil court proceedings under **Order XV-A of the Code of Civil Procedure (CPC)** (inserted by the Commercial Courts Act, 2015).

Traditional commercial litigation in India is often plagued by procedural delays, trial date clashes for advocates across multiple benches, and unfocused trials. The CMH e-Portal addresses these bottlenecks by:
1. **Accelerating Admissions & Denials (Rule 1)**: Automated digital matrix to isolate admitted facts from contentious issues prior to trial.
2. **Clash-Free Multi-Bench Scheduling (Rule 2)**: Real-time advocate and courtroom conflict resolution engine.
3. **Structured Case Management Orders (Rule 3)**: Formats binding discovery timetables, witness quotas, and trial timelines with cryptographic SHA-256 integrity.
4. **Real Indian Case Intelligence**: Sourced exclusively from genuine Indian judicial databases (Indian Kanoon, eCourts India, NJDG, High Court of MP - Indore Bench).

---

## 🚀 Key Implemented Features

### 1. Admissions & Denials Matrix (Order XV-A Rule 1 CPC)
* Structured table of factual averments categorized by Plaint Paragraph, Averment Text, Plaintiff Initial Position, and Defendant Response.
* Interactive verification controls: `ADMITTED`, `DENIED`, `NOT_ADMITTED_WANT_OF_KNOWLEDGE`.
* Live Readiness Score calculation and state-locking mechanism before judicial hearing.

### 2. WebRTC Multi-Party Virtual Courtroom
* **Live Video & Audio Conferencing**: Integrated WebRTC hearing room directly within the portal, featuring real-time camera and microphone streaming with active speaker detection.
* **Judicial Admittance & Bench Controls**: Hon'ble Judge and Court Master wield sovereign authority to admit counsel from waiting lobbies or eject attendees, ensuring judicial decorum.
* **High-Definition Screen Sharing**: Facilitates live electronic evidence presentation, plaint inspection, and discovery reviews during active virtual arguments.
* **Split Judicial Docket Dock**: Simultaneously review case files, framed issues, and previous orders in an integrated side-drawer without leaving the video stream.

### 3. Conflict-Free Hearing Scheduler & Gazetted Holiday Engine (Order XV-A Rule 2 CPC)
* **Statutory Role Authority**: Strict RBAC enforcing that only authorized Court Masters / Registry Officers can fix, adjourn, or modify hearing schedules.
* **Gazetted Court Holiday Detection**: Built-in statutory calendar validating scheduled dates against official High Court of MP and District Court non-working days.
* **Advocate & Courtroom Clash Resolution**: Real-time multi-bench collision detection preventing advocate double-booking across physical and virtual court halls.
* **Interactive Material Time Picker**: Smooth 12-hour radial clock picker for rapid, error-free hearing slot reservation.

### 4. Enforceable Case Management Order (CMO) Sheet (Order XV-A Rule 3 CPC)
* Summary of undisputed facts, framed judicial issues, and strict witness quotas (Plaintiff & Defendant).
* Binding discovery and cross-examination timetables dynamically tailored across 5 dispute classes.
* RFC 5545 iCalendar (`.ics`) compliance deadline exports for advocate legal diaries (Google Calendar, Apple Calendar, Outlook sync).
* Certified Section 65B Indian Evidence Act electronic copy downloads and print-to-PDF court decree formatting.
* Judicial Class-3 DSC cryptographic e-Mudhra token signing and Court Registry sealing.
* SHA-256 cryptographic seal with live scannable QR verification stub matching eCourts portal authenticity.

### 5. MP Cyber Treasury e-Challan & Dynamic UPI QR Integration
* Real-time court fee calculation and automated registry defect notices for stamp duty deficits.
* **Live Dynamic UPI QR Code**: Instant UPI / BharatQR generation for rapid court fee deposits.
* **Section 65B Certified Treasury Receipts**: Official downloadable e-Challan payment receipt stamped with Treasury Reference Number (CRN) and CIN.

### 6. Comprehensive Case Dossier & 16-Digit CNR Search
* Real-time search by Case Title or 16-character eCourts CNR number (e.g., `MPHC010045212024`).
* Step-by-step judicial timeline milestone tracker (Filing $\to$ Pleadings $\to$ Admissions $\to$ CMH Hearing $\to$ CMO Sealed).
* Live dynamic date auto-syncing preserving relative realistic timelines.

### 7. Multi-Role Judicial Persona Switcher
* **Hon\'ble Commercial Court Judge**: Issue CMOs, frame issues, adjudicate admissions, govern virtual courtroom proceedings.
* **Plaintiff Counsel**: Submit averments, upload Plaint with SHA-256 integrity, argue in virtual hearings, propose dates.
* **Defendant Counsel**: Respond to admissions, submit Written Statement of Defence, attend virtual bench sessions.
* **Court Master / Clerk**: Sole statutory authority to schedule hearings, verify bench availability, and manage calendar dockets.
* **Public / Litigant View**: Docket status, certified court orders, fee payment receipts, and case feed.

---

## 📋 8-Point Enhancement Roadmap (Sprint 2 & 3)

1. **AI Document Feature Extraction**: Automated extraction of Dates, What Happened, and Legal Reasoning ("Why") from uploaded commercial plaints and orders.
2. **16-Digit CNR & Case Search**: Fast lookup with validation matching Indian eCourts alphanumeric format.
3. **Multi-Role RBAC**: Granular permissions for Judges, Advocates, Registry Clerks, and Citizens.
4. **Multiple Case Categories**:
   * Commercial Disputes (Commercial Courts Act, 2015)
   * Civil Suits (Order XV-A CPC)
   * Cheque Bounce (Sec 138, Negotiable Instruments Act, 1881)
   * Arbitration & Conciliation Petitions (1996 Act)
   * High-Value Commercial Contract Suits
5. **Headline-Driven Case Newsfeed**: Real-time judicial updates and case summaries presented in high-readability cards.
6. **Citizen/Client Sorting**: Browse cases filtered by "Trending" (public interest / high valuation) and "Dates" (recent filing / next hearing).
7. **100+ Real Indian Court Cases Dataset**: Verified corpus sourced strictly from Indian Kanoon, eCourts Services, and MP High Court records.
8. **Structured e-Filing Workflow**: Guided multi-step docket lodgment with fee validation and exhibit checksums.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite 8.3, Lucide Icons, `qrcode`, Custom Judicial Dark/Light Theme |
| **Backend** | FastAPI (Python 3.11+ / 3.13), Uvicorn, Pydantic v2 |
| **Real-Time** | WebRTC (multi-party audio/video courtroom & screen sharing) |
| **Database & ORM** | SQLite 3 (MySQL-ready via PyMySQL), SQLAlchemy 2.0 ORM |
| **Security & Auth** | JWT (`PyJWT`, HS256) RBAC, `bcrypt` (`passlib`), `cryptography`, SHA-256 sealing |
| **DevOps & CI/CD** | Docker, Docker Compose, Nginx reverse proxy, GitHub Actions, Flake8, Render blueprint |
| **Testing** | PyTest (`pytest-cov`), FastAPI TestClient, Starlette (`oxlint` on frontend) |

---

## 🐳 1-Command Docker Deployment (Production & Evaluation)

The portal provides production-grade Docker containerization for instant, zero-configuration evaluation:

```bash
# Clone and start with Docker Compose
git clone https://github.com/mukul3004/e-portal-for-CHM.git
cd e-portal-for-CHM
docker compose up --build -d
```

* **Frontend Web Portal**: [http://localhost](http://localhost) (or [http://localhost:5173](http://localhost:5173))
* **FastAPI Backend & Swagger**: [http://localhost:8000/docs](http://localhost:8000/docs)
* **System Health Check**: [http://localhost:8000/health](http://localhost:8000/health)

---

## 💻 Local Manual Setup & Quickstart

### Prerequisites
* Python 3.11+
* Node.js 18+ & npm

### 1. Clone Repository
```bash
git clone https://github.com/mukul3004/e-portal-for-CHM.git
cd e-portal-for-CHM
```

### 2. Backend Setup
```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run backend server (FastAPI + Uvicorn)
python run.py
```
* Backend API runs on: `http://localhost:8000`
* Swagger Interactive Docs: `http://localhost:8000/docs`

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
* Frontend runs on: `http://localhost:5173`

### 4. Running Backend Automated Tests
```bash
source .venv/bin/activate
PYTHONPATH=. pytest backend/tests/ -v
```

---

## 📁 Repository Directory Layout

```
case-management-eportal/
├── README.md                                  <- Project Overview & Setup Instructions
├── requirements.txt                           <- Python dependencies
├── run.py                                     <- Backend entrypoint script
├── cmh_portal.db                              <- Local development SQLite database
├── backend/
│   ├── app/
│   │   ├── main.py                            <- FastAPI application instance & routing
│   │   ├── config.py                          <- Environment & JWT settings
│   │   ├── database.py                        <- SQLAlchemy engine & session factory
│   │   ├── models/                            <- SQLAlchemy ORM models (Case, User, CMO, etc.)
│   │   ├── schemas/                           <- Pydantic validation schemas
│   │   ├── patterns/                          <- GoF Design Patterns (Singleton, Factory, Strategy)
│   │   ├── routers/                           <- API endpoints (cases, admissions, schedule, echallan, notifications, patterns)
│   │   ├── security/                          <- JWT authentication & password hashing
│   │   └── services/                          <- Clash detection, calendar, & admissions engine
│   └── tests/                                 <- Pytest test suite (43 passing test cases)
│       ├── test_api.py                        <- Core REST API, docket & CMO tests (8 tests)
│       ├── test_court_calendar.py             <- Statutory holidays, scheduling authority RBAC (6 tests)
│       ├── test_patterns.py                   <- GoF Singleton, Factory, Strategy validation (20 tests)
│       └── test_virtual_meeting_admittance.py <- WebRTC courtroom admittance & security (9 tests)
├── frontend/
│   ├── src/
│   │   ├── App.jsx                            <- Interactive Judicial Single-Page App
│   │   ├── App.css                            <- Judicial component styling
│   │   ├── components/                        <- Specialized Judicial UI components
│   │   │   ├── VirtualCourtroomModal.jsx      <- WebRTC multi-party video conferencing
│   │   │   ├── CourtCalendarView.jsx          <- Gazetted holiday calendar & bench scheduler
│   │   │   ├── EChallanPaymentModal.jsx       <- Dynamic UPI QR payment dialog
│   │   │   ├── EChallanReceiptModal.jsx       <- Certified Section 65B Treasury receipt
│   │   │   ├── MaterialTimePicker.jsx         <- Interactive radial clock time picker
│   │   │   └── QRCodeImage.jsx                <- Scannable QR code generator for orders
│   │   ├── utils/                             <- Date & time picker utilities
│   │   ├── index.css                          <- Typography & base tokens
│   │   └── main.jsx                           <- React DOM entry point
│   └── package.json                           <- Node.js dependencies & scripts
├── docs/                                      <- Academic final project report, synopsis, review paper, specifications
│   ├── Final_Major_Project_Report_BTCS706N.md <- Complete academic project report
│   ├── Printable_Project_Report.html          <- Print-ready A4 project report document
│   ├── Design_Patterns_Specification.md       <- GoF design patterns architecture
│   └── Jira_Sprint_and_Backlog_Specification.md <- Agile 6-sprint backlog mapping
└── diagrams/                                  <- Complete 7-tier UML diagrams (PlantUML & Markdown)
```

---

## 🏛️ Comprehensive UML Architecture Specification (SVVV Phase 2 & 3)

The project includes complete PlantUML source code (`.puml`), high-resolution images (`.png` / `.svg`), and interactive Mermaid Markdown documentation (`.md`) covering all 7 standard UML structural and behavioral views:

| # | UML Diagram Type | High-Res Visuals | PlantUML Source | Markdown & Spec | Focus & Statutory Scope |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Activity Diagram** | [PNG](diagrams/Activity_Diagram.png) / [SVG](diagrams/Activity_Diagram.svg) | [Source](diagrams/Activity_Diagram.puml) | [Activity_Diagram.md](diagrams/Activity_Diagram.md) | Order XV-A pre-trial lifecycle, 120-day default forfeiture, discovery daemons |
| 2 | **Sequence Diagram** | [PNG](diagrams/Sequence_Diagram.png) / [SVG](diagrams/Sequence_Diagram.svg) | [Source](diagrams/Sequence_Diagram.puml) | [Sequence_Diagram.md](diagrams/Sequence_Diagram.md) | Advocate admissions -> MP Cyber Treasury fee check -> Clash check -> CMO decree |
| 3 | **Class Diagram** | [PNG](diagrams/Class_Diagram.png) / [SVG](diagrams/Class_Diagram.svg) | [Source](diagrams/Class_Diagram.puml) | [Class_Diagram.md](diagrams/Class_Diagram.md) | Domain entities, OOP inheritance, encapsulation, and database ORM mappings |
| 4 | **Component Diagram** | [PNG](diagrams/Component_Diagram.png) / [SVG](diagrams/Component_Diagram.svg) | [Source](diagrams/Component_Diagram.puml) | [Component_Diagram.md](diagrams/Component_Diagram.md) | 5-tier decoupled micro-architecture (Presentation, Gateway, Business, Storage, External) |
| 5 | **Deployment Diagram** | [PNG](diagrams/Deployment_Diagram.png) / [SVG](diagrams/Deployment_Diagram.svg) | [Source](diagrams/Deployment_Diagram.puml) | [Deployment_Diagram.md](diagrams/Deployment_Diagram.md) | Physical node topologies, Uvicorn ASGI, SQLite WAL/MySQL, Cyber Treasury & NJDG gateways |
| 6 | **Package Diagram** | [PNG](diagrams/Package_Diagram.png) / [SVG](diagrams/Package_Diagram.svg) | [Source](diagrams/Package_Diagram.puml) | [Package_Diagram.md](diagrams/Package_Diagram.md) | Modular package structure of `backend.app` (`models`, `schemas`, `services`, `routers`, `security`, `patterns`) & `frontend` |
| 7 | **Object Diagram** | [PNG](diagrams/Object_Diagram.png) / [SVG](diagrams/Object_Diagram.svg) | [Source](diagrams/Object_Diagram.puml) | [Object_Diagram.md](diagrams/Object_Diagram.md) | Live runtime object snapshot of Suit `COMM_SUIT_301_2026` in Indore Commercial Court |

---

## 🧩 Gang of Four (GoF) Design Patterns Architecture

The codebase incorporates formal **Gang of Four (GoF) Design Patterns** in `backend/app/patterns/` to fulfill the **SVVV B.Tech CSE Semester-VII Major Project (BTCS706N)** rubric:

### 1. Creational: Singleton Pattern (`backend/app/patterns/singleton.py`)
* **`JudicialVaultSingleton`**:
  * **Pattern**: Double-checked locking thread-safe Singleton (`threading.Lock()`).
  * **Responsibility**: Central authority for SHA-256 digital docket verification, tamper-evident document seals, and immutable audit trails across concurrent ASGI worker threads.
* **`DatabaseConnectionPoolSingleton`**:
  * **Responsibility**: Guarantees a single SQLAlchemy Engine instance and session factory pool, eliminating thread-pool leaks and SQLite database contention.

### 2. Creational: Factory Method / Abstract Factory Pattern (`backend/app/patterns/factory.py`)
* **`CaseManagementDecree` (Abstract Product)** & **`CMODecreeFactory` (Abstract Creator)**:
  * **Responsibility**: Standardized Order XV-A Rule 2 CPC statutory decree construction. Subclasses dynamically formulate discovery timetables, framed issues, and strict witness caps according to the case category:
    * **`CommercialDecreeFactory`**: Commercial Courts Act 2015 strict 4-stage timetable (15d / 30d / 45d / 60d), witness quota: 2.
    * **`ChequeBounceDecreeFactory`**: Section 138 Negotiable Instruments Act fast-track schedule (7d bank memo, 14d notice, 28d cross-examination), witness quota: 1.
    * **`SummarySuitDecreeFactory`**: Order XXXVII CPC leave to defend and deposit schedule (10d / 21d), witness quota: 1.
    * **`ArbitrationDecreeFactory`**: Sections 34 & 36 Arbitration and Conciliation Act (30d record-based review), witness quota: 0.
    * **`GeneralCivilDecreeFactory`**: Standard Order XV-A Rules 1–5 civil procedure, witness quota: 3.
  * **`DecreeFactoryProvider`**: Central registry and dispatcher resolving case categories to specialized concrete factories.

### 3. Behavioral: Strategy Pattern (`backend/app/patterns/strategy.py`)
* **`SchedulingStrategy` (Abstract Strategy)** & **`ClashDetectionContext` (Context)**:
  * **Responsibility**: Decouples the advocate and courtroom collision-detection algorithms from the calendar scheduler, enabling runtime hot-swapping:
    * **`StrictBenchSlottingStrategy`**: Zero-tolerance physical court hall and counsel non-overlap policy.
    * **`FlexibleBufferSlottingStrategy`**: Enforces a 15-minute inter-courtroom transit buffer preventing advocate exhaustion across expansive district court complexes.
    * **`VirtualHybridSlottingStrategy`**: E-Courts VC Link mode where courtroom physical collisions are waived, while advocate personal clashes remain strictly enforced.

> [!TIP]
> **Interactive Swagger API Endpoints**: Test the GoF pattern implementations directly at `http://localhost:8000/docs#/GoF_Design_Patterns` (`/api/v1/patterns/catalog`, `/singleton/vault-status`, `/factory/cmo-preview`, `/strategy/simulate-clash`).

---

## 🧪 Automated Testing & Code Coverage Report

The platform is fortified with 43 comprehensive PyTest test cases across 4 specialized test suites covering API security, RBAC, Order XV-A statutory workflows, WebRTC meeting admittance, and GoF patterns:

```bash
# Run complete test suite with coverage report
PYTHONPATH=. pytest backend/tests/ -v --cov=backend/app --cov-report=term --cov-report=html:htmlcov
```

* **Test Suites & Results**: 43/43 Tests Passed (100% Pass Rate).
  * **`test_api.py` (8 tests)**: Core case management API, filing, averment matrix, and statutory CMO generation.
  * **`test_court_calendar.py` (6 tests)**: Gazetted court holidays, Court Master scheduling authority RBAC, and conflict resolution.
  * **`test_patterns.py` (20 tests)**: Gang of Four (GoF) Singleton, Factory Method, and Strategy pattern validation.
  * **`test_virtual_meeting_admittance.py` (9 tests)**: WebRTC room authorization, judicial bench admittance control, and participant security.
* **Code Coverage**: Comprehensive line and branch coverage across models, schemas, routers, patterns, and services.
* **Interactive Coverage Report**: After running the command above, open the generated `htmlcov/index.html` locally in your browser.

---

## ⚠️ Academic Prototype Disclaimer

This application is an **academic engineering prototype** developed for the B.Tech CSE Major Project (`BTCS706N`) at SVIIT, SVVV, Indore. It is **not affiliated with, endorsed by, or connected to** the High Court of Madhya Pradesh, eCourts Services, MP Cyber Treasury, or the Government of India. Demo accounts, docket analytics, UPI/e-Challan receipts, and e-Mudhra Class-3 DSC signing are simulated locally for demonstration and testing purposes. For production deployment, override `JWT_SECRET_KEY` and `DATABASE_URL` via environment variables rather than using local development defaults.

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## ⚖️ Legal & Statutory Framework
* **Code of Civil Procedure, 1908 (CPC)**: Order XV-A (Case Management Hearing).
* **Commercial Courts Act, 2015**: Sections 2(1)(c), 15, and 16.
* **Information Technology Act, 2000**: Section 65B (Admissibility of electronic records and digital certificates).

