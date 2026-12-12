# Awesome-Construction-Real-Estate-ERP

## Top Construction & Real Estate ERP Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on BOQ Management, Property Development Lifecycle & Self-Hosted Construction Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Construction & Real Estate ERP**. These tools help developers and contractors manage the full lifecycle—from land acquisition and BOQ estimation through construction delivery, sales, and property handover—covering everything from commercial construction ERPs to open-source platforms that unify project costing with property development workflows.

**Examples** include Sage 300 CRE, Viewpoint Vista, CMiC, Procore, Yardi Voyager, AppFolio, and OpenConstructionERP (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted construction and real estate ERP, open-source property development tooling, and community-driven BOQ management—ideal for developers seeking to avoid per-seat SaaS pricing that compounds across project teams. The open-source landscape is genuinely functional: **OpenConstructionERP** unifies construction estimating with a property development lifecycle module , and several dedicated property management projects (OpenProperty, Parcelis) handle the rental side separately .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Viewpoint Vista](https://www.viewpoint.com/)** | **Enterprise construction ERP with real estate capabilities.** Handles project financials, job costing, and property management. Positioned for large contractors and developers needing unified construction and real estate operations. | Starts at ~$10,000+/year (custom quote; varies by users & modules) | No free tier or self-service free trial; custom-scoped demos only | $3.59B (Trimble, FY2025) |
| **[Sage 300 Construction and Real Estate](https://www.sage.com/)** | **The established standard for construction accounting and real estate management.** Covers job costing, billing, payroll, and property management. Positioned for mid-sized contractors and developers wanting a proven, integrated financial foundation. | Starts at ~$200–$1,500+/month ($10,000–$50,000+/year TCO with implementation) | No free tier or self-service free trial; custom product demos only | £2.78B (~$3.5B) (Sage Group, FY2026) |
| **[Yardi Voyager](https://www.yardi.com/)** | **Enterprise real estate management platform.** Covers property management, asset management, and investment accounting. Positioned for large property owners and managers. | Starts at ~$1,200+/month ($30,000–$150,000+/year; custom quote) | No free tier or self-service free trial; live customized demos only | ~$1.6B–$3.0B est. (Yardi Systems, private) |
| **[Procore](https://www.procore.com/)** | **Construction management platform with financial integrations.** Procore connects to ERP and accounting systems for job costing and project financials. Best for contractors already standardized on Procore for project management. | Starts at ~$10,000–$30,000+/year (based on Annual Construction Volume; unlimited users) | No free tier or self-service free trial; scheduled product demos only | $1.32B (FY2025) |
| **[MRI Software](https://www.mrisoftware.com/)** | **Real estate and investment management ERP.** Covers property management, lease accounting, and financial reporting. Positioned for commercial property owners and investors. | Core suites start at ~$500–$2,500+/month (custom quote); MRI OnLocation starts at $55–$60/location/month | No free tier or trial for core suites; 14-day free trial (full features, no card) for MRI OnLocation | ~$1.0B est. (up to $10B target valuation) |
| **[AppFolio](https://www.appfolio.com/)** | **Property management software for residential and commercial portfolios.** Covers leasing, accounting, and maintenance. Positioned for property managers wanting a cloud-native platform. | Core: $1.49/unit/month (50-unit & ~$250/month minimum); Plus: $3.20/unit/month | No free tier or self-service free trial; free interactive demo only | $951M (FY2025) |
| **[CMiC](https://www.cmicglobal.com/)** | **Construction ERP with integrated financials and project management.** Designed for general contractors and construction firms. Positioned for organizations wanting a single platform for construction operations. | Custom enterprise quote only (varies by modules, deployment & user scale) | No free tier or self-service free trial; customized product demos only | ~$75M–$140M est. (private) |

## Open-Source GitHub Projects

- **[OpenConstructionERP](https://github.com/datadrivenconstruction/OpenConstructionERP)**  
  **The most complete open-source construction and property development ERP.** **AGPL-3.0 licensed—free forever, no per-seat fees, no vendor lock-in** . **Self-hosted with embedded PostgreSQL**; desktop app available for zero-setup installation . **Property Development module** covers the full lifecycle: **Lead → Reservation → SPA → Handover → Warranty** with a state machine, Payment Schedule, Price Matrix (phase × house type × view premium), and Escrow per buyer . **BOQ editor** with hierarchical structure, resources and assemblies, markups, and 155+ validation rules . **CAD/BIM takeoff** from RVT, IFC, DWG, and DGN with linked geometry preview . **AI estimation** via 7 LLM providers (Anthropic, OpenAI, Gemini, Mistral, Groq, DeepSeek) . **120,000+ cost items** across 40+ markets and 30+ regional standards (DIN 276, NRM, GAEB, MasterFormat) . **Best for developers and contractors wanting a unified platform** covering both construction estimating and property development without per-seat licensing.

- **[OpenProperty](https://github.com/clawnify/OpenProperty)**  
  **The most focused open-source property management platform for landlords.** **Self-hosted alternative to AppFolio, Buildium, and TenantCloud** . **Rent ledger** with one-click monthly charge generation and payment matching from bank statements (CSV or CAMT.053) . **Late-rent reminders** with configurable timing and email templates . **Maintenance work orders** with priority, vendor assignment, and reference numbers . **Vendor directory** and lease defaults (rent due day, late fee, grace days) . **Trade-off**: no payment processing—payments are recorded manually or matched from bank imports . **Best for landlords and small property managers** wanting a self-hosted rental management foundation without per-unit fees.

- **[Parcelis](https://github.com/parcelis/parcelis)**  
  **Modern open-source property management platform for growing portfolios.** **AGPL-3.0**, Next.js/React/PostgreSQL/Prisma . **Portfolio management** with properties, units, tenants, leases, maintenance, and income tracking . **Rent roll and overdue balances** with itemized invoices and payment recording . **Maintenance ticketing** with priority, category, requester, and full lifecycle . **Trade-off**: **explicitly not production-ready**—active development, MVP not yet reached . **Best for teams wanting a modern, actively developed property management foundation** to build upon.

### Additional Strong Open-Source Options

- **microrealestate** (1,246 stars) — **Self-hosted property management app for landlords** to manage leases, rents, and receipts . Best for landlords wanting a lightweight, proven foundation.
- **Condo** (437 stars) — **Open-source property management SaaS** for tickets, resident contacts, properties, payment tracking, and CRM . Best for condo/HOA management.
- **LeaseBook** — **Trust-accounting-focused property management platform** with double-entry journal, dual-basis (cash/accrual) posting, append-only ledgers, and owner statements. **Pre-release** but structurally rigorous for fiduciary accounting . Best for operators prioritizing accounting correctness.

**Frameworks for building custom systems**: Choose **OpenConstructionERP** for a unified construction + property development ERP with BOQ and lifecycle management , **OpenProperty** for focused rental management with bank reconciliation , and **Parcelis** or **microrealestate** as property management foundations to build upon.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Construction and real estate ERP platforms handle sensitive financial data, contract terms, and buyer PII; enforce role-based access, audit logging, and compliance with applicable financial and data protection regulations.
- **Construction ERP and property management are adjacent but distinct categories.** **OpenConstructionERP is the only open-source project bridging both**—it covers construction BOQ/estimating and property development lifecycle (Lead → SPA → Handover) in one platform . **OpenProperty, Parcelis, and microrealestate are property management tools**, not construction ERPs—they handle rentals, leases, and maintenance but not BOQ estimation or construction project costing . **Commercial platforms are quote-only** and typically priced for organizations with dedicated finance teams. **OpenConstructionERP's AGPL-3.0 license** requires making source available if deployed as a service—review if you plan to offer it commercially . Validate whether you need construction estimating (OpenConstructionERP), rental property management (OpenProperty, Parcelis), or both before committing.

---

**Made for construction developers, property managers, and organizations building real estate operations infrastructure.**  
Let's make construction and real estate ERP more open, unified, and developer-friendly.
