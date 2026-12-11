# 💼 End-to-End Business Analysis & Systems Architecture Portfolio

[![Domain](https://img.shields.io/badge/Domain-Supply%20Chain%20%26%20E--Commerce-blue)](#)
[![Role](https://img.shields.io/badge/Role-Business%20Analyst%20%7C%20Data%20Analyst-brightgreen)](#)
[![Methodologies](https://img.shields.io/badge/Methodologies-BPMN%202.0%20%7C%20UML%20%7C%20Agile%20%7C%20SQL-orange)](#)
[![Agile Tracking](https://img.shields.io/badge/Agile%20Tracking-Jira%20Software-0052CC)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📌 Executive Summary

This repository documents the complete 5-phase lifecycle delivery of the **Sales Order Fulfillment Portal (`SOF`)**—an **Enterprise Real-Time Inventory & Order Synchronization Microservice**. It translates business problems into technical architecture, functional specifications, analytical SQL queries, and end-to-end Agile delivery in Jira through the **`v1.0 - Core Order MVP`** release.

---

## 📁 Repository Structure & Artifact Index

| Phase | Directory | Key Artifacts | Focus & Deliverables |
| :--- | :--- | :--- | :--- |
| **Phase 1** | [`phase-1-initiation/`](./phase-1-initiation/) | `BRD.md` | Business case, 5 Whys root cause analysis, RACI matrix |
| **Phase 2** | [`phase-2-architecture/`](./phase-2-architecture/) | `inventory_sequence_diagram.png` | AS-IS vs. TO-BE process flows, UML sequence diagrams |
| **Phase 3** | [`phase-3-requirements/`](./phase-3-requirements/) | `SRS.md`, `RTM.csv` | IEEE 830 SRS, Gherkin BDD user stories, Traceability Matrix |
| **Phase 4** | [`phase-4-analytics/`](./phase-4-analytics/) | `schema.sql`, `queries.sql`, `dashboard_spec.md` | OLTP/OLAP DDL schemas, CTE/Window function SQL, Power BI DAX specs |
| **Phase 5** | [`phase-5-governance/`](./phase-5-governance/) | `WBS.md`, `UAT_Test_Suite.csv`, `Change_Request_Template.md`, `RELEASE_NOTES.md`, `screenshots/` | Work Breakdown Structure, UAT execution, Change Control, Jira Sprint 1 & `v1.0` Release |

---

## 🛠️ Project Phase Breakdown

### Phase 1: Initiation & Business Requirements (BRD)
- Identified core business drivers: **14.2% order cancellation rate** and **$180,000 lost revenue** due to inventory overselling.
- Defined project scope, stakeholder alignment, and RACI governance matrix.

### Phase 2: Systems Architecture & Sequence Flows
- Designed real-time event-driven transaction flows between Storefront UI, API Gateway, Inventory Microservice, and Database.

![Inventory Sequence Diagram](./phase-2-architecture/inventory_sequence_diagram.png)

### Phase 3: Requirements Engineering & Agile Backlog
- Formatted IEEE 830 compliant **Software Requirements Specifications (SRS)** covering Functional (FR) and Non-Functional Requirements (NFR).
- Modeled Behavior-Driven Development (BDD) scenarios using **Gherkin syntax** (*Given / When / Then*).
- Maintained 100% requirements-to-test coverage via the **Requirements Traceability Matrix (RTM)**.

### Phase 4: Data Analytics & Executive BI Reporting
- Designed **OLTP 3NF** transactional database tables and **OLAP Star Schema** analytical data warehouses in PostgreSQL.
- Authored complex analytical queries utilizing **Common Table Expressions (CTEs)** and **Window Functions** (`LAG()`, `OVER()`) to track stock velocity and lost revenue.
- Defined Executive Power BI dashboard specs and dynamic **DAX measures**.

### Phase 5: Agile Project Governance, Quality Assurance & Release
- Structured a 5-level **Work Breakdown Structure (WBS)** for scope management.
- Executed **User Acceptance Testing (UAT)** scripts to validate business pass/fail criteria.
- Managed scope change requests using a standardized **Change Control Request (CR)** impact analysis framework.
- Managed Sprint 1 execution in **Jira Software**, automated workflow `Done` resolution rules, and published formal **[v1.0 Release Notes (`RELEASE_NOTES.md`)](./phase-5-governance/RELEASE_NOTES.md)**.

---

## 🚀 Agile Delivery & Release Execution (`v1.0 - Core Order MVP`)

* **Project Space:** Sales Order Fulfillment Portal (`SOF`)
* **Sprint:** SOF Sprint 1 (`20 / 20` Story Points Completed)
* **Release Version:** `v1.0 - Core Order MVP` (Released: December 24, 2026) — [View Release Notes](./phase-5-governance/RELEASE_NOTES.md)
* **Custom Workflow:** `Backlog` → `Ready for Dev` → `In Progress` → `In QA / UAT` → `Done` *(with post-function auto-resolution)*

### Sprint 1 Requirements-to-Release Traceability

| Req ID | Jira Key | Work Item | Type | Points | Status & Resolution |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `REQ-FR-001` | `SOF-4` | Customer submits online purchase order via web portal *(includes subtasks `SOF-10`–`SOF-12`)* | Story | 5 | Done (UAT Signed Off) |
| `REQ-FR-002` | `SOF-5` | System checks real-time ERP inventory upon order submission | Story | 8 | Done (UAT Signed Off) |
| `REQ-FR-003` | `SOF-6` | Notify customer and flag backorder when stock is insufficient | Story | 3 | Done (UAT Signed Off) |
| — | `SOF-8` | Configure Warehouse ERP sandbox API authentication keys | Task | 2 | Done |
| — | `SOF-9` | Stock reservation fails when order quantity equals exact remaining stock | Bug | 2 | Done (Verified Fix) |

### Jira Execution Evidence

* **5-Column Agile Board (`SOF Sprint 1`):**
  ![Active Sprints Board](./phase-5-governance/screenshots/active-sprints.png)

* **Completed Work Items & Automated Resolution:**
  ![Project List View](./phase-5-governance/screenshots/list-resolved.png)

* **Project Summary Dashboard & Epic Progress:**
  ![Summary Dashboard](./phase-5-governance/screenshots/summary-dashboard.png)

* **Official Version Release (`v1.0 - Core Order MVP`):**
  ![Releases View](./phase-5-governance/screenshots/releases-v1.png)

---

## 🧰 Tools & Technologies
- **Diagramming & Modeling:** Mermaid.ai, PlantUML, BPMN 2.0
- **Requirements & Governance:** IEEE 830, ISO 29148, Gherkin BDD, RTM, WBS
- **Agile & Project Management:** Jira Software (Scrum Boards, Custom Workflows, Release Management)
- **Data Engineering & Analytics:** PostgreSQL, SQL (CTEs, Window Functions), Power BI, DAX
- **Version Control:** Git, GitHub
