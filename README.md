# ⚖️ FairCheck — AI Bias Detection Platform

>**Detect bias in AI decisions, automatically.** A completely free, zero-code, browser-based platform designed to identify and address discriminatory patterns in automated decision-making systems[cite: 6, 10]. 
> 
> *Developed by Team Aura Innovators for the Google Solution Challenge 2026.*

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

**Challenge:** [Unbiased AI Decision] — Ensuring Fairness and Detecting Bias in Automated Decisions.

As organizations increasingly rely on automated systems to drive critical decisions in hiring, loan approvals, and university admissions, hidden biases can inadvertently lead to systemic discrimination. Traditional bias detection tools often present a steep barrier to entry, requiring specialized coding skills, expensive data science consultants, or the risk of uploading sensitive data to third-party cloud servers.

**Solution:** FairCheck democratizes AI fairness. It allows anyone—regardless of their technical background—to run comprehensive, real-time fairness audits on their decision datasets. By simply dragging and dropping a CSV file, organizations receive actionable debiasing recommendations in under five minutes.

---

## 💎 Unique Selling Proposition (USP)

FairCheck uniquely sets itself apart from existing solutions through three core pillars:
* **Zero-Code Accessibility:** Empowers HR teams, compliance officers, and non-technical stakeholders to audit AI models without writing a single line of code.
* **End-to-End Remediation:** Goes beyond merely flagging bias. It delivers a complete pipeline from detection to an actionable, step-by-step debiasing roadmap.
* **Absolute Data Privacy:** Processes 100% of the data locally on the user's device (within the browser). No data ever leaves the system, guaranteeing compliance with strict data protection regulations like GDPR, DPDP, and HIPAA.

---

## ✨ Comprehensive Feature List

* **Intuitive Data Ingestion:** Drag-and-drop CSV upload with automatic detection of dataset structure, columns, and records.
* **Multi-Attribute Scanning:** Simultaneously analyzes bias across protected groups including Gender, Age, Race, Religion, Disability, and Nationality.
* **Advanced Fairness Metrics:** Evaluates data using industry-standard metrics such as Demographic Parity, Equal Opportunity, and Equalized Odds.
* **Legal Compliance Checking:** Automatically computes disparity ratios and flags violations against the standard legal 80% rule threshold.
* **Scoring & Visualization:** Generates an easy-to-understand Fairness Score (0–100) and categorizes bias severity (High, Medium, Low). [Includes visual dashboards utilizing bar charts and radar charts].
* **Actionable Roadmaps:** Provides specific, actionable debiasing strategies across pre-processing (e.g., Reweighing), in-processing (e.g., Adversarial Debiasing), and post-processing (e.g., Equalized Odds Calibration) stages.
* **Exportable Audit Reports:** Generates download-ready JSON and CSV reports for internal audits and regulatory compliance.

---

## ⚙️ System Architecture & Process Flow

FairCheck is designed with a robust, privacy-first client-side architecture. 

### Core Process Flow
1. **Upload Dataset (Step 1):** User drags and drops a CSV file or uses pre-loaded sample data.
2. **Configure Analysis (Step 2):** User selects sensitive attributes, desired fairness metrics, and legal thresholds.
3. **Parse & Detect (Step 3):** PapaParse reads the CSV entirely in-browser, detecting data types and target columns.
4. **Compute Disparity Ratios (Step 4):** The analytical engine computes Demographic Parity and Equal Opportunity.
5. **Rule Evaluation:** The system checks if the disparity ratio falls below the defined threshold (e.g., 80% rule). If Yes, bias is flagged (High/Medium); if No, the attribute passes the check.
6. **Generate Results (Step 5):** The UI renders the overall Fairness Score, visual charts, and specific remediation recommendations.
7. **Export Report (Step 6):** User downloads the final audit file in JSON or CSV format.

---

## 💻 Technology Stack

Currently, the prototype operates entirely on the frontend to ensure privacy and accessibility. 

* **Frontend:** HTML, CSS, JavaScript, Google Fonts.
* **Data Processing & Visualization:** Chart.js, Papa Parse.
* **Bias Engine:** Custom Client-side JS implementing the 80% Rule and Key Metrics (DP, EO, EOD, CP).
* **Data Handling:** CSV (Input) • JSON/CSV (Export).
* **Deployment:** Static HTML hosted via GitHub Pages / Netlify.
* **Future Backend (For enterprise features):** Python, FastAPI/Flask, Pandas, NumPy, IBM AIF360, Fairlearn.

---

## 📈 Implementation Economics

Our phased development approach ensures low initial overhead while scaling up to a fully managed product. 

* **Phase 1: Prototype (Current):** ₹0 cost. Self-built using open-source libraries (Chart.js, PapaParse) and free hosting.
* **Phase 2: MVP (3 Months):** Estimated at ₹42,000.
* **Phase 3: Full Product (6 Months):** Estimated at ₹1.2L, with ongoing operations estimated at ₹18,000/month[. Includes costs for a Python backend, cloud servers (AWS/GCP), API integration, and security auditing.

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
   Simply double-click the `Faircheck.html` file to open it in any modern web browser. No local server, npm installs, or build processes are required!

---

## 🔗 Important Links

* **Live Working Prototype:** [Access FairCheck MVP](https://sage-raindrop-204d04.netlify.app/) 
* **Demo Video (3 Minutes):** [Watch the walkthrough](https://melodious-gaufre-50dabf.netlify.app/) 

---

## 👥 Team

**Aura Innovators** 
* **Team Leader:** TRIJIT ROY 
