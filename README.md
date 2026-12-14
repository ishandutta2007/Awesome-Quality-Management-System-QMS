# Awesome-Quality-Management-System-QMS

# Top Quality Management System (QMS) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on CAPA, Document Control, ISO Compliance & Self-Hosted Quality Workflows*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Quality Management Systems (QMS)**. These tools help regulated organizations manage documents, corrective actions, audits, training, and supplier quality—maintaining compliance with ISO 9001, ISO 13485, FDA QMSR, and IATF 16949 without drowning in spreadsheets.

**Examples** include MasterControl, Veeva Vault QMS, ETQ Reliance, Qualio, Greenlight Guru, TrackWise Digital, Arena QMS, Dot Compliance, Intellect QMS, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, with a critical caveat: **open-source QMS scaffolds are not audit-ready out of the box**. OpenQMS is a Git-native generator that resolves regulatory bundles into traceability matrices for 8 verticals . ERPNext provides native Quality Inspection and CAPA modules . `senrecep/qms` is a full-featured document control and CAR platform built to ISO 9001 . The **Tidepool qmsOS** is notable for achieving **ISO 13485:2016 certification** while being open source—but it is a documentation blueprint on Jira/Confluence, not a standalone software product . The gap versus SaaS is validation: no open-source project ships with the 21 CFR Part 11 audit trails, electronic signatures, and software validation packs that regulated environments require without additional work .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Qualio](https://www.qualio.com/pricing)**  
  Life science eQMS with document control, training, supplier quality, and CAPA. Plans start at **$25,000/year** with unlimited basic users; AI Copilot, gap analysis, and automated evidence collection included in every plan. SOC 2 and ISO 27001 certified .

- **[Greenlight Guru](https://www.greenlight.guru/quality-pricing)**  
  MedTech-only eQMS with design controls, ISO 14971 risk management, CAPA, and closed-loop traceability. Estimated **~$30K+/year** for functional packages, with 3-year minimum contracts reported. No free trial; workflows are prescriptive but audit-tested .

- **[MasterControl](https://www.mastercontrol.com/)**  
  Enterprise QMS with document control, training, audits, CAPA, and supplier management. Widely deployed in pharma, medical devices, and manufacturing.

- **[Veeva Vault QMS](https://www.veeva.com/)**  
  Cloud QMS built on Veeva Vault, deeply integrated with Veeva's regulatory and clinical suite for life sciences.

- **[ETQ Reliance](https://www.etq.com/)**  
  Enterprise QMS with configurable workflows for CAPA, nonconformance, audits, and supplier quality.

- **[TrackWise Digital](https://www.trackwise.com/)**  
  Sparta Systems' cloud QMS for life sciences, covering CAPA, deviations, complaints, and change control.

- **[Arena QMS](https://www.arenasolutions.com/)**  
  QMS with integrated PLM capabilities for medical device and electronics manufacturers.

- **[Dot Compliance](https://www.dotcompliance.com/)**  
  QMS built on Salesforce for life sciences, with CAPA, document control, and training.

- **[Intellect QMS](https://www.intellect.com/)**  
  No-code QMS platform with configurable applications for quality, compliance, and EHS.

- **[FlinkISO](https://flinkiso.com/)**  
  Source-available QMS with a **free self-hosted tier** (unlimited users, all modules, no expiry). Paid hosted plans from $80/month. **Licensing caveat**: restricts redistribution and requires branding; OpenRegulatory characterizes it as source-available, not fully open source .

## Open-Source GitHub Projects

- **[IridiumSoftware/OpenQMS](https://github.com/IridiumSoftware/OpenQMS)**  
  GitHub-native QMS **generator** (v0.71.0) that resolves a `(product, jurisdictions, standards, modules)` bundle into a complete QMS scaffold with **bidirectional clause-to-artifact traceability**. Covers 8 verticals (medical devices, aerospace, automotive, pharma, food safety, etc.) with **119 document templates** and **1,031 clause bindings**. CLI commands for resolve, validate, trace, and coverage. **Mechanically enforces** that every in-scope clause is addressed by at least one artifact . **Best for**: teams wanting a version-controlled, Git-native QMS scaffold with traceability built in—not a validated software product.

- **[senrecep/qms](https://github.com/senrecep/qms)**  
  Full-featured QMS for **document management and Corrective Action Requests (CAR)** built to ISO 9001. Features multi-level approval workflows, controlled distribution with read-confirmation tracking, revision control, role-based access, real-time notifications (SSE/Redis), audit trail with before/after state, and an 8-step CAR workflow (Root Cause → Immediate Action → Planned Action → Results → Closure). Docker Compose deployment with PostgreSQL and Redis . **Best for**: organizations needing a self-hosted document control and CAPA platform with a modern stack.

- **[ERPNext Quality Module](https://github.com/frappe/erpnext)**  
  Open-source ERP (GPL-3.0) with **native Quality Inspections, Quality Action (CAPA), Quality Procedures, and Lot Traceability** linked to purchase orders, work orders, and stock receipts . **Best for**: manufacturers already running ERPNext or wanting QMS embedded in an ERP rather than as a standalone system.

- **[Tidepool qmsOS](https://www.tidepool.org/blog/tidepools-open-source-qms-gets-iso-13485-certified)**  
  **ISO 13485:2016 certified** open-source QMS blueprint for Software as a Medical Device (SaMD). Built on Google Workspace, Jira, Confluence, and Slack—not a standalone software product. Includes clause-by-clause mapping to ISO 13485 and IMDRF SaMD N23. TÜV SÜD America audited and certified the system . **Best for**: SaMD startups wanting a certified, agile-compatible QMS template they can adopt and adapt—requires their existing tool stack.

- **[zavora-ai/mcp-qms](https://github.com/zavora-ai/mcp-qms)**  
  QMS **MCP Server** with 31 tools for food & beverage and manufacturing agents. Models quality event → corrective action loops with **enforced interlocks**: batch release gated on passing QC tests and no open NCR; HACCP breach auto-raises critical NCR; critical NCRs cannot close without CAPA; CAPA closure requires verified effectiveness. Immutable audit trail for NCRs and CAPAs . **Best for**: teams building AI-agent-driven quality workflows with enforced quality discipline.

### Additional Strong Open-Source Options

- **Open-Industry-System/OpenQMS** — Full-stack manufacturing QMS supporting IATF 16949, 8D/CAPA, AIAG-VDA 7-Step PFMEA, Control Plans, SPC, and SCAR .
- **saturnis-io/cassini** — Dedicated SPC engine with real-time control charts, Cp/Cpk/Pp/Ppk capability metrics, Gage R&R, and FAI tracking .
- **Enterprise-DNA-OS/quality-management-for-claude-code** — MIT-licensed QMS as a PostgreSQL database + CLI commands for Claude Code. 25 CLI commands, 29 slash recipes. **Explicitly not validated** for pharma/medical devices .
- **IridiumSoftware Open QMS (Git-native generator)** — Converts Markdown/YAML into versioned PDF compliance manuals with clause traceability matrices .

**Frameworks for building custom systems**: For **Git-native QMS with traceability**, **IridiumSoftware/OpenQMS** generates a scaffold and enforces clause-to-artifact coverage . For **document control and CAPA**, **senrecep/qms** provides a working Docker-deployable platform . For **manufacturing QMS inside an ERP**, **ERPNext** covers inspections, CAPA, and lot traceability . For **AI-agent quality workflows with enforced interlocks**, **mcp-qms** demonstrates gated batch release and CAPA discipline . For **SaMD startups**, **Tidepool qmsOS** is the only open-source QMS with an actual ISO 13485 certification—but it is a template, not a product . **None of these are audit-ready out of the box for FDA/ISO regulated environments without software validation, electronic signature implementation, and procedural controls** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical caveat for regulated environments**: Open-source QMS projects are **not validated software**. FDA QMSR, ISO 13485, and EU MDR require software validation (CSV/CSA), 21 CFR Part 11-compliant electronic signatures, and audit trails. Using non-validated systems for GxP records poses severe compliance risks . **Tidepool qmsOS** achieved certification as a documentation blueprint on existing tools, not as a standalone product .
- **FlinkISO is source-available, not open source**: Its license restricts redistribution and commercial use without agreement .
- **SaaS pricing varies significantly**: Qualio starts at $25K/year ; Greenlight Guru estimated at $30K+/year with 3-year contracts . Implementation fees (20–50% of first-year subscription) are often separate .
- **OpenQMS is a generator, not a QMS platform**: It produces documentation scaffolds and traceability matrices; you still need to operate the quality system, conduct audits, and maintain records .

---

**Made for quality managers, regulatory affairs professionals, and engineers evaluating QMS infrastructure.**  
Let's be honest about the gap between open-source QMS scaffolding and validated, audit-ready systems.
