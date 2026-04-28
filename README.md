# ⚖️ FairCheck — AI Bias Detection Platform

> [cite_start]**Detect bias in AI decisions, automatically.** A completely free, zero-code, browser-based platform designed to identify and address discriminatory patterns in automated decision-making systems[cite: 6, 10]. 
> 
> [cite_start]*Developed by Team Aura Innovators for the Google Solution Challenge 2026[cite: 2].*

---

## 📑 Table of Contents
1. [Overview & Problem Statement](#-overview--problem-statement)
2. [Unique Selling Proposition (USP)](#-unique-selling-proposition-usp)
3. [Comprehensive Feature List](#-comprehensive-feature-list)
4. [System Architecture & Process Flow](#-system-architecture--process-flow)
5. [Technology Stack](#-technology-stack)
6. [Implementation Economics](#-implementation-economics)
7. [Getting Started (Local Development)](#-getting-started)
8. [Important Links](#-important-links)
9. [Team](#-team)

---

## 🌍 Overview & Problem Statement

[cite_start]**Challenge:** [Unbiased AI Decision] — Ensuring Fairness and Detecting Bias in Automated Decisions[cite: 4, 5].

[cite_start]As organizations increasingly rely on automated systems to drive critical decisions in hiring, loan approvals, and university admissions, hidden biases can inadvertently lead to systemic discrimination[cite: 7]. [cite_start]Traditional bias detection tools often present a steep barrier to entry, requiring specialized coding skills, expensive data science consultants, or the risk of uploading sensitive data to third-party cloud servers[cite: 10].

**Solution:** FairCheck democratizes AI fairness. [cite_start]It allows anyone—regardless of their technical background—to run comprehensive, real-time fairness audits on their decision datasets[cite: 11]. [cite_start]By simply dragging and dropping a CSV file, organizations receive actionable debiasing recommendations in under five minutes[cite: 7, 11].

---

## 💎 Unique Selling Proposition (USP)

FairCheck uniquely sets itself apart from existing solutions through three core pillars:
* [cite_start]**Zero-Code Accessibility:** Empowers HR teams, compliance officers, and non-technical stakeholders to audit AI models without writing a single line of code[cite: 10, 11].
* **End-to-End Remediation:** Goes beyond merely flagging bias. [cite_start]It delivers a complete pipeline from detection to an actionable, step-by-step debiasing roadmap[cite: 13, 16].
* [cite_start]**Absolute Data Privacy:** Processes 100% of the data locally on the user's device (within the browser)[cite: 7, 17]. [cite_start]No data ever leaves the system, guaranteeing compliance with strict data protection regulations like GDPR, DPDP, and HIPAA[cite: 29].

---

## ✨ Comprehensive Feature List

* [cite_start]**Intuitive Data Ingestion:** Drag-and-drop CSV upload with automatic detection of dataset structure, columns, and records[cite: 20].
* [cite_start]**Multi-Attribute Scanning:** Simultaneously analyzes bias across protected groups including Gender, Age, Race, Religion, Disability, and Nationality[cite: 21].
* [cite_start]**Advanced Fairness Metrics:** Evaluates data using industry-standard metrics such as Demographic Parity, Equal Opportunity, and Equalized Odds[cite: 7, 22].
* [cite_start]**Legal Compliance Checking:** Automatically computes disparity ratios and flags violations against the standard legal 80% rule threshold[cite: 7, 23].
* [cite_start]**Scoring & Visualization:** Generates an easy-to-understand Fairness Score (0–100) and categorizes bias severity (High, Medium, Low)[cite: 24, 25]. [cite_start]Includes visual dashboards utilizing bar charts and radar charts[cite: 26].
* [cite_start]**Actionable Roadmaps:** Provides specific, actionable debiasing strategies across pre-processing (e.g., Reweighing), in-processing (e.g., Adversarial Debiasing), and post-processing (e.g., Equalized Odds Calibration) stages[cite: 7, 28].
* [cite_start]**Exportable Audit Reports:** Generates download-ready JSON and CSV reports for internal audits and regulatory compliance[cite: 7, 30].

---

## ⚙️ System Architecture & Process Flow

FairCheck is designed with a robust, privacy-first client-side architecture. 

### Core Process Flow
1. [cite_start]**Upload Dataset (Step 1):** User drags and drops a CSV file or uses pre-loaded sample data[cite: 32].
2. [cite_start]**Configure Analysis (Step 2):** User selects sensitive attributes, desired fairness metrics, and legal thresholds[cite: 32].
3. [cite_start]**Parse & Detect (Step 3):** PapaParse reads the CSV entirely in-browser, detecting data types and target columns[cite: 32].
4. [cite_start]**Compute Disparity Ratios (Step 4):** The analytical engine computes Demographic Parity and Equal Opportunity[cite: 32].
5. **Rule Evaluation:** The system checks if the disparity ratio falls below the defined threshold (e.g., 80% rule). [cite_start]If Yes, bias is flagged (High/Medium); if No, the attribute passes the check[cite: 32].
6. [cite_start]**Generate Results (Step 5):** The UI renders the overall Fairness Score, visual charts, and specific remediation recommendations[cite: 32].
7. [cite_start]**Export Report (Step 6):** User downloads the final audit file in JSON or CSV format[cite: 32].

---

## 💻 Technology Stack

Currently, the prototype operates entirely on the frontend to ensure privacy and accessibility. 

* [cite_start]**Frontend:** HTML, CSS, JavaScript, Google Fonts[cite: 35].
* [cite_start]**Data Processing & Visualization:** Chart.js, Papa Parse[cite: 35].
* [cite_start]**Bias Engine:** Custom Client-side JS implementing the 80% Rule and Key Metrics (DP, EO, EOD, CP)[cite: 36].
* [cite_start]**Data Handling:** CSV (Input) • JSON/CSV (Export)[cite: 38].
* [cite_start]**Deployment:** Static HTML hosted via GitHub Pages / Netlify[cite: 39].
* [cite_start]**Future Backend (For enterprise features):** Python, FastAPI/Flask, Pandas, NumPy, IBM AIF360, Fairlearn[cite: 37].

---

## 📈 Implementation Economics

Our phased development approach ensures low initial overhead while scaling up to a fully managed product. 

* **Phase 1: Prototype (Current):** ₹0 cost. [cite_start]Self-built using open-source libraries (Chart.js, PapaParse) and free hosting[cite: 41].
* [cite_start]**Phase 2: MVP (3 Months):** Estimated at ₹42,000[cite: 41].
* [cite_start]**Phase 3: Full Product (6 Months):** Estimated at ₹1.2L, with ongoing operations estimated at ₹18,000/month[cite: 41]. [cite_start]Includes costs for a Python backend, cloud servers (AWS/GCP), API integration, and security auditing[cite: 41].

---

## 🚀 Getting Started

Because FairCheck is a completely client-side application, getting it running locally requires zero configuration.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/faircheck.git
   ```
2. **Navigate to the directory:**
   ```bash
   cd faircheck
   ```
3. **Run the App:**
   Simply double-click the `index.html` file to open it in any modern web browser. No local server, npm installs, or build processes are required!

---

## 🔗 Important Links

* [cite_start]**Live Working Prototype:** [Access FairCheck MVP](https://sage-raindrop-204d04.netlify.app/) [cite: 46, 47]
* [cite_start]**Demo Video (3 Minutes):** [Watch the walkthrough](https://melodious-gaufre-50dabf.netlify.app/) [cite: 45]

---

## 👥 Team

[cite_start]**Aura Innovators** [cite: 2]
* [cite_start]**Team Leader:** TRIJIT ROY [cite: 3]
