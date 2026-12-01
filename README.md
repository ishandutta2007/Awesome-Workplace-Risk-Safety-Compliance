# Awesome-Workplace-Risk-Safety-Compliance

# Top Workplace Risk & Safety Compliance Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on EHS Management, Incident Reporting & Regulatory Compliance*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workplace Risk & Safety Compliance**. These tools help organizations capture incidents, conduct inspections, manage corrective actions, track training, and maintain audit-ready compliance records—shifting safety programs from reactive paperwork to proactive risk management.

**Examples** include SafetyCulture, EHS Insight, VelocityEHS, Intelex, Cority, Benchmark Gensuite, Origami Risk, Vector Solutions, KPA, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting EHS consoles, transparent incident workflows, and privacy-respecting compliance tooling—ideal for construction firms, manufacturers, and safety teams building vendor-neutral systems without per-seat SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SafetyCulture (iAuditor)](https://safetyculture.com/)**  
  Workplace operations platform used by over 2 million workers in 180+ countries; combines digitized inspections, incident reporting, corrective actions, training delivery, lone worker safety, and environmental sensors in one mobile-first system .

- **[EHS Insight](https://www.ehsinsight.com/)**  
  AI-powered EHS and ESG platform covering incident management, audits, training, permits, chemical management, and sustainability reporting; offers offline mobile workflows, ISO 27001 certification, and SIF Precursor Detection AI .

- **[VelocityEHS](https://www.ehs.com/)**  
  Unified EHS and sustainability platform protecting over 10 million workers across 140 countries; Accelerate® platform spans safety, ergonomics, chemical management, operational risk, and ESG with AI-powered insights .

- **[Intelex](https://www.intelex.com/)**  
  EHSQ and sustainability management platform with modules for incident management, audits, training, document control, and ESG reporting; features Intelex AI for frontline reporting and data analysis .

- **[Cority](https://www.cority.com/)**  
  Converged EHS+ platform (CorityOne) unifying safety, health, environmental, quality, and sustainability; Cortex AI automates data entry and compliance tasks; trusted by 1,500 organizations including Dow, Toyota, and NASA .

- **[Benchmark Gensuite](https://benchmarkgensuite.com/)**  
  Configurable risk and EHS management platform with unified data architecture across safety, environmental compliance, sustainability, and quality; Genny AI embedded in workflows with mobile-first, offline-capable frontline tools .

- **[Origami Risk](https://www.origamirisk.com/)**  
  Integrated risk, safety, and insurance platform with EHS suite, claims management, and compliance workflows; configurable admin portal with AI-assisted validation and role-based access .

- **[Vector Solutions (Vector EHS Management)](https://www.vectorsolutions.com/)**  
  EHS management and training platform serving 34,000+ clients; combines incident tracking, inspections, and a strong training/LMS library, though users note personalization can require vendor assistance .

- **[KPA](https://www.kpaonline.com/)**  
  Safety management and workforce compliance software with strong LMS integration and regulatory compliance capabilities; commonly used in transportation and manufacturing sectors .

## Open-Source GitHub Projects

- **[BeaconHS](https://github.com/braedonsaunders/beaconhs)**  
  Open-source HSE platform built for industrial construction; covers incidents, inspections, hazard assessments, corrective actions (CAPA), training, equipment, PPE, permits, and a form builder—all with PostgreSQL row-level tenant isolation, audit trails, and built-in BI .

- **[Autonomous EHS Management](https://github.com/SafetyMP/Autonomous-EHS-Management)**  
  Self-hosted EHS console focused on incident management, CAPA workflows, and TRIR reporting with PostgreSQL as the system of record; Apache 2.0 licensed, Docker-based demo available, and explicitly human-in-the-loop for record closure .

### Additional Strong Open-Source Options

- **Open-source form builders (e.g., form.io, SurveyJS)** — Can be adapted for inspection checklists and incident intake forms when paired with a backend.
- **NocoDB / Baserow** — Open-source Airtable alternatives that can serve as lightweight incident trackers for small teams before committing to a full EHS platform.
- **Metabase / Superset** — Open-source BI tools for dashboarding EHS metrics (TRIR, DART, open CAPAs) on top of self-hosted databases.

**Frameworks for building custom systems**: Combine **BeaconHS** for a construction-focused HSE backbone with permits and inspections, **Autonomous EHS Management** for a lean incident-to-CAPA spine with TRIR reporting, and **Metabase** for compliance dashboards. Both projects use PostgreSQL, so a single database instance can support multiple safety workflows.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workplace safety software must comply with regional regulations (OSHA, ISO 45001, local labor laws); self-hosted solutions require you to validate that workflows meet your jurisdiction's recordkeeping and reporting requirements.
- Open-source EHS projects vary significantly in maturity; **Autonomous EHS Management** explicitly states it does not claim OSHA certification or serve as an official filing tool .
- SaaS platforms listed have their own pricing, data residency, and compliance certifications—verify current terms and security attestations before deployment.

---

**Made for safety managers, EHS coordinators, construction superintendents, and operations leaders building transparent, self-hostable safety systems.**  
Let's make workplace risk and safety compliance more open, auditable, and accessible.
