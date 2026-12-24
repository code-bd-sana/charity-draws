# 🏛️ Charity Draws — Industry-Level Master Architecture, Business Blueprint & Technical Audit

> **Platform**: Charity Draws (`https://charitydraws.co.uk`)  
> **Document Type**: Master Architecture & Production Engineering Audit  
> **Jurisdiction**: England & Wales (UK Gambling Act 2005 Compliant)  
> **Version**: 3.5.0 (Enterprise Specification)  

---

## 1. Executive Blueprint & Business Model

### 1.1 Platform Identity & Market Positioning
**Charity Draws** (`https://charitydraws.co.uk`) is an enterprise-grade, multi-tenant digital raffle, sweepstakes, and prize competition platform. It operates in the multi-billion-pound UK competition and charity fundraising sector, occupying the same market space as industry leaders such as **Omaze UK**, **Best of the Best (BOTB)**, and **710 Competitions**.

The platform provides a dual-value proposition:
1. **Consumer Appeal**: High-entertainment prize draws offering luxury cars, six-figure tax-free cash sums, tech bundles, and dream vacations for micro-entry fees (£0.50 to £5.00).
2. **Social Impact & Fundraising**: Verified charities and commercial hosts leverage gamified prize competitions to raise capital at scale with higher donor conversion rates than conventional donation forms.

---

### 1.2 Multi-Tenant Ecosystem & Actors

```
                     ┌─────────────────────────────────────────┐
                     │          Charity Draws Platform         │
                     └────┬─────────────────┬─────────────────┬─┘
                          │                 │                 │
                          ▼                 ▼                 ▼
                 ┌────────────────┐┌────────────────┐┌────────────────┐
                 │    Entrant     ││ Verified Host  ││ Administrator  │
                 │   (Consumer)   ││(Charity/Brand) ││ (Platform Ops) │
                 └────────────────┘└────────────────┘└────────────────┘
```

#### 1. Consumers & Entrants
- **Primary Objective**: Low-cost participation in high-value prize competitions with guaranteed transparency.
- **Workflow**:
  - Solve mandatory skill question.
  - Purchase single tickets or discounted ticket bundles.
  - Real-time instant-win prize allocations at checkout.
  - Track live draw countdowns, entrant lists, and past winners.
  - Access statutory free postal entry routes without financial cost.

#### 2. Verified Hosts (Charities & Brands)
- **Primary Objective**: Fundraise for cause campaigns or run high-margin promotional competitions with full compliance.
- **Workflow**:
  - Complete host onboarding, identity verification, and charity vetting.
  - Subscribe to platform tiers (Starter, Pro, Enterprise) for competition quotas and fee reductions.
  - Build draws via a multi-step creation wizard (pricing, ticket caps, instant-win prize tiers).
  - Track live sales performance and ticket velocity.
  - Withdraw earned net revenues via escrow wallet.

#### 3. System Administrators (Charity Draws Ltd Governance)
- **Primary Objective**: Platform compliance, fraud mitigation, draw fairness, and financial settlement.
- **Workflow**:
  - Vetting and approving draft competitions prior to public listing.
  - Supervising and executing cryptographically secure Random Number Generator (RNG) draws.
  - Conducting winner KYC (18+ age verification and UK residency checks).
  - Moderating host withdrawal requests and fee settlements.
  - System-wide audit logs and transaction monitoring.

---

### 1.3 Monetization Engine
The platform captures revenue through a resilient three-tier monetization architecture:

| Revenue Stream | Mechanism | Industry Standard / Platform Implementation |
|---|---|---|
| **Platform Commission** | Deducted automatically from gross ticket sales per competition before net funds hit the host wallet. | 5% – 12.5% platform commission on ticket volume. |
| **Host Subscriptions** | Recurring monthly/annual subscription plans (`SubscriptionPlan` model) gating host capabilities. | Tiers (Starter, Pro, Enterprise) controlling active raffle quotas and commission discounts. |
| **Payment Processing Pass-Through** | Regulated merchant gateway processing fee charged on checkouts. | Standard debit/credit card interchange + gateway surcharge handled through Cashflows. |
| **Unclaimed Prize Hedging** | If verified winners fail to claim after statutory notices (typically 30–90 days). | Handled via platform terms with alternative charity rollover. |

---

## 2. Regulatory & Legal Framework (UK Gambling Act 2005)

Operating a commercial lottery without a Gambling Commission operating licence is a criminal offence in the UK under the **Gambling Act 2005**. Charity Draws is engineered from the ground up to **legally operate outside the statutory definition of a lottery** via two independent statutory pillars:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   Dual Statutory Exemption Model                       │
├───────────────────────────────────┬────────────────────────────────────┤
│ Pillar 1: Skill Barrier           │ Pillar 2: Statutory Free Postal    │
│ (Section 14(5) Exemption)         │ (Schedule 2 Exemption)             │
├───────────────────────────────────┼────────────────────────────────────┤
│ All digital entries require the   │ Entrants can submit an unenclosed  │
│ entrant to answer a knowledge or  │ postcard via 1st/2nd class mail    │
│ skill challenge that deters a     │ to the UK office with 100% equal   │
│ significant proportion of people. │ odds of winning as paid entries.   │
└───────────────────────────────────┴────────────────────────────────────┘
```

### Detailed Statutory Compliance Matrix

| Legal Pillar | Statutory Basis | System Implementation |
|---|---|---|
| **Promoter Entity** | UK Companies Act 2006 | **Charity Draws Ltd**, Synergy House, Lawson Street, North Shields NE29 6TG. |
| **Skill Challenge Requirement** | UK Gambling Act 2005, Section 14(5) | Integrated into checkout flow. Eliminates "pure chance" classification. |
| **Free Postal Entry** | UK Gambling Act 2005, Schedule 2 | Dedicated statutory page (`/live-raffles/[slug]/free-entry`) with strict postcard format instructions. |
| **Age Limit & Residency** | UK Gaming Regulations | Hard gate: **18+ UK residents only**. Age verification and KYC checks required prior to releasing prizes over £500. |
| **Advertising Transparency** | ASA / CAP Code (Rule 8) | True prize values, non-extendable closing dates, transparent ticket sold counters, and published winner manifests. |
| **Anti-Money Laundering (AML)** | Proceeds of Crime Act 2002 | Max ticket caps per user (`maxTicketsPerUser`), single-account policy, 3D Secure card processing, and host payout destination matching. |

---

## 3. Technology Stack & Production Architecture

```
                                 ┌───────────────────────────────┐
                                 │     Next.js 16 (App Router)   │
                                 │ React 19, Tailwind v4, Lucide │
                                 └───────────────┬───────────────┘
                                                 │ HTTPS / HttpOnly Cookie (JWT)
                                                 ▼
                                 ┌───────────────────────────────┐
                                 │      NestJS 11 Microservice   │
                                 │ Global Pipes, Schedule (Cron) │
                                 └───────┬───────────────┬───────┘
                                         │               │
                 Prisma ORM (pg Pool)    │               │ SHA-512 HMAC Webhooks
                                         ▼               ▼
                       ┌───────────────────────┐   ┌───────────────────────────┐
                       │  PostgreSQL Database  │   │ Cashflows Payment Gateway │
                       │    (10 Core Models)   │   │  (Hosted 3DS Card Forms)  │
                       └───────────────────────┘   └───────────────────────────┘
```

### Technology Breakdown

| Component | Technology | Version | Key Architectural Responsibility |
|---|---|---|---|
| **Frontend Framework** | Next.js (App Router) | **16.0.0** | Server & Client components, SSR, Dynamic routing, Static rendering |
| **UI Runtime** | React | **19.0.0** | Concurrent rendering, Action transitions |
| **Styling** | Tailwind CSS | **v4.0** | Modern CSS variable design system (`surface`, `border`, `text-brand`) |
| **Client State / Cache** | TanStack Query | **v5.0** | Server state synchronization, background re-fetching, optimistic updates |
| **Backend Framework** | NestJS | **11.0.0** | Dependency Injection, modular architecture, REST controllers, DTOs |
| **Database ORM** | Prisma ORM | **7.8.0** | Type-safe SQL client, migrations, relation mapping (`@prisma/adapter-pg`) |
| **Database Engine** | PostgreSQL | **15+** | ACID-compliant transactional consistency, relation foreign keys |
| **Scheduled Worker** | `@nestjs/schedule` | Latest | Automated raffle countdown expiry, auto-draw triggers, subscription renewal |
| **Payment Gateway** | Cashflows API | Production | SHA-512 cryptographic signature checkouts & server-to-server webhook confirmation |

---

## 4. Database Schema Deep Dive (10 Core Models)

### Core Schema Responsibilities
1. **`User`**: Central identity with role-based access control (`CLIENT`, `HOST`, `ADMIN`), email verification flags, shipping address, and password hashes.
2. **`HostProfile`**: Multi-tenant merchant profile storing `walletBalance`, business registration info, verified badges, and payout records.
3. **`SubscriptionPlan` & `HostSubscription`**: Host billing engine gating features (maximum concurrent active raffles, commission discount tiers).
4. **`Raffle`**: Core domain entity storing pricing, ticket limits (`totalTickets`, `ticketsSold`, `minTicketsPerUser`, `maxTicketsPerUser`), auto-draw settings, and operational statuses (`DRAFT`, `PENDING_APPROVAL`, `ACTIVE`, `ENDED`, `CANCELLED`).
5. **`Ticket`**: Individual allocated serial numbers linking a buyer, transaction, and competition.
6. **`InstantWin`**: Hidden serial numbers loaded with cash or tech prizes that trigger instantaneous wins upon checkout.
7. **`Winner`**: Official auditable outcomes categorized by `MAIN_DRAW` or `INSTANT_WIN`, tracking prize delivery and KYC status.
8. **`Withdrawal`**: Host payout requests tracking escrow balance deductions, admin approvals, and bank transfer routing.
9. **`Transaction`**: Immutable double-entry financial ledger for all cash flows.
10. **`Notification` & `Review`**: In-app engagement, transactional alerts, and social proof trust mechanics.

---

## 5. Core Business Workflows

### 5.1 Competition Creation to Live Execution
1. **Creation**: Host completes multi-step wizard: prize details, retail valuation, ticket price, total ticket count, end date, and adds instant-win prize tiers.
2. **Review & Vetting**: Competition enters `PENDING_APPROVAL`. Admin validates that the prize exists, pricing is realistic, and terms comply with CAP code.
3. **Active Listing**: Admin approves; competition moves to `ACTIVE` and appears on public catalog with live countdown timer.

### 5.2 Atomic Ticket Purchase & Instant-Win Algorithm
- Validates status is `ACTIVE` and within date boundaries.
- Validates user purchase count against `maxTicketsPerUser`.
- Atomically allocates random available serials within a Prisma transaction lock.
- Cross-references assigned serials against `InstantWin` records.
- If matched: creates an instant `Winner` record and returns celebratory modal data immediately.
- Increments `ticketsSold` and writes auditable `Transaction` records.

### 5.3 Live Grand Draw Execution
- When the closing timestamp arrives or 100% of tickets sell out:
  - If `isAutoDraw` is enabled, backend cron executes the draw automatically.
  - Alternatively, the admin initiates a transparent live draw.
- An entrant spreadsheet is finalized to freeze the entrant list.
- A winning ticket number is chosen and recorded in the database, moving the raffle to `ENDED`.
- The winner is contacted for 18+ UK KYC verification before prize release.

---

## 6. Industry-Level Technical Audit & Critical Findings

### ⚠️ Finding 1: Ticket Concurrency & Double-Selling Risk
- **Location**: `backend/src/tickets/tickets.service.ts` and `backend/prisma/schema.prisma`
- **Current Behavior**: The `Ticket` model does not currently have a composite unique constraint on `[raffleId, ticketNumber]`. Under high-concurrency ticket surges, two transactions could claim the same ticket number.
- **Industry Recommendation**:
  1. Add `@@unique([raffleId, ticketNumber])` to `schema.prisma`.
  2. For large draws (10,000+ tickets), eliminate in-memory array creation (`for i = 1 to totalTickets`) and replace with database sequence reservation or pre-generated ticket buckets.

### ⚠️ Finding 2: Cryptographic Randomness in Draw Execution
- **Location**: `backend/src/raffles/raffles.service.ts` (line 763)
- **Current Behavior**: Uses `Math.random()`, which is pseudo-random and not cryptographically secure for regulated competitions.
- **Industry Recommendation**: Replace with Node.js built-in CSPRNG: `crypto.randomInt(0, raffle.tickets.length)`.

### ⚠️ Finding 3: Rate Limiting & Bot Protection
- **Location**: `backend/src/main.ts`
- **Current Behavior**: Public checkout and auth endpoints lack token-bucket rate limiting.
- **Industry Recommendation**: Install and configure `@nestjs/throttler` across `POST /auth/login` and `POST /tickets/purchase` to block credential stuffing and automated ticket-sniping bots.

---

## 7. Production Readiness Scorecard

| Domain | Readiness Score | Evaluation & Current Status |
|---|---|---|
| **Architecture & Modularity** | **95% (Excellent)** | Clean separation of concerns, modern NestJS modules, Next.js 16 App Router. |
| **Legal & Regulatory Compliance** | **90% (Very Strong)** | Skill challenge integrated, statutory free postal route documented, UK 18+ policy. |
| **UI / UX & Responsiveness** | **92% (High Polish)** | Tailwind v4 custom design system, Recharts dashboards, clear host wizards. |
| **Payment Integration** | **85% (Solid)** | Cashflows SHA-512 gateway + test bypass mode; requires final production webhook SSL verification. |
| **Concurrency & High-Load Safety** | **70% (Needs Hardening)** | Needs `@@unique` constraint on tickets and CSPRNG winner selection. |
| **Automated Test Coverage** | **55% (Needs Expansion)** | Core E2E suite exists; needs unit test coverage on tickets and payment services. |

---

## 8. Clear Next Steps & Recommendations

1. **Sprint 1 (Security & Integrity Hardening - Immediate)**:
   - Add `@@unique([raffleId, ticketNumber])` in `schema.prisma`.
   - Upgrade `Math.random()` to `crypto.randomInt()`.
   - Add `@nestjs/throttler` rate limiting.
2. **Sprint 2 (Transaction Confirmation & Notifications)**:
   - Wire transactional HTML email templates for order confirmation and instant win alerts via Nodemailer/SendGrid.
3. **Sprint 3 (Live Smoke & Load Testing)**:
   - Execute concurrency purchase simulations with Artillery / k6 to ensure 0 race conditions.

---
*Charity Draws Master Architecture & Technical Audit — Charity Draws Ltd.*
