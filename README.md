# SAP MM Procurement Specialist — Functional Case Studies & Strategy Reports

**Intern:** Shaikh Alfishan  
**Domain:** SAP Materials Management (SAP MM / S/4HANA)  
**Program:** Yuva Intern — SAP MM Procurement Specialist Virtual Internship (Delhi Track)  
**Duration:** December 2026 – January 2027 (4 Weeks)

---

## 📌 Overview
This repository documents end-to-end functional consulting deliverables, procurement frameworks, and simulated enterprise case studies developed during the 4-week **SAP MM Procurement Specialist** virtual internship. Each weekly module translates supply chain best practices into concrete SAP S/4HANA Materials Management configurations, transaction flows, and risk controls.

---

## 📂 Weekly Deliverables & Progress

| Week | Module / Focus Area | Key SAP MM Concepts & T-Codes Covered | Deliverable |
| :--- | :--- | :--- | :--- |
| **Week 1** | **Procurement Planning & Strategy Formulation** | MRP (`MD01`, `MD02`, `MD04`), Material Master (`MM01`/`MM02`), Purchase Requisitions (`ME51N`), Info Records (`ME11`), Source Lists (`ME01`), Quota Arrangements (`MEQ1`), Vendor Evaluation (`ME61`), Outline Agreements (`ME31K`, `ME31L`), Auto-PO (`ME59N`), P2P Execution (`ME21N`, `MIGO`, `MIRO`), FI-MM Integration (`OBYC`) | [Week 1 Strategy Report (DOCX)](./https://github.com/AlfishanShaikh/sap-mm-procurement-internship/blob/f8c4004fbf3617bda9bb64b02f0c95f24720bfd1/Week-01-Procurement-Planning-Strategy/Week%201%20%E2%80%94%20Procurement%20Planning%20%26%20Strategy%20Formulation%20in%20SAP%20MM.pdf) |
| **Week 2** | **Vendor Evaluation & Master Data Management** | Business Partner / Vendor Master, Material Master Governance, Weighted Vendor Scorecards (`ME61`), Data Integrity Controls | *In Progress* |
| **Week 3** | **Purchase Order Processing & Automation** | End-to-End P2P Cycle (`ME51N` → `ME21N` → `MIGO` → `MIRO`), Release Strategies, Workflow & EDI Automation | *Upcoming* |
| **Week 4** | **Performance Metrics & Continuous Improvement** | Procurement KPIs, GR/IR Clearing (`MB5S`), Cycle Time & Spend Analytics, Process Optimization | *Upcoming* |

---

## 🔍 Week 1 Highlight: Strategic Procurement Planning (`Apex Auto Components Ltd.`)
* **Problem Statement:** High maverick spot spending (42%), manual spreadsheet reorder tracking causing line stoppages, and 18-day invoice reconciliation delays across 4,500 active SKUs.
* **SAP MM Solution Architecture:**
  * **Demand Planning:** Segmented critical A-class materials under Deterministic MRP (`PD`) and Reorder Point Planning (`VB`) with calibrated safety stocks.
  * **Sourcing & Contracts:** Consolidated 85 suppliers down to 18 preferred partners using `ME61` scorecards, locking pricing via Quantity Contracts (`ME31K`) and Scheduling Agreements (`ME31L`).
  * **Risk & Automation Controls:** Enforced mandatory Source Lists (`ME01`), 70/30 dual-sourcing Quota Arrangements (`MEQ1`), 3-tier PO Release Strategies, `ME59N` auto-PO generation, and GR-Based Invoice Verification (`MIRO`).
* **Projected Impact:** 8.5% direct material cost savings, 88% faster PR-to-PO cycle time (<4 hours), and 98% first-time invoice match accuracy.

---

## 🛠️ Core SAP MM Competencies Demonstrated
* **Master Data & Sourcing:** Material Master (`MM01`), Purchasing Info Records (`ME11`), Source Lists (`ME01`), Quota Arrangements (`MEQ1`)
* **Procure-to-Pay (P2P) Cycle:** PR (`ME51N`), RFQ & Comparison (`ME41`/`ME47`/`ME49`), PO (`ME21N`/`ME59N`), Goods Receipt (`MIGO`), Invoice Verification (`MIRO`)
* **Contracts & Governance:** Quantity/Value Contracts (`ME31K`), Scheduling Agreements (`ME31L`), Vendor Evaluation (`ME61`), Release Strategies, GR/IR Reconciliation (`MB5S`)
