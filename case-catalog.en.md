# Digital project catalog · Dmitry Papish / ArtToSlipAway

[Русский](case-catalog.md) | **English** · [← Profile](README.en.md)

I create and develop my own digital products for creative businesses and education. My role covers defining requirements, designing client workflows, managing changes, acceptance and verifying results. I use AI tools for development, code preparation and testing.

This catalog distinguishes working products, public demonstrations and private pilots. Full production code, infrastructure settings, keys and user data are not published.

| Project | Status |
|---|---|
| ArtToSlipAway — website and CRM | Working platform |
| Tattoo Bot and Mini App | Working client channel |
| Tattoo Assistant | Isolated pilot |
| 3D gallery and AR | Working gallery; AR tested on iPhone |
| Clippy | Personal assistant, local client and Telegram version |
| Vkhod v dannye (Entry into Data) | Educational website and two open course levels |
| Control Center | Private working tool |
| ym2apple | Public offline example |
| TableDesk 0.1 | Local pilot |
| Getting into Data 3 — Analytics in 1C | Closed educational pilot; databases verified on Mac |

## 1. ArtToSlipAway — web platform and CRM

**Purpose:** bring a tattoo artist's portfolio, client inquiries, bookings, media and administrative work together in one product.

**Implementation:** website, protected administration area and client interface; FastAPI, PostgreSQL, Telegram and calendar integrations. Content planning and media management are part of the operational workflows. The artist remains involved in handling inquiries and confirming terms.

**Skills:** business workflow and interface design, relational data, APIs, access control, SEO, operations and regression checks.

[Website](https://arttoslipaway.art/) · [Technical case study](https://github.com/ArtToSlipAway/arttoslipaway-web-case-study)

```mermaid
flowchart LR
    V[Visitor] --> W[Web interface]
    W --> A[FastAPI]
    M[Tattoo artist] --> R[Protected admin panel]
    R --> A
    A --> D[(PostgreSQL)]
    A --> F[Media and portfolio]
    A <--> C[Calendar]
```

## 2. Tattoo Bot and Mini App

**Purpose:** give clients a clear Telegram journey from discovering the artist's work to submitting an inquiry, reducing manual messaging.

**Implementation:** menu covering inquiries, pricing, available dates, designs, completed work, artist information, certificates, contact and website access. Short and detailed questionnaires and calendar viewing; the artist makes the booking decision. The Python/aiogram Telegram bot integrates with the platform's client workflows.

**Skills:** conversational design, state sequencing, questionnaires, input validation, calendar integrations and UX testing.

[Tattoo Bot](https://t.me/ArtToSlipAwayBot)

```mermaid
flowchart LR
    U[Client] --> T[Telegram Bot]
    T --> N[Menu and questionnaire]
    T --> K[Calendar and Mini App]
    N --> R[CRM: inquiry]
    R --> M[Artist's decision]
    M --> C[Confirmed booking]
```

## 3. Tattoo Assistant — operational assistant for tattoo artists

**Purpose:** turn the booking and calendar workflow into a standalone product for tattoo artists and automate routine operations.

**Implementation:** tested isolated pilot based on Telegram workflows, using fictional clients, artists and calendar data. Booking states, overlapping time intervals, repeat requests, rescheduling and cancellation have been tested. PostgreSQL was used to check concurrent requests and test-data isolation. Commercial deployment and sales have not yet been confirmed.

**Skills:** process modelling, idempotency, conflict handling, data isolation and scenario testing.

```mermaid
flowchart LR
    U[Test client] --> P[Inquiry awaiting approval]
    P --> M[Artist's decision]
    M --> B[Availability check]
    B --> D[(Isolated database)]
    D --> C[Test calendar]
    B -- Conflict --> E[Rejection]
    C --> S[Reschedule or cancel]
```

## 4. Interactive 3D gallery and AR preview

**Purpose:** present physical art objects in three dimensions, let visitors inspect details and preview the work in a real-scale interior.

**Implementation:** models based on the artist's own photographs and dimensions, geometry, materials and textures, glTF/GLB and USDZ, and browser viewing with rotation and zoom. Surface and wall placement, fixed scale and visual lighting have been implemented for the Mask artwork. AR was physically tested by the author on iPhone; model detail continues to evolve. AR support depends on the device and browser.

**Skills:** spatial visualization, geometry, UV mapping and materials, 3D formats, dimension calibration, responsive interface design, and visual and technical checks.

[Mask gallery](https://arttoslipaway.art/projects/gizmos-new-06) · [AR preview](https://arttoslipaway.art/projects/gizmos-new-06/ar/)

```mermaid
flowchart LR
    P[Artist's photographs and dimensions] --> G[Geometry and UV]
    G --> T[Materials and calibration]
    T --> L[GLB and glTF]
    T --> U[USDZ]
    L --> W[Interactive 3D viewer]
    U --> Q[iPhone Quick Look]
```

## 5. Clippy — local personal AI assistant

**Purpose:** bring planning, tasks, context and authorized external tools together in a personal work assistant.

**Implementation:** a local macOS client for chat, tasks and work mode; a previously implemented Telegram interface using Python/aiogram, OpenAI API and tool calling, Google Calendar/Tasks integrations, SQLite memory, project and task management, and an HTTP gateway. A sanitized public demonstration of the Telegram assistant is available. The local client continues to evolve; the voice pipeline remains experimental.

**Skills:** AI assistant and interface design, API integrations, state management, operation confirmation, diagnostic and regression checks.

[Public demonstration](https://github.com/ArtToSlipAway/clippy-ai-assistant-demo)

```mermaid
flowchart LR
    U[User] --> M[Local macOS client]
    U --> T[Telegram interface]
    M --> A[Task and tool management]
    T --> A
    A --> L[LLM and authorized tools]
    L --> V{Operation type}
    V -- Read --> C[Calendar and Tasks]
    V -- Context --> S[(Memory)]
    V -- Sensitive write --> H[Confirmation]
    H --> C
```

## 6. Vkhod v dannye (Entry into Data) — educational product

**Purpose:** provide a beginner with a structured learning path from initial questions about data to independent practical exercises and preparation for selection processes.

**Implementation:** a dedicated website, two open course levels on Stepik, demonstration lessons and practical materials, and educational SQL and Excel case studies. The materials use SQL, Python/pandas, spreadsheets and the fundamentals of BI. Learning data and exercises are checked. This is an educational project, not a claim of commercial experience as a data analyst or a guarantee of employment.

**Skills:** instructional design, task formulation, foundational approaches to data analysis, SQL and data validation, educational case studies, web product management.

[Project website](https://vhodvdannye.ru/) · [First level](https://stepik.org/course/313129) · [Second level](https://stepik.org/course/313369)

```mermaid
flowchart LR
    S[Project website] --> K[Stepik]
    K --> L[Theory and examples]
    L --> P[SQL and data practice]
    P --> C[Checks and feedback]
    C --> F[Independent exercises]
```

## 7. Control Center — internal operations tool

**Purpose:** consolidate key operational signals for the owner of the digital products.

**Implementation:** a private dashboard for service status, operational checks, backup information and diagnostic results. Private server addresses, network routes, configurations and real data are not disclosed.

**Skills:** service maintenance, monitoring, backup verification, diagnostics and access control.

```mermaid
flowchart LR
    O[Owner] --> A[Protected dashboard]
    A --> H[Health checks]
    A --> B[Backup information]
    A --> S[Service status]
    H --> R[Summary and diagnostics]
    B --> R
    S --> R
```

## 8. ym2apple — music metadata matching

**Purpose:** explore a conservative approach to transferring a list of favorite tracks between music catalogs.

**Implementation:** title, artist and duration matching; ambiguous records are left for manual review and duplicate target identifiers are excluded. The minimal public Python example runs offline on fictional records, in dry-run mode only, and includes unittest tests. It contains no working authentication, music files or personal library; the full integration is being developed privately.

**Skills:** metadata normalization, deduplication, record matching, careful handling of ambiguity and automated testing.

[Public example](https://github.com/ArtToSlipAway/ym2apple)

```mermaid
flowchart LR
    Y[Fictional metadata] --> N[Normalization]
    N --> C[Candidate search]
    C --> S{Unambiguous match?}
    S -- Yes --> D[Target ID deduplication]
    S -- No --> R[Manual review]
    D --> P[Dry-run report]
    R --> P
```

## 9. TableDesk 0.1 — local spreadsheet processing pilot

**Purpose:** explore a local workflow for processing tabular exports and checking the output.

**Implementation:** a local pilot for structured-data processing using synthetic test exports. Commercial deployments, support for specific formats or processing scale are not publicly claimed.

**Skills:** structured spreadsheet workflows, data validation, test-scenario design and result verification.

```mermaid
flowchart LR
    I[Synthetic tabular export] --> L[Local TableDesk pilot]
    L --> V[Data processing and checks]
    V --> O[Verifiable result]
    T[Synthetic tests] --> L
```

## 10. Getting into Data 3 — Analytics in 1C

**Purpose:** teach learners to investigate reporting discrepancies, assess data quality and substantiate results using the training version of 1C.

**Implementation:** closed educational pilot: 18 lessons plus an introduction, 34 assessed exercises and five training databases. Practice covers documents, registers, queries and the Data Composition System (DCS), identifying causes of discrepancies and independently checking AI answers. All five databases were restored again on Mac; 150 result rows were compared with reference data. Manual interface and Windows checks remain incomplete; the course has not been published on Stepik.

**Skills:** data analysis and discrepancy diagnosis, checking document movements and registers, 1C queries, configuring DCS reports, test-data validation and critical verification of AI answers. This is an educational project, not a claim of commercial 1C development experience.

```mermaid
flowchart LR
    C[Educational case] --> B[Training 1C database]
    B --> D[Documents and registers]
    D --> Q[Queries and DCS]
    Q --> R[Report result]
    R --> V[Reference comparison]
    A[AI hypothesis] --> V
    V --> F[Evidence-based conclusion]
```

---

## Publication boundaries

The diagrams are high-level representations of user and technical workflows, not diagrams of production infrastructure. The public portfolio contains public links, sanitized case studies, synthetic examples and demonstrations. Working integrations, configurations, real user records and keys remain private.

