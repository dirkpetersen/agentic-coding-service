# Agentic Coding Service — university.edu

An end-to-end service providing agentic coding capabilities to students and researchers at university.edu.

---

## Table of Contents

1. [Service Overview](#service-overview)
2. [Requirements Classification](#requirements-classification)
3. [Service Domains](#service-domains)
4. [Infrastructure Landscape](#infrastructure-landscape)
5. [Phased Delivery](#phased-delivery)
6. [Phase 1 — Initial POC (MVP)](#phase-1--initial-poc-mvp)
7. [Phase 2 — Extended POC (Tool Diversity)](#phase-2--extended-poc-tool-diversity)
8. [Phase 3 — Mature Financial Management & Compliance](#phase-3--mature-financial-management--compliance)
9. [Phase 4 — University-Scale Adoption](#phase-4--university-scale-adoption)
10. [Guiding Principles](#guiding-principles)

---

## Service Overview

university.edu will deliver a managed agentic coding service to its population of students and researchers. The service covers the full lifecycle of agentic coding adoption: tool provisioning, training, financial management (chargebacks), security, convenience features, budget controls, advertising, and automation.

## Requirements Classification

All requirements are categorized using a MoSCoW-style prioritization that maps directly to delivery phases:

| Priority         | Phase     | Description                                       |
|------------------|-----------|---------------------------------------------------|
| **Must Have**    | Phase 1   | Essential capabilities required for MVP launch    |
| **Should Have**  | Phase 2   | Important capabilities that broaden tool coverage |
| **Nice to Have** | Phase 3–4 | Mature operations, scale, and optimization        |

## Service Domains

The service spans the following functional domains:

- **Agentic Coding Tools** — Provisioning and management of AI coding agents
- **Training & Education** — Onboarding, workshops, and documentation for users
- **Chargebacks & Financial Management** — Cost attribution, budgets, and integration with university financial systems
- **Convenience Features** — Streamlined onboarding, self-service portals, configuration management
- **Budget Management** — Spending limits, alerts, and approval workflows
- **Security** — Compliance, access control, data handling, and BAA adherence
- **Advertising & Adoption** — Awareness campaigns, outreach, and usage analytics
- **Automation** — Provisioning workflows, policy enforcement, and lifecycle management

## Infrastructure Landscape

university.edu may leverage any combination of the following:

### Cloud Providers
- **Microsoft Azure** (primary for Phase 1)
- **Amazon Web Services (AWS)**
- **Google Cloud Platform (GCP)**

### On-Premises Resources
- GPU clusters and compute infrastructure

### LLM Serving
- **Azure AI Foundry** (primary for Phase 1)

### Financial Systems
- **Banner** (current ERP — university is in transition)
- **Workday** (target ERP — migration in progress)

### Service Management
- **ServiceNow** (target for service onboarding — Phase 4)

### Endpoint Computing
- Windows desktops and laptops
- macOS desktops and laptops
- Virtual machines (VMware, Proxmox, or equivalent)

---

## Phased Delivery

### Phase 1 — Initial POC (MVP)

**Goal:** Stand up the core service with a single supported agent on a single cloud subscription.

**Must Have requirements:**

- Cloud-based large language models served under a university Business Associate Agreement (BAA)
- Microsoft Azure as the sole cloud platform, with LLMs served via **Azure AI Foundry**
- **Claude** as the primary agentic coding tool (highest current demand)
- Support for users who do **not** currently have their own cloud computing setup (no existing Azure subscription or AWS account)
- A single, centrally managed Microsoft Azure subscription shared across the user population
- Basic onboarding documentation and getting-started guidance
- **Simplified chargeback mechanism** — charges submitted to Banner via CSV file imports (flat-file integration)
- **Basic security settings** — access controls, API key management, and baseline security configuration for the shared Azure subscription

**Chargeback Workflow — User-to-Budget Mapping:**

Users are provisioned in a flat structure. Each user entry is associated with a **budget number / index** that determines where their usage costs are charged. At billing time the following process occurs:

1. **Track** — Individual user consumption is recorded against the shared Azure subscription.
2. **Aggregate** — All user charges are rolled up by budget number / index, producing a total cost per index for the billing period.
3. **Notify** — The aggregated total for each budget number / index is sent to the responsible **principal investigator (PI) or budget owner** for review.
4. **Submit** — After review, the charges are submitted to the billing system (Banner) via CSV file import.

**Chargeback Risk — Budget/Index Validation (Phase 1 Critical Concern):**

university.edu is currently transitioning from Banner to Workday. In Phase 1, chargebacks will be processed through Banner. The key risk is **funds management**: if a budget number / index provided by a department or PI does not have sufficient funding, the IT department will have already incurred the expense (e.g., the Azure bill has been paid), but the charge cannot be posted to the index. In this scenario, the IT department absorbs the loss. Phase 1 must therefore ensure that the chargeback mechanism includes validation or controls to mitigate this risk before services are consumed.

### Phase 2 — Extended POC (Tool Diversity)

**Goal:** Expand the set of supported agentic coding tools, LLM providers, and cloud platforms.

**Should Have requirements:**

- **Additional cloud LLM services:**
  - **AWS Bedrock**
- **Additional agentic coding client tools:**
  - OpenAI Codex
  - Google CLI
  - OpenCode
- **Additional LLM models:**
  - Groq
  - ChatGPT (OpenAI)
  - Gemini (Google)
  - Others as demand warrants
- Multi-cloud provisioning options (AWS, GCP)
- Broader endpoint support and configuration profiles
- Enhanced training materials and workshops

### Phase 3 — Mature Financial Management & Compliance

**Goal:** Deliver proactive budget management, mature chargeback integration with Workday, formal architecture and security reviews, and operational maturity.

**Nice to Have requirements:**

- **Mature chargeback integration with Workday** — replacing the Phase 1 Banner CSV process as the university completes its ERP transition
- Departmental and grant-level chargeback reporting
- Proactive budget alerts and spending controls
- Real-time budget/index validation against Workday fund balances
- Usage analytics and cost optimization recommendations
- **Architecture Review** — formal review of the service architecture for scalability, reliability, and maintainability
- **Cybersecurity Review** — formal security assessment, threat modeling, and compliance validation
- **GitHub.com integration** — source code management, collaboration workflows, and repository provisioning tied to the service

### Phase 4 — University-Scale Adoption

**Goal:** Scale the service across the full university population with self-sustaining operations.

**Nice to Have requirements:**

- **ServiceNow onboarding** — formal service catalog entry, request workflows, and intake automation
- University-wide marketing and adoption campaigns
- Scalable training and certification programs
- Automated provisioning and lifecycle management
- Mature security posture reviews and compliance reporting

---

## Guiding Principles

### Eat Your Own Dog Food

The IT department delivering this service will itself use agentic coding tools in the development and operation of the service. The way the IT team consumes agentic coding features should mirror the experience provided to students and researchers. Development of the service infrastructure, automation, and documentation should be assisted by the same agentic coding capabilities being offered.

---

*This is a living document. It will evolve as requirements are refined and phases are delivered.*
