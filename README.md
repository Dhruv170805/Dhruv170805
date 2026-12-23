<p align="center">
  <img src="./assets/avatar.png" width="124" height="124" alt="Dhruv Patel — 17 Bugs" />
</p>

<h1 align="center">Dhruv Patel</h1>

<p align="center">
  <strong>Full-Stack Developer — Web, Desktop, Mobile &amp; Real-Time Systems</strong><br />
  <sub>Anand / Vadodara, Gujarat, India · Print Electronics Equipment Pvt. Ltd. · B.E. Computer Engineering (June 2026)</sub>
</p>

<p align="center">
  <a href="https://portfolio-delta-fawn-p7cwxkrlxn.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buttons/portfolio-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buttons/portfolio-light.svg" /><img src="./assets/buttons/portfolio-dark.svg" alt="Portfolio" height="32" /></picture></a> <a href="https://www.linkedin.com/in/dhruv-patel-3a3063266"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buttons/linkedin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buttons/linkedin-light.svg" /><img src="./assets/buttons/linkedin-dark.svg" alt="LinkedIn" height="32" /></picture></a> <a href="mailto:dhruvpatel2178@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buttons/email-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buttons/email-light.svg" /><img src="./assets/buttons/email-dark.svg" alt="Email" height="32" /></picture></a> <a href="https://github.com/Dhruv170805/17Bugs-Studio"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buttons/studio-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buttons/studio-light.svg" /><img src="./assets/buttons/studio-dark.svg" alt="17Bugs Studio" height="32" /></picture></a>
</p>

<p align="center">
  <sub>
    <a href="#featured-projects">Featured</a> &nbsp;·&nbsp;
    <a href="#enterprise-systems">Enterprise</a> &nbsp;·&nbsp;
    <a href="#open-source">Open Source</a> &nbsp;·&nbsp;
    <a href="#more-projects">More Projects</a> &nbsp;·&nbsp;
    <a href="#tech-stack">Stack</a> &nbsp;·&nbsp;
    <a href="#experience--education">Background</a>
  </sub>
</p>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stats-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stats-light.svg" />
    <img src="./assets/stats-dark.svg" alt="Developer Snapshot" width="820" />
  </picture>
</p>

I build full-stack web, desktop, and mobile systems end-to-end—from database schema design and offline-first sync to containerized deployment. Most of my recent work focuses on replacing manual enterprise workflows and shipping shared monorepo architectures.

---

## Featured Projects

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cards/featured-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cards/featured-header-light.svg" />
    <img src="./assets/cards/featured-header-dark.svg" alt="Featured Projects Header" width="820" />
  </picture><br />
  <a href="https://github.com/Dhruv170805/17Bugs-Studio"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cards/card-17bugs-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/cards/card-17bugs-light.svg" /><img src="./assets/cards/card-17bugs-dark.svg" alt="17Bugs Studio" width="820" /></picture></a><br />
  <a href="https://github.com/Dhruv170805/17pay"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cards/card-17pay-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/cards/card-17pay-light.svg" /><img src="./assets/cards/card-17pay-dark.svg" alt="17Pay" width="820" /></picture></a><br />
  <a href="https://money-tracker-phi-eight.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cards/card-dhana-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/cards/card-dhana-light.svg" /><img src="./assets/cards/card-dhana-dark.svg" alt="17 Dhana" width="820" /></picture></a><br />
  <a href="https://restaurant-billing-app-two.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cards/card-17dine-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/cards/card-17dine-light.svg" /><img src="./assets/cards/card-17dine-dark.svg" alt="17Dine" width="820" /></picture></a>
</p>

<sub>
  <strong>Quick Links:</strong>
  <a href="https://github.com/Dhruv170805/17Bugs-Studio">17Bugs Studio Repo</a> ·
  <a href="https://portfolio-delta-fawn-p7cwxkrlxn.vercel.app">Portfolio</a> ·
  <a href="https://github.com/Dhruv170805/17pay">17Pay Repo</a> ·
  <a href="https://github.com/Dhruv170805/money-tracker">17 Dhana Repo</a> ·
  <a href="https://github.com/Dhruv170805/restaurant-billing-app">17Dine Repo</a>
</sub>

<br /><br />

<details>
<summary><strong>Architecture notes — Featured Projects</strong></summary>

<br />

- **17Bugs Studio:** Orchestrates `17Bugs Portfolio` (QuickLook workspace, MDX journal & `/studio` Control Plane), `17Dine`, `Dhana`, `Biodata`, and `codegym` alongside shared `@repo/ui`, `@repo/motion`, `@repo/pay`, `@repo/utils`, and `@repo/tailwind-config` packages. Shared Node.js services handle XSS-safe document rendering (`17Docs`) and room-based Socket.IO event broadcasts (`17Realtime`).
- **17Pay:** Parses real-time UPI notifications via regex on Android, streams live payment states over Server-Sent Events (SSE), ships a typed `@repo/pay` SDK with unit/integration tests, and exposes post-quantum cryptography endpoints using `ML-DSA-65` signatures and `ML-KEM-768` key encapsulation via `@repo/utils/pqc`.
- **17 Dhana (धन):** Implements a 5-column Digital Bank Passbook with `TransactionRevision` audit history, dynamic AMFI SIP backfill with Newton-Raphson XIRR, Winsorized EWMA + median cashflow forecasting with custom SVG charts, and self-learning SMS/SIP matching (merchant memory + Naive Bayes) backed by PostgreSQL CI with Playwright E2E tests.
- **17Dine:** Combines real-time kitchen display updates via Socket.IO, multi-table order tracking, public QR menu pages, and ingredient-level recipe Bill of Materials (BOM) inventory deduction.

</details>

---

## Enterprise Systems

<img src="./assets/logos/print-electronics.png" alt="Print Electronics" height="20" align="middle" /> Internal production platforms architected and built at **Print Electronics Equipment Pvt. Ltd.** (Apr 2026 – Present).

- **CoCab (CT-VMS)** — Fleet booking, multi-tier approvals, live dispatch & offline driver ops  
  <sub>`.NET 10` · `React 19` · `SignalR` · `EF Core` · `Dapper` · `SQL Server` · `OpenIddict` · `MediatR`</sub>
- **Field OS** — Cross-platform field ops (Android, iOS, Windows, Web) with offline sync & GPS  
  <sub>`Flutter` · `Dart` · `Riverpod` · `SQLite` · `.NET 10` · `PostgreSQL` · `SignalR` · `Docker` · `FCM`</sub>
- **MedSync** — Occupational health, OPD clinical care, pharmacy inventory & statutory PDFs  
  <sub>`.NET 10` · `React 19` · `Ant Design` · `Zustand` · `SignalR` · `Dapper` · `SQL Server` · `SQLite`</sub>
- **Office Bell** — Workplace paging & 2 GB file dispatch across Web, PWA & Windows WPF  
  <sub>`.NET 10` · `SignalR` · `React 19` · `WPF` · `EF Core` · `SQLite` · `Redis` · `JWT`</sub>
- **NGS License Management** — Offline-first, hardware-locked software licensing (`AES-256` + `RSA-2048`)  
  <sub>`Next.js` · `NestJS` · `Prisma` · `MongoDB` · `Redis` · `RabbitMQ` · `Rust (FFI)` · `Docker`</sub>
- **NG VMS Enterprise** — Multi-tenant visitor management with edge biometrics (`face-api.js`) & telemetry  
  <sub>`Next.js` · `Express` · `MongoDB` · `Redis` · `Socket.IO` · `MinIO` · `Caddy` · `OTel` · `Grafana`</sub>
- **SLA & Gate Pass** — Leave/on-duty approvals, SLA tracking & QR-code gate pass verification  
  <sub>`Next.js` · `TanStack Query` · `Express` · `Prisma` · `SQL Server` · `Zod` · `Docker`</sub>
- **QuoteIT** — Proposal builder with exact `Decimal.js` pricing math & Vitest unit coverage  
  <sub>`Next.js` · `Prisma` · `SQL Server` · `Auth.js` · `React-PDF` · `Decimal.js` · `Docker`</sub>
- **NG Meal Planner** — Corporate meal reservations, multi-provider scheduling & billing analytics  
  <sub>`.NET 10` · `EF Core` · `SQL Server` · `React 19` · `TanStack Query` · `Zustand` · `Docker`</sub>
- **Enroll** — Multi-tenant biometric enrollment with `sharp` compression & EN/GU/HI i18n  
  <sub>`Node.js` · `Express` · `MongoDB` · `Sharp` · `JWT` · `Playwright` · `Docker`</sub>
- **ProCompress** — Client-side batch image compressor & 3:4 cropper (zero server uploads)  
  <sub>`React` · `TypeScript` · `Vite` · `Web Workers` · `IndexedDB` · `Docker` · `Nginx`</sub>
- **Digital Display** — Virtualized resource & operations display dashboard  
  <sub>`React` · `TypeScript` · `Node.js` · `MongoDB` · `Redis` · `Docker`</sub>

<details>
<summary><strong>Standout engineering decisions — Enterprise Systems</strong></summary>

<br />

- **CoCab (CT-VMS):** Structured with Clean Architecture and architectural boundary tests; uses Transactional Outbox event handling, in-memory dashboard caching, and optimistic concurrency control to prevent double-allocation of vehicles and drivers.
- **Field OS:** Ships Android, iOS, Windows Desktop, and Web from a single Flutter codebase with offline SQLite sync, modular .NET 10 domain services, and real-time SignalR updates.
- **Office Bell:** Handles multipart uploads up to 2 GB alongside automated 30-day rolling background storage cleanup across Web Admin, Employee PWA, and Windows WPF clients.
- **NGS License Management:** Generates encrypted, digitally signed offline license bundles validated client-side in both TypeScript/Node.js and Native Rust FFI.
- **NG VMS Enterprise:** Offloads face detection to the browser edge via `face-api.js`, stores media in MinIO, and ships full observability with OpenTelemetry, Prometheus, and Grafana behind Caddy.

</details>

---

## Open Source

- **[pawanbarbate/Mustro](https://github.com/pawanbarbate/Mustro)** — TypeScript Terminal Cockpit & DAG Boot TUI  
  Merged PRs **[#11](https://github.com/pawanbarbate/Mustro/pull/11)** & **[#12](https://github.com/pawanbarbate/Mustro/pull/12)**: Authored architecture and keybindings documentation (`README.md`), a codebase audit report (`AUDIT.md`), custom SVG brand assets (`mustro-cockpit.svg`, `mustro-banner.svg`, `mustro-icon.svg`), and updated the repository hero banner and `512×512` app icon.

---

## More Projects

- <img src="./assets/logos/batch-memory.svg" alt="Batch Memory" width="16" height="16" align="middle" /> **Batch Memory** — Multi-tenant batch archive CMS with custom `/site/[slug]` URLs, live CSS theming & Canvas 2D ID card export · [Live](https://batch-memory-2022-2026.vercel.app) · [Repo](https://github.com/Dhruv170805/batch-memory-2022-2026)
- **Assignment & Notes** — Academic portal with dynamic `upi://pay` links, UTR verification ledger & async DNS MX email validation · [Live](https://lasttimeassignment.in) · [Repo](https://github.com/Dhruv170805/assigment---notes)
- **Engineering Mind Gym** — Interactive CS platform with 8 tracks, an in-browser Virtual Filesystem (VFS) terminal & heap visualizers · [Repo](https://github.com/Dhruv170805/codegym)
- **Royal Gujarati Wedding (T-M)** — Interactive palace invitation portal, procedural SVG mandalas & Playwright + FFmpeg 1080×1920 reel pipeline · [Live](https://dhruv170805.github.io/T-M/) · [Repo](https://github.com/Dhruv170805/T-M)
- **Irving Homes** — 9-page luxury real estate portal with mortgage/tax amortization calculator & URL-persisted filters · [Repo](https://github.com/Dhruv170805/real_estate)
- <img src="./assets/logos/devfix.svg" alt="DevFix Techworks" width="16" height="16" align="middle" /> **DevFix Techworks** — Next.js 15 corporate service directory paired with an internal MongoDB CRM dashboard · <sub>Client Build</sub>

<sub>Also on GitHub: **AI-Image-Detective** (JS) · **MentorOSS** ([Live](https://mentoross-two.vercel.app)) · **Car-Price-Predictor** (ML) · **Phone-private-server** (JS) · **Web-Scraping / Table_data** (Python / Selenium)</sub>

---

## Tech Stack

- **Languages & UI:** TypeScript · JavaScript · C# (.NET 10) · Dart (Flutter) · Kotlin (Android) · Rust (FFI) · React 18/19 · Next.js 15/16 · NestJS · Tailwind CSS v4 · SQL
- **Backend & Real-Time:** Node.js · Express · ASP.NET Core · EF Core · Dapper · MediatR · SignalR · Socket.IO · Server-Sent Events (SSE) · RabbitMQ · REST · WebSockets
- **Data & Storage:** PostgreSQL · Microsoft SQL Server · MongoDB · SQLite · Prisma · Drizzle · Redis · Supabase · MinIO · IndexedDB
- **Cloud & Observability:** Docker · AWS · GCP · Caddy · Nginx · GitHub Actions · Jenkins · OpenTelemetry · Prometheus · Grafana · Linux
- **Architecture & Security:** Clean Architecture · pnpm / Turborepo · Vitest · Playwright · Zod v4 · RBAC · AES-256 · RSA-2048 · HMAC-SHA256 · ML-DSA-65 · ML-KEM-768

---

## Experience & Education

- **Full Stack Developer** — Print Electronics Equipment Pvt. Ltd. (Vadodara) · <sub>Apr 2026 – Present</sub>
- **Microsoft Elevate Program** — Microsoft / GTU (by Fice) — Azure, Data & Deployment · <sub>Jan 2026 – Mar 2026</sub>
- **AI/ML Intern** — Sparks To Ideas (Ahmedabad) · <sub>2024</sub>
- **Data Analyst Intern** — CSRBOX (Ahmedabad) · <sub>2024</sub>
- **B.E. Computer Engineering** — K.J. Institute of Engineering and Technology, GTU (CGPA 8.4/10) · <sub>2022 – June 2026</sub>

<sub>**Certifications:** AWS Solutions Architecture Job Simulation · Microsoft Elevate (Azure/Cloud) · IBM Get Started with Data · Database Administration (Skill India)</sub><br />
<sub>**Languages:** English (Professional) · Hindi (Professional) · Gujarati (Native)</sub>

---

<p align="center">
  <sub>Interested in discussing system architecture, full-stack roles, or collaborating on a project?</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dhruv-patel-3a3063266"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buttons/linkedin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buttons/linkedin-light.svg" /><img src="./assets/buttons/linkedin-dark.svg" alt="LinkedIn" height="32" /></picture></a> <a href="mailto:dhruvpatel2178@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/buttons/email-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/buttons/email-light.svg" /><img src="./assets/buttons/email-dark.svg" alt="Email" height="32" /></picture></a>
</p>
