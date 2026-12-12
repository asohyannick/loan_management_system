# 💰 Loan Management System

> A modern, secure and AI-assisted **Loan Management Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Originate, approve, disburse, collect, restructure and report on every loan, all on one auditable ledger. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

The Loan Management System manages the full life of a loan for a bank, microfinance institution, cooperative or fintech lender: borrowers, products, applications, approvals, disbursement, repayment schedules, interest, penalties, collections, restructuring, write-off and provisioning. It replaces spreadsheets and paper files with a single, auditable and secure platform, for one lender or several.

Every loan has a **repayment schedule** and an **append-only transaction history**: money is never overwritten, only added to or reversed. 📒

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages lenders, roles and settings |
| 🏢 **Lender Admin** | Manages branches, staff, products, rates, limits and reports |
| 📈 **Loan Officer** | Registers borrowers, takes applications, collects documents and assesses affordability |
| ⚖️ **Credit Approver** | Approves, rejects or conditions applications within a delegated limit |
| 📞 **Collections Officer** | Follows up arrears, records promises to pay and manages recovery |
| 🧮 **Accountant** | Reviews postings, reconciles payments, manages provisions and closes periods |
| 🕵️ **Auditor** | Read-only access to loans, approvals and audit logs |
| 🧑 **Borrower** | Applies for loans, views schedules and balances, and repays |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵 (borrowers only, never staff)
- [ ] Borrower registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `LENDER_ADMIN`, `LOAN_OFFICER`, `CREDIT_APPROVER`, `COLLECTIONS_OFFICER`, `ACCOUNTANT`, `AUDITOR`, `BORROWER`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (staff see **only their lender and branch**, a borrower sees **only their own loans**)
- [ ] **Maker-checker (four-eyes)**: nobody approves their own application or change 👀
- [ ] Strict **lender isolation**: no lender can read another lender's data 🧱
- [ ] 2FA mandatory for staff, account lock after repeated failed logins, logout and token revocation

### 🪪 2. Borrowers & KYC
- [ ] Individual, business and group borrowers
- [ ] Unique **borrower number**
- [ ] Identity documents, proof of address, income proof and photo (object storage) 🖼️
- [ ] Employment, income, expenses and existing debts
- [ ] Borrower **risk rating** and periodic KYC review
- [ ] Sanctions and politically exposed person (PEP) screening
- [ ] Consent records, including consent for credit bureau checks
- [ ] Duplicate detection and bulk import/export (CSV / Excel)

### 🏷️ 3. Loan Products
- [ ] Configurable products: personal, business, salary advance, asset finance, group, overdraft
- [ ] Interest method: **flat** or **reducing balance**, with rate, tenor and amount limits
- [ ] Repayment frequency: weekly, bi-weekly, monthly
- [ ] Grace period and moratorium options
- [ ] Fees: processing, insurance, early settlement and late fees, with taxes
- [ ] Eligibility rules (age, income, minimum history)
- [ ] Product versioning: changing a product never alters existing loans

### 📝 4. Applications & Origination
- [ ] Applications from the branch, the portal or a mobile app
- [ ] Document checklist per product
- [ ] Status: `DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED / REJECTED → DISBURSED`
- [ ] **Affordability assessment** from income, expenses and existing debts
- [ ] Scoring rules and optional credit bureau checks (future)
- [ ] A recorded **reason for every decision** ⚖️
- [ ] Loan offer with a clear cost summary and effective rate
- [ ] Counter-offers and application expiry

### ✅ 5. Approval Workflow
- [ ] Multi-level approval by amount and product
- [ ] Delegated approval limits per role and user
- [ ] Conditions precedent before disbursement (documents, collateral, insurance)
- [ ] Approval and rejection notes, kept permanently
- [ ] Segregation of duties: the creator can never be the approver
- [ ] Escalation of overdue approvals

### 🔒 6. Collateral & Guarantors
- [ ] Collateral register: type, value, valuation date, owner and documents
- [ ] Lien and release tracking
- [ ] Guarantor details, consent and exposure
- [ ] Insurance on collateral with expiry reminders ⏰
- [ ] Collateral coverage ratios

### 💸 7. Disbursement
- [ ] Disbursement to a bank account, mobile money or cash
- [ ] **One disbursement per loan**, enforced by the system 🚫
- [ ] Fees and insurance deducted or financed, as configured
- [ ] Automatic **repayment schedule generation**
- [ ] Loan agreement generation (PDF) and e-signature ✍️
- [ ] Idempotent disbursement requests and clear failure handling
- [ ] Value date and business date handling

### 🔄 8. Repayments
- [ ] Payments by cash, mobile money, bank transfer and card; online payments via a gateway (e.g. **Stripe**) 💵
- [ ] Automatic allocation in a configurable order (e.g. fees → penalties → interest → principal)
- [ ] Partial, advance and over-payments
- [ ] Early settlement quote and full settlement
- [ ] Reversal of mistaken payments with approval, never deletion
- [ ] **Idempotency keys** so a retried payment is never applied twice 🔁
- [ ] Receipts (PDF) and signed, verified webhooks
- [ ] Automatic debit and standing instructions (future)

### 🧮 9. Interest, Fees & Penalties
- [ ] Daily interest accrual with configurable **day-count conventions** (`ACT/365`, `ACT/360`, `30/360`)
- [ ] Late payment penalties with caps
- [ ] Effective annual rate disclosure
- [ ] Fee and penalty waivers with approval
- [ ] Documented rounding rules per currency (e.g. XAF has no decimal places)
- [ ] Compliance with interest rate limits set by law where applicable
- [ ] Restartable, idempotent end-of-day jobs: a re-run never double posts 🌙

### 📞 10. Collections & Recovery
- [ ] Arrears ageing: 1–30, 31–60, 61–90 and 90+ days
- [ ] **Portfolio at Risk (PAR)** monitoring
- [ ] Automatic reminders before and after the due date
- [ ] Promise-to-pay records and follow-up tasks
- [ ] Field visit and call logs, with respectful conduct rules
- [ ] Recovery cases, legal escalation and settlement agreements
- [ ] Write-off with approval and recoveries after write-off

### 🔁 11. Restructuring & Top-ups
- [ ] Reschedule, extend or add a grace period to an existing loan
- [ ] Refinance and top-up loans
- [ ] Early settlement
- [ ] Approval required, with the original terms kept in history
- [ ] Restructured loans flagged for reporting and provisioning

### 📒 12. Accounting & Provisioning
- [ ] Double-entry postings for every disbursement, repayment, accrual, fee and write-off
- [ ] Chart of accounts and posting rules per product
- [ ] Loan classification: performing, watch, substandard, doubtful, loss
- [ ] Provisioning (e.g. IFRS 9 expected credit loss)
- [ ] Reconciliation of mobile money, bank and gateway statements
- [ ] Trial balance and period closing

### 📁 13. Documents Management
- [ ] Applications, KYC, agreements, guarantees, valuations and statements
- [ ] Document categories, versioning and retention rules
- [ ] Secure access with **pre-signed URLs**
- [ ] Digital signatures and consent acknowledgement ✍️

### 📣 14. Notifications & Communication
- [ ] Transactional emails via **Resend** (application received, decision, disbursement, due soon, overdue, receipt)
- [ ] In-app notifications for staff (approval waiting, arrears, failed job)
- [ ] Security alerts for login and profile changes
- [ ] SMS / WhatsApp notifications (future)

### 🌐 15. Borrower Portal
- [ ] Dashboard with balances, next payment and history
- [ ] Loan schedule and statements (PDF)
- [ ] Online repayment
- [ ] Loan application and tracking
- [ ] Early settlement quote
- [ ] Flutter mobile app (future) 📱

### 🤖 16. AI-Powered Features (Spring AI)
- [ ] Borrower assistant chatbot: how loans work, documents needed, how to repay 💬
- [ ] Application summaries for credit officers, from submitted data ✍️
- [ ] Document data extraction suggestions that a person must confirm
- [ ] Collections note summaries
- [ ] Early default warning (future, assistive only, with fairness checks)

### 📈 17. Reporting & Analytics
- [ ] Portfolio size, disbursements and repayments by period, branch and product
- [ ] PAR 30 / 60 / 90 and non-performing loans
- [ ] Collection efficiency and recoveries
- [ ] Interest and fee income
- [ ] Provisions and write-offs
- [ ] Application approval rates and turnaround time
- [ ] Regulatory returns for the central bank or supervisor
- [ ] Export to CSV / Excel / PDF

### 🛠️ 18. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable products, rates, fees, penalties, limits, holidays, currencies and business date
- [ ] **Audit logs** of every sensitive action (who, what, when, why) 📜
- [ ] Data backup, disaster recovery and retention policies

### 🧱 19. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Fair lending**: no discrimination on protected characteristics, and explainable decisions
- [ ] **Compliance**: licensing and consumer credit rules, AML/CFT, data protection law and the regulator's requirements
- [ ] **Integrity**: ACID transactions, no lost updates under concurrency, append-only financial history
- [ ] **Performance**: pagination, indexed queries, fast balance and schedule lookups
- [ ] **Reliability**: idempotent operations and restartable batch jobs
- [ ] **Observability**: structured logging, correlation IDs, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 20. Future Modules *(to be added)*
- [ ] Credit bureau integration
- [ ] Group and village lending
- [ ] Buy now, pay later
- [ ] Islamic financing products
- [ ] Open banking data sharing
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional, borrowers) |
| 🐘 Database | **PostgreSQL** | Primary datastore and loan ledger |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **S3-compatible** (SeaweedFS locally) | KYC files, agreements, statements, receipts |
| 💳 Payments | **Stripe** (optional) | Online repayments |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Borrower assistant & summaries |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito + Testcontainers** | Unit & integration tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Staff back office and borrower portal |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │ (Lender Staff/Borrower) │
                    └────────────┬────────────┘
                                 │ HTTPS + JWT
                    ┌────────────▼────────────┐
                    │   Spring Boot 4.2 API   │
                    │  Controller → Service → │
                    │ Repository (+DTO/Mapper)│
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │ S3 Storage │   │ External APIs  │
 │ Loans +    │  │   (cache)   │ │ (KYC,      │   │ Resend·Firebase│
 │ Flyway     │  │             │ │ agreements)│   │ Stripe·MoMo·AI │
 └────────────┘  └─────────────┘ └────────────┘   └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Tenancy rule:** every business record belongs to a **lender**, and every query is filtered by it. 🔒

**Money rule:** only the **loan posting service** may record disbursements, repayments, interest and fees, always in one transaction. 💰

---

## 📂 Project Structure

```
creditLoan/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohCredits/creditLoan/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, S3, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, loan/repayment status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (money, interest, schedule, JWT, dates…)
│   │   │   └── 📄 CreditLoanApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, agreement, receipt & statement templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Development (laptop and shared server)
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # Tests (mirrors main packages)
├── 📄 .env.example
├── 📄 docker-compose.yml
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `creditloan-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohCredits.creditLoan`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd creditLoan

# 2️⃣ Create your local env file, then fill in the values (see Configuration)
cp .env.example .env

# 3️⃣ Start infrastructure (PostgreSQL, Redis, S3 storage)
docker compose up -d postgres redis storage

# 4️⃣ Load the variables and run the API with the "dev" profile
set -a; source .env; set +a
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[^#].*=' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  Set-Item "env:$($name.Trim())" $value.Trim()
}
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| S3 endpoint | http://localhost:8333 |

### 🅰️ Run the Frontend

```bash
cd creditloan-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **synthetic test data only** in dev and test environments. Never copy real borrower or loan data into a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop with Docker services, and the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=creditloan
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ S3-compatible storage
S3_ENDPOINT=http://localhost:8333
S3_ACCESS_KEY=creditloan_local
S3_SECRET_KEY=change_me
S3_BUCKET=creditloan-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key (national IDs, bank account and phone numbers)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 💰 Lending defaults
BASE_CURRENCY=XAF
BUSINESS_TIMEZONE=Africa/Douala
DEFAULT_DAY_COUNT=ACT/365

# 📊 Credit bureau (optional)
CREDIT_BUREAU_API_KEY=xxx

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_loans_and_transactions.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how PostgreSQL can enforce **four-eyes approval**, **a single disbursement per loan**, **idempotent payments** and an **append-only transaction history**. Lenders, branches, products and users live in other migrations, so their foreign keys are left out here.

```sql
-- V1__create_loans_and_transactions.sql
CREATE TABLE borrowers (
    id              BIGSERIAL PRIMARY KEY,
    lender_id       BIGINT      NOT NULL,
    borrower_number VARCHAR(30) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (lender_id, borrower_number),
    UNIQUE (id, lender_id)
);

CREATE TABLE loans (
    id          BIGSERIAL PRIMARY KEY,
    lender_id   BIGINT        NOT NULL,
    borrower_id BIGINT        NOT NULL,
    loan_number VARCHAR(30)   NOT NULL,
    principal   NUMERIC(19,4) NOT NULL CHECK (principal > 0),
    currency    CHAR(3)       NOT NULL,
    annual_rate NUMERIC(7,4)  NOT NULL CHECK (annual_rate >= 0),   -- percent
    term_months INT           NOT NULL CHECK (term_months > 0),
    status      VARCHAR(30)   NOT NULL DEFAULT 'APPLIED'
                CHECK (status IN ('APPLIED', 'APPROVED', 'REJECTED', 'ACTIVE', 'CLOSED', 'WRITTEN_OFF')),
    created_by  BIGINT        NOT NULL,
    approved_by BIGINT,
    version     BIGINT        NOT NULL DEFAULT 0,                  -- optimistic locking
    created_at  TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    UNIQUE (lender_id, loan_number),
    UNIQUE (id, lender_id),
    -- a loan and its borrower must belong to the same lender
    FOREIGN KEY (borrower_id, lender_id) REFERENCES borrowers (id, lender_id),
    -- maker-checker: the approver cannot be the person who created the loan
    CHECK (approved_by IS NULL OR approved_by <> created_by),
    -- an approved, active or closed loan must have an approver
    CHECK (status NOT IN ('APPROVED', 'ACTIVE', 'CLOSED') OR approved_by IS NOT NULL)
);

CREATE TABLE repayment_schedule (
    id               BIGSERIAL PRIMARY KEY,
    loan_id          BIGINT        NOT NULL REFERENCES loans(id),
    installment_no   INT           NOT NULL CHECK (installment_no > 0),
    due_date         DATE          NOT NULL,
    principal_due    NUMERIC(19,4) NOT NULL CHECK (principal_due >= 0),
    interest_due     NUMERIC(19,4) NOT NULL CHECK (interest_due >= 0),
    principal_paid   NUMERIC(19,4) NOT NULL DEFAULT 0 CHECK (principal_paid >= 0),
    interest_paid    NUMERIC(19,4) NOT NULL DEFAULT 0 CHECK (interest_paid >= 0),
    UNIQUE (loan_id, installment_no),
    CHECK (principal_paid <= principal_due),
    CHECK (interest_paid  <= interest_due)
);

CREATE TABLE loan_transactions (
    id              BIGSERIAL PRIMARY KEY,
    lender_id       BIGINT        NOT NULL,
    loan_id         BIGINT        NOT NULL,
    txn_type        VARCHAR(20)   NOT NULL
                    CHECK (txn_type IN ('DISBURSEMENT', 'REPAYMENT', 'INTEREST', 'FEE', 'PENALTY', 'WAIVER', 'REVERSAL', 'WRITE_OFF')),
    amount          NUMERIC(19,4) NOT NULL CHECK (amount > 0),
    currency        CHAR(3)       NOT NULL,
    idempotency_key VARCHAR(100)  NOT NULL UNIQUE,     -- a retried request cannot post twice
    reversal_of     BIGINT        UNIQUE REFERENCES loan_transactions(id),
    value_date      DATE          NOT NULL,
    posted_at       TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    FOREIGN KEY (loan_id, lender_id) REFERENCES loans (id, lender_id)
);

-- a loan is disbursed exactly once
CREATE UNIQUE INDEX uq_one_disbursement_per_loan
    ON loan_transactions (loan_id) WHERE txn_type = 'DISBURSEMENT';

CREATE INDEX idx_schedule_due ON repayment_schedule (due_date, loan_id);
CREATE INDEX idx_txn_loan     ON loan_transactions (loan_id, id);

-- posted transactions are append-only
CREATE FUNCTION forbid_txn_change() RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Loan transactions are immutable; post a reversal instead';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_txn_immutable
    BEFORE UPDATE OR DELETE ON loan_transactions
    FOR EACH ROW EXECUTE FUNCTION forbid_txn_change();
```

> 💡 These triggers do not stop `TRUNCATE` or a table owner disabling them. In production, run the application with a database role that does not own the tables. Interest, penalties and allocation rules live in the service layer, and the matching accounting entries are posted in the **same transaction**.

> 📌 Keep `principal`, rates and schedules as `BigDecimal` in Java, and state the `RoundingMode` explicitly.

---

## 🔐 Security & Data Privacy

Loan files hold identity, income, debt and collateral details. 🛡️ Treat them accordingly, and follow the lending, consumer protection, anti-money-laundering and data protection laws that apply where you operate.

- 🔑 **JWT**: short-lived access token + rotating refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus lender, branch, limit and ownership checks in services
- 👀 **Maker-checker** for approvals, disbursements, waivers, reversals, restructuring, write-offs and product changes
- 📲 **Strong authentication** (OTP / 2FA) for staff, and for borrowers changing payout details
- ⚖️ **Fair lending**: do not use protected characteristics (or close proxies) in scoring, and record the reason for every decision
- 📢 **Clear disclosure**: show total cost, fees and effective rate before the borrower accepts
- 🤝 **Respectful collections**: follow contact-hour and conduct rules, and keep records of every contact
- 🔒 **Encryption**: national IDs, account numbers and sensitive fields encrypted at rest (field-level); TLS everywhere in transit
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📜 **Append-only audit trail** for applications, approvals, postings, configuration changes and access to borrower data
- 🚫 Never log tokens, passwords, OTPs, account numbers or personal identifiers
- 🧯 Rate limiting on login, OTP, password-reset, application and repayment endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🔗 Private documents are served via **short-lived pre-signed URLs**
- 🗑️ Respect legal retention periods for loan and KYC records, and support borrower access and correction requests
- 🧪 Use anonymised or synthetic data outside production

> ⚠️ This project is a software foundation, **not** a licensed lending product. Before lending real money it needs the right licence, independent security testing, an audit and regulatory approval.

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send identifiable borrower data (names, IDs, account numbers, income linked to a person) to an external model** unless it is de-identified and your organisation has approved the provider and a data-processing agreement
- AI is **assistive only**. It never approves or rejects a loan, sets a rate, disburses money, waives fees or starts legal action: an authorised person makes and records every decision
- Any scoring or risk model must be explainable, tested for bias and reviewed regularly
- Label AI-generated content clearly in the UI and keep a record of what was generated and who approved it
- The borrower chatbot answers only from approved lender information and the signed-in borrower's own data, gives no financial advice and never asks for passwords, PINs or OTPs
- Treat user messages and uploaded documents as untrusted input (prompt injection)
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block lending operations

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

Example requests:

Submit a loan application:

```http
POST /api/v1/loan-applications
Authorization: Bearer <token>
Content-Type: application/json

{
  "borrowerId": 108,
  "productId": 3,
  "amount": "500000",
  "currency": "XAF",
  "termMonths": 12
}
```

Record a repayment:

```http
POST /api/v1/loans/1042/repayments
Authorization: Bearer <token>
Idempotency-Key: 5d2c8f1e-7a43-4b9e-8c10-3f6a9b2d4e71
Content-Type: application/json

{
  "amount": "45000",
  "currency": "XAF",
  "channel": "MOBILE_MONEY",
  "reference": "MM-20261212-8841"
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=LoanServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🐘 Test approval, disbursement and idempotency constraints against **real PostgreSQL** with Testcontainers, not H2
- 🧾 Name tests clearly: `shouldRejectApproval_whenApproverIsTheCreator()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test schedules, interest, penalties and payment allocation with edge cases (leap years, month ends, rounding, early settlement, overpayment)
- ⚖️ Assert that every schedule adds up to the principal plus interest, and that debits equal credits for every posting
- 🔐 Test access rules: a borrower cannot see another borrower's loans, a maker cannot approve their own application
- 🔁 Test concurrent repayments on the same loan, repeated idempotency keys and repeated payment webhooks
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure. It reads its values from your `.env` file.

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports: ["127.0.0.1:5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["127.0.0.1:6379:6379"]

  storage:
    image: chrislusf/seaweedfs   # pin a version tag for shared environments
    command: mini -dir=/data
    environment:
      AWS_ACCESS_KEY_ID: ${S3_ACCESS_KEY}
      AWS_SECRET_ACCESS_KEY: ${S3_SECRET_KEY}
      S3_BUCKET: ${S3_BUCKET}
    ports: ["127.0.0.1:8333:8333"]
    volumes: [s3data:/data]

volumes:
  pgdata:
  s3data:
```

> 💡 Use **path-style access** in your S3 client when pointing it at SeaweedFS.

Build the API image (requires a `Dockerfile` in the project root):

```bash
./mvnw clean package
docker build -t creditloan-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] 🔏 Read the data privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/CL-21-repayment-schedule` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(repayment): add idempotency key support
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(schedule): cover reducing balance rounding
refactor(loan): extract loan number generator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1 approval**, or **2** for disbursement, repayment, interest and security changes
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 💰 Use `BigDecimal` for money and rates, never `float` or `double`; always pair an amount with its **currency**; state the `RoundingMode`
- 🔄 Use `@Transactional` on service methods that modify data
- 🧱 Filter every query by **lender** and check ownership or branch in the service layer
- 📤 Never call external services inside a database transaction; use a **transactional outbox**
- 📝 Loan transactions are never overwritten or hard deleted: use reversals and new versions
- 🌍 Store timestamps in UTC; keep due dates as `LocalDate`
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/borrowers`, `/api/v1/loans/{id}`
- Correct HTTP verbs and status codes (`201` on create, `404`, `409` for conflicts, `422` for business rule failures, `429` for rate limits)
- Require an `Idempotency-Key` header on every payment `POST`
- Send amounts as **decimal strings** with a currency code
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 422,
  "error": "Unprocessable Content",
  "message": "Repayment exceeds the outstanding balance",
  "path": "/api/v1/loans/1042/repayments"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (loan products, branches, fee tables, holidays)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- **Never** use a cached balance or limit to decide whether a payment, disbursement or approval can proceed
- **Never** decide whether access rights from a stale cache

### 🗂️ File Upload Rules (S3 Storage)

- Validate content type and size, and scan for malware before accepting a file
- Store files under structured keys: `borrowers/{borrowerId}/kyc/{uuid}.pdf`, `loans/{loanId}/agreements/{uuid}.pdf`
- Use opaque keys: no names or national IDs in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check and audit entry

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] No borrower or loan data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules, lender isolation and audit logging reviewed for new endpoints
- [ ] Disbursement, repayment and interest flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Flyway migrations do not run | Spring Boot 4 needs `spring-boot-starter-flyway`, plus `flyway-database-postgresql` |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| `409 Conflict` on a repayment | Idempotency key reused with a different payload, or a concurrent update. Check the original result before retrying |
| Approval rejected by the database | Maker-checker rule: the approver cannot be the person who created the application |
| `403 Forbidden` on a loan or borrower | The user is outside the lender, branch or ownership scope |
| `docker compose` cannot pull `minio/minio` | That image is no longer published. Use the `storage` service shown above |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/8333 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, maker-checker, lenders, global error handling, audit logs
- [ ] 🪪 Borrowers and KYC
- [ ] 🏷️ Loan products
- [ ] 📝 Applications and ✅ approvals
- [ ] 💸 Disbursement and 🔄 repayments
- [ ] 🧮 Interest, penalties and end-of-day processing
- [ ] 📞 Collections and 🔁 restructuring
- [ ] 📒 Accounting and provisioning
- [ ] 🌐 Borrower portal
- [ ] 📈 Analytics and regulatory reporting
- [ ] 🤖 AI assistant and staff summaries
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>