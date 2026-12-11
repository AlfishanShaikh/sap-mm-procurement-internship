# SAP MM Procurement Specialist — Functional Case Studies & Strategy Reports

**Intern:** Shaikh Alfishan  
**Domain:** SAP Materials Management (SAP MM / S/4HANA)  
**Program:** Yuva Intern — SAP MM Procurement Specialist Virtual Internship (Delhi Track)  
**Duration:** December 2026 – January 2027 (4 Weeks)

---

## 📌 Overview
This repository documents end-to-end functional consulting deliverables, procurement frameworks, and simulated enterprise case studies developed during the 4-week **SAP MM Procurement Specialist** virtual internship. Each weekly module translates supply chain best practices into concrete SAP S/4HANA Materials Management configurations, transaction flows, master data controls, and risk mitigation strategies.

---

## 📂 Repository Structure

```text
sap-mm-procurement-internship/
├── README.md
├── Week-01-Procurement-Planning-Strategy/
│   ├── Week1_Procurement_Planning_Strategy_SAP_MM.docx
│   ├── Week1_Procurement_Planning_Strategy_SAP_MM.pdf
│   └── Week1_Interview_Study_Notes_SAP_MM.pdf
└── Week-02-Vendor-Evaluation-Master-Data/
    ├── Week2_Vendor_Evaluation_Master_Data_SAP_MM.docx
    └── Week2_Vendor_Evaluation_Master_Data_SAP_MM.pdf
```

---

## 📊 Weekly Deliverables & Progress

| Week | Module / Focus Area | Key SAP MM Concepts & T-Codes Covered | Status & Deliverables |
| :--- | :--- | :--- | :--- |
| **Week 1** | **Procurement Planning & Strategy Formulation** | MRP (`MD01`, `MD02`, `MD04`), Material Master (`MM01`/`MM02`), Purchase Requisitions (`ME51N`), Info Records (`ME11`), Source Lists (`ME01`), Quota Arrangements (`MEQ1`), Vendor Evaluation (`ME61`), Outline Agreements (`ME31K`, `ME31L`), Auto-PO (`ME59N`), P2P Execution (`ME21N`, `MIGO`, `MIRO`), FI-MM Integration (`OBYC`) | ✅ **Completed**<br>[Report (PDF)](./Week-01-Procurement-Planning-Strategy/Week1_Procurement_Planning_Strategy_SAP_MM.pdf) \| [Report (DOCX)](./Week-01-Procurement-Planning-Strategy/Week1_Procurement_Planning_Strategy_SAP_MM.docx) \| [Interview Notes (PDF)](./Week-01-Procurement-Planning-Strategy/Week1_Interview_Study_Notes_SAP_MM.pdf) |
| **Week 2** | **Vendor Evaluation & Master Data Management** | Vendor Evaluation (`ME61`, `ME65`, `ME6H`), Business Partner / Vendor Master (`BP`/`XK01`/`XK05`), Material Master Governance (`MM01`/`MM02`/`MM06`), Info Records (`ME11`/`ME12`), Source Lists (`ME01`), Quota Arrangements (`MEQ1`), GR-Based Invoice Verification (`MIRO`) | ✅ **Completed**<br>[Report (PDF)](./Week-02-Vendor-Evaluation-Master-Data/Week2_Vendor_Evaluation_Master_Data_SAP_MM.pdf) \| [Report (DOCX)](./Week-02-Vendor-Evaluation-Master-Data/Week2_Vendor_Evaluation_Master_Data_SAP_MM.docx) |
| **Week 3** | **Purchase Order Processing & Automation** | End-to-End P2P Cycle (`ME51N` → `ME21N` → `MIGO` → `MIRO`), Release Strategies, Workflow & EDI Automation | ⏳ *Upcoming* |
| **Week 4** | **Performance Metrics & Continuous Improvement** | Procurement KPIs, GR/IR Clearing (`MB5S`), Cycle Time & Spend Analytics, Process Optimization | ⏳ *Upcoming* |

---

## 🔍 Case Study Highlights (`Apex Auto Components Ltd.`)

### Week 1 — Strategic Procurement Planning
* **Problem Statement:** High maverick spot spending (42%), manual spreadsheet reorder tracking causing assembly line stoppages, and 18-day invoice reconciliation delays across 4,500 active SKUs.
* **SAP MM Solution:**
  * Segmented top 600 A-class/critical materials under Deterministic MRP (`PD`) and Reorder Point Planning (`VB`) with calibrated safety stocks.
  * Consolidated 85 suppliers into 18 preferred partners using `ME61` scorecards, locking pricing via Quantity Contracts (`ME31K`) and Scheduling Agreements (`ME31L`).
  * Enforced mandatory Source Lists (`ME01`), 70/30 dual-sourcing Quota Arrangements (`MEQ1`), 3-tier PO Release Strategies, `ME59N` auto-PO generation, and GR-Based Invoice Verification (`MIRO`).
* **Projected Impact (6 Months):** 8.5% direct material cost savings (~INR 14.2 Cr), 88% faster PR-to-PO cycle time (<4 hours), zero critical fastener stockouts, and 98% first-time invoice match accuracy.

### Week 2 — Vendor Evaluation & Master Data Management
* **Problem Statement:** Risk of selecting suppliers purely on lowest upfront price and operational exposure from duplicate vendor records, outdated lead times, and wrong Valuation Classes.
* **SAP MM Solution:**
  * Built a weighted 100-point supplier scorecard in `ME61` across **Cost (30%), Quality (30%), Reliability/Delivery (25%), and Compliance/Service (15%)** for an annual INR 8 Crore alloy fastener contract.
  * **Awarded 70% volume** to Vendor A (*Bharat Precision* — **88.0/100**) via Quantity Contract (`ME31K`) and **30% volume** to Vendor B (*Kalyani Fasteners* — **80.8/100**) via Quota Arrangement (`MEQ1`).
  * Placed Vendor C (*Apex Trade Links* — **74.9/100**, lowest price but high defects/delays) on a **6-month probation block** in the Source List (`ME01`).
  * Defined a Master Data Risk Matrix covering duplicate checks (`BP`/`XK05`), Accounting view role restrictions (`MM01`/`OBYC`), quarterly lead-time audits (`ME12`/`ME2N`/`MB51`), dual-control bank approvals, and obsolescence flags (`MM06`).

---

## 🛠️ Core SAP MM Competencies Demonstrated
* **Master Data & Governance:** Material Master (`MM01`/`MM02`/`MM06`), Business Partner / Vendor Master (`BP`/`XK01`/`XK05`), Purchasing Info Records (`ME11`/`ME12`), Source Lists (`ME01`), Quota Arrangements (`MEQ1`)
* **Vendor Evaluation & Sourcing:** Multi-criteria scoring (`ME61`, `ME65`, `ME6H`), RFQ & Comparison (`ME41`/`ME47`/`ME49`), Quantity/Value Contracts (`ME31K`), Scheduling Agreements (`ME31L`)
* **Procure-to-Pay (P2P) & Controls:** PR (`ME51N`), PO (`ME21N`/`ME59N`), Goods Receipt (`MIGO`), Invoice Verification (`MIRO`), Release Strategies, FI-MM Automatic Account Determination (`OBYC`), GR/IR Reconciliation (`MB5S`)