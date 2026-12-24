# Charity Draws — Essence, Legals & Platform Legend

## 1. 🌟 The Essence of the Platform
**Charity Draws** (`https://charitydraws.co.uk`) is a **multi-tenant charity raffle and tactical prize competition platform**. It bridges hosts (charities, brands, and influencers) with consumers to raise funds for charitable causes through transparent prize draws.

### Core Value Proposition
- **For Entrants / Consumers**: Opportunity to win luxury prizes (supercars, tech bundles, tax-free cash, holidays) for low ticket prices (e.g. £1–£5) while supporting charitable causes.
- **For Verified Hosts**: Charities and businesses can launch custom prize competitions, configure instant wins, leverage automated draw tooling, and withdraw net ticket revenue via their host wallet.
- **For System Administrators**: Full moderation oversight, approval workflows for host competitions, live RNG (Random Number Generator) draw execution, and fraud prevention.

### How It Works
1. **Select Tickets & Answer Skill Question**: Entrants choose their ticket quantity and must answer a skill/knowledge question.
2. **Instant Wins & Main Draw**: Upon checkout, tickets are atomically allocated. If a ticket matches a predefined instant-win number, the user wins immediately. Remaining tickets enter the grand RNG draw at the closing date.
3. **Charity Contribution**: A verified percentage of proceeds is allocated to the designated charity, with payouts managed through the platform.

### Tech Stack
- **Frontend**: Next.js 16 (App Router), React 19, Tailwind CSS v4, TanStack Query v5.
- **Backend**: NestJS 11 REST API microservice, Prisma ORM, PostgreSQL.
- **Payments**: Cashflows payment gateway with secure webhook settlement.

---

## 2. ⚖️ The Legal Structure & Compliance ("Legals")
In the United Kingdom, operating raffles commercially without a lottery operating license is strictly prohibited unless structured legally under specific exemptions. Charity Draws is legally structured as a **Skill-Based Prize Competition** in full compliance with the **UK Gambling Act 2005**:

| Legal Pillar | How It Is Implemented on Charity Draws | Statutory Reference |
|---|---|---|
| **Promoter Entity** | **Charity Draws Ltd**, Synergy House, Lawson Street, North Shields NE29 6TG, England. | Registered in England & Wales |
| **Not an Illegal Lottery** | Under Section 14 of the UK Gambling Act 2005, it operates as a prize competition by requiring a **Skill-Based Question** that deters or prevents a significant proportion of people from entering or winning without knowledge. | UK Gambling Act 2005, Section 14(5) |
| **Free Postal Entry Route** | Under Schedule 2 of the Act, competitions with an entry fee must offer a free entry route with no disadvantage. Entrants can send an unenclosed first/second class postcard to the registered UK office to receive a free entry ticket with equal winning chances. | UK Gambling Act 2005, Schedule 2 |
| **Eligibility & Age Limit** | Strictly restricted to **UK residents aged 18 years or over**. Age and residency verification (KYC) are mandatory prior to releasing any major physical prize or bank transfer. | UK Consumer & Gaming Regulations |
| **Draw Fairness & RNG** | Winners are chosen using a cryptographically secure **Random Number Generator (RNG)** with public entry lists and published draw logs. | Fairness & Transparency Standard |
| **AML & Fair Play** | Strict **One Account Policy** with per-raffle maximum ticket caps to prevent fraud, automated bot scripts, and money laundering. | Anti-Money Laundering (AML) Compliance |

---

## 3. 📖 Platform "Legend" (Key Terminology)
- **Live Raffles / Competitions**: Time-bound or ticket-capped prize competitions listed on the public catalog.
- **Instant Wins**: Secret winning ticket numbers embedded directly into a raffle. When bought, the buyer wins instant cash or runner-up tech before the grand draw.
- **Free Postal Route**: A legally required entry route allowing postal entries without purchasing online.
- **Host Escrow & Wallet**: Dedicated escrow balance tracking ticket sales, platform commissions, and payout requests.
- **Verified Host**: An identity-checked and charity-vetted host account approved to publish competitions.
