# Sprint 3

**Purpose**

This page provides an overview of the final Sprint 3 deliverables for the Brevetto platform.

Sprint 3 focuses on completing and consolidating the final product, improving the user experience, documenting usability testing results, completing the user manual, and preparing the application for deployment.

The main objective is to deliver a functional, documented, and maintainable version of Brevetto.

---

**Sprint 3 Overview**

The Sprint 3 deliverables are organized into the following areas:

1. Business Case – Final Version
2. Usability Testing Results
3. User Manual
4. Application Deployment
5. Final Product Development
6. Automated Software Testing
7. Sprint Ceremonies and Project Management
8. Final Presentation

---

**1. Business Case**

This section contains the final version of the Brevetto business case.

It includes the technical and operational feasibility analysis, as well as the final conclusions regarding the project's viability.

**2. Usability Testing Results**

This section documents the usability testing process and its results.

The evaluation considers the interaction of two representative user profiles:

- Administrative personnel.
- Customers or tenants.

The documentation includes task completion, execution times, errors, assistance levels, user satisfaction, and usability improvement opportunities.

[Usability Testing Results – Sprint 3](Usability-Testing-Results-Sprint-3)

**Important:** The initial results document contains a simulated academic dataset, not evidence of real participant sessions.

**3. User Manual**

This section documents the main application functionalities and provides step-by-step instructions for administrative personnel and customers.

The user manual is also integrated into the application itself and is accessible at the `/ayuda` route.

**4. Application Deployment**

Brevetto is deployed on **Google Cloud Platform (GCP)** and is publicly accessible over HTTPS.

| | |
| :--- | :--- |
| **Public URL** | **https://35-237-79-146.sslip.io** |
| Cloud provider | Google Cloud Platform · Compute Engine |
| Deployment model | Single VM running Docker Compose (`docker-compose.prod.yml`) |
| Reverse proxy / TLS | Caddy, with automatic HTTPS certificates from Let's Encrypt |
| Step-by-step guide | [`deploy/README.md`](https://github.com/Ssanchezl3/BrevettoGCP/blob/main/deploy/README.md) |

_Deployment architecture_

A single Compute Engine VM runs all services as Docker containers. Only the **Caddy** reverse proxy exposes ports (80 and 443) to the internet; PostgreSQL, Redis, and the object storage service stay on Docker's internal network and are never reachable from outside.

```text
Internet ──HTTPS──► Caddy :443 ──┬── /api/*, /django-admin/*  ► Backend (Django + Gunicorn)
                                 ├── /brevetto-docs/*         ► Object storage (document downloads)
                                 └── everything else          ► Frontend (Next.js)

Backend ──► PostgreSQL 16 · Redis 7 · Object storage        Celery worker ──► Redis · Gemini API
```

Persistent data (database, uploaded documents, TLS certificates) is stored in Docker volumes that survive restarts and VM power cycles.

---

_Rubric: Deployment_

**Is the application correctly deployed on a public cloud?**

Yes. The application runs on a Google Cloud Platform Compute Engine virtual machine and is served publicly over HTTPS at **https://35-237-79-146.sslip.io**. All seven services (database, cache, object storage, backend API, Celery worker, frontend, and reverse proxy) run as Docker containers and have been verified healthy, including end-to-end login flows for both staff and customer portals.

**If the deployment is manual: is the process safe and resilient to errors?**

Brevetto uses a **manual, documented, and reproducible** deployment driven by Docker Compose. It is safe and resilient for the following reasons:

- **Reproducibility:** The entire stack is defined as code (`docker-compose.prod.yml`, `Dockerfile`, `Dockerfile.prod`, `Caddyfile`). Any deployment produces the same environment.
- **Validated before release:** The CI pipeline validates the production compose file, the Caddy configuration, and the production frontend image build on every change, so a broken deployment configuration is caught before it ships.
- **Secret safety:** Sensitive values live in `.env.prod`, which is excluded from version control (`.gitignore`). No secret is ever committed to the repository.
- **Automatic recovery:** Every container is declared with `restart: unless-stopped`, so services recover automatically after a crash or a VM reboot — no manual intervention is needed to bring the app back after a power cycle.
- **Self-healing startup:** On boot the backend automatically applies database migrations and ensures the storage bucket exists before serving traffic. A background task re-queues documents that get stuck in processing.
- **Network isolation:** Only the TLS proxy is exposed to the internet; the database, cache, and object storage are confined to the internal Docker network.
- **Backups:** The guide documents database dump/restore commands and recommends scheduled disk snapshots in GCP.
- **Troubleshooting:** `deploy/README.md` includes a dedicated "common problems" table mapping symptoms to causes and fixes.

**Is the process maintainable and scalable?**

- **Maintainable:** Infrastructure is fully described as code and documented end to end. Updating the deployment is a single `git pull && docker compose ... up -d --build`. Operational tasks (logs, backups, start/stop for cost control) are documented with ready-to-copy commands.
- **Scalable (within the single-VM model):** The backend runs multiple Gunicorn workers and the Celery worker can scale its concurrency; the VM can be resized vertically (larger machine type) without changing the architecture. The container-per-service design makes a future move to a managed/multi-node setup (e.g. managed database, horizontal scaling) straightforward.

---

_Rubric: Accessibility and Documentation_

**Is the application accessible from the internet?**

Yes. The application is publicly accessible over the internet at **https://35-237-79-146.sslip.io**, served over HTTPS with a valid Let's Encrypt certificate. It is reachable from any browser, with no VPN or special network access required. A static external IP keeps the public address stable across VM restarts.

**Is the deployment process documentation complete and clear?**

Yes. The deployment is documented at two levels:

- [`deploy/README.md`](https://github.com/Ssanchezl3/BrevettoGCP/blob/main/deploy/README.md) — a complete step-by-step guide covering VM creation (with `gcloud` commands), domain setup, environment variables, launching the stack, creating users, verification, operation, backups, starting/stopping the VM to save credits, and a troubleshooting table.
- The main [`README.md`](https://github.com/Ssanchezl3/BrevettoGCP/blob/main/README.md) — a summarized GCP deployment section plus access instructions per role (staff, customer portal, public filing).

The documentation was validated in practice: the application was deployed on GCP from scratch following these exact steps.

---

**5. Final Product Development**

This section documents the final implementation of the Brevetto MVP, including:

- Document registration.
- AI-assisted document classification.
- Human-in-the-Loop validation.
- Contract management.
- Customer portal.
- Customer requests management.
- Audit trail.
- User assistance.

**6. Automated Software Testing**

This section contains the automated testing strategy, test execution results, and corresponding evidence from the repository.

Brevetto runs a **continuous integration (CI) pipeline** (GitHub Actions) on every pull request and push to `main`, validating the three layers of the stack:

- **Frontend:** lint, TypeScript type-check, production build, and a dependency security audit.
- **Backend / Worker:** Ruff linting and formatting, mypy static typing, Django system checks, a migrations-consistency check, and the `pytest` suite with a minimum coverage threshold of 90%, plus a dependency audit.
- **Infrastructure:** validation of both Docker Compose files, the Caddy configuration, and the production frontend image build.

The pipeline must pass before any change can be merged into `main`.

**7. Project Management**

This section contains:

- Updated product backlog.
- Sprint completion status.
- Team agreements.
- Sprint ceremony records.
- Meeting minutes and supporting evidence.

**8. Final Presentation**

This section contains the final project presentation and the demonstration of the main application functionalities.

---

**Sprint 3 Goal**

Complete and consolidate the Brevetto platform by delivering its final MVP functionalities, documenting usability testing, preparing the user manual, reviewing the business case, and preparing the application for public deployment and final presentation.