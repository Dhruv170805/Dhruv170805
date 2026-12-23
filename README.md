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
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cards/snapshot-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cards/snapshot-light.svg" />
    <img src="./assets/cards/snapshot-dark.svg" alt="Developer Snapshot" width="820" />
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

<p align="center">
  <sub>
    <a href="https://github.com/Dhruv170805/17Bugs-Studio">17Bugs Studio</a> ·
    <a href="https://portfolio-delta-fawn-p7cwxkrlxn.vercel.app">Portfolio</a> ·
    <a href="https://github.com/Dhruv170805/17pay">17Pay Repo</a> ·
    <a href="https://github.com/Dhruv170805/money-tracker">17 Dhana Repo</a> ·
    <a href="https://github.com/Dhruv170805/restaurant-billing-app">17Dine Repo</a>
  </sub>
</p>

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

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cards/enterprise-grid-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cards/enterprise-grid-light.svg" />
    <img src="./assets/cards/enterprise-grid-dark.svg" alt="Enterprise Systems Matrix" width="820" />
  </picture>
</p>

<details>
<summary><strong>Standout engineering decisions — Enterprise Systems</strong></summary>

<br />

- **CoCab (CT-VMS):** Clean Architecture + boundary tests; Transactional Outbox events, in-memory dashboard caching, and optimistic concurrency to prevent double-allocation.
- **Field OS:** Android, iOS, Windows Desktop & Web from one Flutter codebase with offline SQLite sync, modular .NET 10 services, and SignalR updates.
- **Office Bell:** Multipart uploads up to 2 GB with automated 30-day rolling background cleanup across Web Admin, Employee PWA, and Windows WPF clients.
- **NGS License Management:** Offline hardware-locked license bundles (`AES-256` + `RSA-2048`) validated in both TypeScript/Node.js and Native Rust FFI.
- **NG VMS Enterprise:** Browser-edge face detection (`face-api.js`), MinIO storage, and OpenTelemetry + Prometheus + Grafana observability behind Caddy.

</details>

---

## Open Source

<p align="center">
  <a href="https://github.com/pawanbarbate/Mustro"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cards/card-mustro-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/cards/card-mustro-light.svg" /><img src="./assets/cards/card-mustro-dark.svg" alt="Mustro Open Source" width="820" /></picture></a>
</p>

<p align="center">
  <sub>
    <a href="https://github.com/pawanbarbate/Mustro">pawanbarbate/Mustro</a> ·
    Merged PRs: <a href="https://github.com/pawanbarbate/Mustro/pull/11">#11</a> · <a href="https://github.com/pawanbarbate/Mustro/pull/12">#12</a>
  </sub>
</p>

---

## More Projects

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cards/more-projects-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cards/more-projects-light.svg" />
    <img src="./assets/cards/more-projects-dark.svg" alt="More Projects" width="820" />
  </picture>
</p>

<p align="center">
  <sub>
    <strong>Batch Memory:</strong> <a href="https://batch-memory-2022-2026.vercel.app">Live</a> / <a href="https://github.com/Dhruv170805/batch-memory-2022-2026">Repo</a> &nbsp;·&nbsp;
    <strong>Assignment &amp; Notes:</strong> <a href="https://lasttimeassignment.in">Live</a> / <a href="https://github.com/Dhruv170805/assigment---notes">Repo</a> &nbsp;·&nbsp;
    <strong>Mind Gym:</strong> <a href="https://github.com/Dhruv170805/codegym">Repo</a> &nbsp;·&nbsp;
    <strong>T-M Wedding:</strong> <a href="https://dhruv170805.github.io/T-M/">Live</a> / <a href="https://github.com/Dhruv170805/T-M">Repo</a> &nbsp;·&nbsp;
    <strong>Irving Homes:</strong> <a href="https://github.com/Dhruv170805/real_estate">Repo</a>
  </sub>
</p>

<p align="center">
  <sub>Also on GitHub: <strong>AI-Image-Detective</strong> (JS) · <strong>MentorOSS</strong> (<a href="https://mentoross-two.vercel.app">Live</a>) · <strong>Car-Price-Predictor</strong> (ML) · <strong>Phone-private-server</strong> (JS) · <strong>Web-Scraping</strong> (Python / Selenium)</sub>
</p>

---

## Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cards/stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cards/stack-light.svg" />
    <img src="./assets/cards/stack-dark.svg" alt="Tech Stack" width="820" />
  </picture>
</p>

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
