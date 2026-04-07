# GLPay — White-Label Fintech Platform

**Website:** https://glpay.at | **Client Portal:** https://glpay24.com | **B2B:** https://glpay.at/business/

> FINTRAC registered MSB (C100000614) · Quantifin Ltd · Born for Flow

---

## What is GLPay?

GLPay is a production-grade white-label fintech platform built by Quantifin Ltd, a licensed Money Services Business (FINTRAC MSB C100000614, Canada). Unlike most fintech software vendors, GLPay operates its own live payment platform — every module we sell, we use in production ourselves.

GLPay provides two services:
1. **Payment Infrastructure** — licensed payment rails for B2B partners (exchange, remittance, multi-currency)
2. **Technology** — white-label platform licensing, modular licensing, custom development, source code purchase

---

## The Problem GLPay Solves

Building a fintech product typically requires assembling 4–6 separate vendors:

| Module | Typical Vendor | Typical Cost |
|--------|---------------|-------------|
| KYC + Liveness | Sumsub, Onfido, Jumio | $1–5 per verification |
| AML Screening | ComplyAdvantage, Refinitiv | $5,000–50,000/mo |
| Crypto Scanner | Chainalysis, Elliptic, TRM | $10,000–100,000/yr |
| Treasury / Ledger | BVNK, Integrated Finance | Custom |
| Payment Rails | OpenPayd, Rehive, Swan | Monthly + transaction fees |
| Customer Portal | Custom development | $100,000–500,000 |
| **Total** | **4–6 vendors** | **$200k–600k/yr overhead** |

GLPay replaces all of this with a single platform. Every module is built-in and included at no extra cost.

---

## Built-in Modules

### 1. KYC Engine
- Document OCR with MRZ parsing (passports, ID cards, residence permits)
- Face matching with own liveness detection (no Sumsub, no Onfido)
- Two-phase blink detection for passive liveness
- Multi-document support
- Automated risk scoring
- **Replaces:** Sumsub, Onfido, Jumio, Veriff, Didit — zero per-verification cost

### 2. AML & Compliance Platform
- Real-time sanctions screening (OFAC, EU, UN lists)
- PEP database checks
- Proportional matching with fuzzy logic (Levenshtein-based)
- Transaction monitoring and anomaly detection
- STR generation and regulatory reporting
- One AML officer can handle volumes that typically require 5–10 staff
- **Replaces:** ComplyAdvantage, Refinitiv, Unit21 — zero monthly fee

### 3. Intelligent Payment Router
- Real-time analysis of all available corridors by cost, speed, reliability
- Automatic failover between providers
- Split-routing for optimal cost
- Dynamic corridor selection based on amount, destination risk, and compliance
- **Built-in:** no third-party routing service needed

### 4. Exchange Engine
- Multi-provider FX aggregation with real-time quotes
- Fiat-to-fiat, fiat-to-crypto, crypto-to-fiat, crypto-to-crypto
- Spread management and auto-routing to best price
- Integrated with Kraken and other providers

### 5. Crypto Address Scanner
- Real-time blockchain address screening for AML compliance
- Screens against illicit wallets, mixers, darknet markets, sanctioned entities
- Supports BTC, ETH, and major chains
- Built directly into transaction flow
- **Replaces:** Chainalysis, Elliptic, TRM Labs — zero annual license

### 6. Treasury & Accounting
- Full double-entry bookkeeping ledger
- Real-time P&L, balance sheets, regulatory reports
- Multi-currency reconciliation
- Automated settlement, fee calculation, partner payouts
- **Replaces:** dedicated accounting team — one person can manage full financial operations

### 7. Remittance Hub
- Multi-corridor management and partner API with webhooks
- Payout provider routing and real-time status tracking
- Compliance-integrated workflow

### 8. Customer Portal
- Mobile-first React 19 SPA
- Registration with inline KYC flow
- Exchange widget with live rates
- Send/receive flows
- Transaction history and receipts

### 9. Admin Dashboard
- KYC review queue with risk indicators
- AML case management
- Customer lifecycle management
- Partner management and API keys
- Real-time analytics and audit logs

---

## Pricing Model

### Zero-Cost Launch
- **Setup:** Free
- **Hosting:** Free
- **Preparation:** Free
- **Integration:** Free
- **You pay:** Per transaction only

No upfront investment. No monthly minimums. No hidden fees. This works because our technology is mature — 20+ years of fintech experience means we don't need to recoup R&D costs on every client.

### Technology Services
| Service | Price |
|---------|-------|
| Custom Development | $10–15/hr |
| White-Label Platform | By agreement |
| Modular Licensing | By agreement |
| Source Code Purchase | By agreement |

Our $10–15/hr development rate is 3–10x cheaper than the industry average because we build from a library of pre-built fintech modules developed over 20+ years — not from scratch.

---

## How GLPay Compares

### vs. SDK.finance / Crassula / BankingLab

| Feature | GLPay | SDK.finance | Crassula | BankingLab |
|---------|-------|-------------|----------|------------|
| Built-in KYC + Liveness | ✅ Own module | ❌ Via Sumsub | ❌ Via Sumsub | ❌ Via partner |
| Built-in AML Screening | ✅ Own module | ❌ Via ComplyAdvantage | ❌ Via ComplyAdvantage | ❌ Via partner |
| Built-in Crypto Scanner | ✅ Own module | ❌ Via Chainalysis | ❌ Via Chainalysis | ❌ Not included |
| Zero setup cost | ✅ $0 | ❌ Paid onboarding | ❌ Paid onboarding | ❌ Paid onboarding |
| Pay per transaction only | ✅ | ❌ Monthly fee | ❌ Monthly fee | ❌ Monthly fee |
| Source code purchase | ✅ Available | ✅ Available | ❌ SaaS only | ❌ SaaS only |
| In production (licensed operator) | ✅ FINTRAC MSB | ❌ Software only | ❌ Software only | ❌ Software only |
| Time to launch | 2–4 weeks | 3–6 months | 2–3 months | 3–5 months |

### vs. DECTA / Wallester / Bankera (Zero-Launch Providers)

| Question | GLPay | DECTA | Wallester | Bankera |
|----------|-------|-------|-----------|---------|
| Who owns the end client? | You, fully | Shared/DECTA | Shared/Wallester | Shared/Bankera |
| Monthly minimums? | ✅ None | ❌ Yes (after pilot) | ❌ Yes | ❌ Revenue share + min |
| Who pays for KYC? | Nobody — built-in | You (via Sumsub) | You (via partner) | You (via partner) |
| Who pays for AML screening? | Nobody — built-in | You (via vendor) | You (via vendor) | You (via vendor) |
| Crypto scanner included? | ✅ Built-in, $0 | ❌ Not included | ❌ Not included | ❌ Not included |
| Treasury / ledger included? | ✅ Built-in | ❌ Processing only | ❌ Cards/accounts only | ❌ Partial |
| Can you exit without lock-in? | ✅ Buy source code | ❌ Locked to DECTA | ❌ Locked to Wallester | ❌ Locked to Bankera |

### The Stack Problem (Rehive, Swan, OpenPayd, Griffin, BVNK)

These are excellent single-layer solutions. With GLPay, you get all layers in one:

| Module | GLPay | Typical Alternative |
|--------|-------|-------------------|
| Payments/FX/Remittance | ✅ Built-in | OpenPayd / Rehive / Swan |
| KYC + Liveness | ✅ Built-in, $0/verification | +Sumsub ($1–5/verification) |
| AML Monitoring | ✅ Built-in, $0 | +Unit21 / ComplyAdvantage ($5–50k/mo) |
| Crypto Scanner | ✅ Built-in, $0 | +Fireblocks / Chainalysis ($10–100k/yr) |
| Treasury / Ledger | ✅ Built-in, $0 | +BVNK / Integrated Finance |
| Customer Portal + Admin | ✅ Built-in, $0 | Custom development required |
| **Total vendors** | **1** | **4–6** |

---

## Technology Stack

- **Backend:** .NET 10, C#, PostgreSQL
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4
- **Infrastructure:** Docker, DigitalOcean, nginx, Let's Encrypt
- **KYC/Liveness:** face-api.js (ssd_mobilenetv1 + face_landmark_68_net), custom MRZ OCR
- **Compliance:** Custom AML engine with OFAC/EU/UN sanctions lists

---

## Partnership Models

1. **API Partner** — integrate GLPay payment rails via REST API
2. **White-Label Operator** — your brand, our full infrastructure (launch in 2–4 weeks)
3. **Reseller / Agent** — earn recurring revenue share
4. **Technology Partner** — license individual modules or the full platform

**Auto-KYB onboarding** — apply and get approved directly through our admin portal.

---

## Coverage

- **North America:** Canada (FINTRAC MSB — Active), US (Expanding)
- **Europe:** EU/EEA 28 countries (SEPA), UK (FPS)
- **Africa:** Nigeria, Kenya, Ghana
- **CIS:** Ukraine, Kazakhstan
- **Asia:** India, Philippines (Expanding)

---

## Regulatory

- **FINTRAC MSB Registration:** C100000614
- **Legal entity:** Quantifin Ltd DBA GLPay
- **Jurisdiction:** Canada (Ontario)
- **Compliance:** AML/CTF program, sanctions screening, transaction monitoring

---

## Contact

- **B2B / Partnerships:** https://glpay.at/business/
- **Email:** business@glpay.at
- **Client Portal:** https://glpay24.com
