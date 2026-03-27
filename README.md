# 🧾 Enterprise RPA: B2B Invoice Automation Engine

> **⚠️ Security & Compliance Notice:** > The source code for this enterprise RPA suite is proprietary and cannot be shared publicly. This repository serves strictly as an **architectural case study** demonstrating advanced DOM manipulation, state reconciliation, and headless browser automation.

## 📌 Project Overview
This case study outlines a robust, end-to-end Robotic Process Automation (RPA) suite built with **Python** and **Playwright**. It was engineered to automate complex financial workflows within a dynamic B2B SaaS CRM environment, specifically targeting bulk invoice processing, account reconciliation, and legacy data cleanup.

## 📈 Business Impact & Scale
* **The Challenge:** The operations team was burdened with a critical backlog of **150,000+ unprocessed invoices** spanning over a decade. The existing manual workflow required a team of full-time employees and was highly susceptible to human error.
* **The Solution:** Engineered a headless browser automation suite to securely interface with the system's DOM, bypassing API limitations and mimicking human data-entry at machine speed.
* **The Result:** The entire 150,000+ record backlog was fully processed, reconciled, and closed with **100% accuracy in just 2 months**, permanently eliminating a massive operational bottleneck.

## ⚙️ Core Architecture & Features
* **Playwright DOM Interaction:** Utilized `sync_playwright` to securely navigate complex, dynamic UI elements that standard HTTP requests cannot handle.
* **State Management & Reconciliation:** Automatically captured the original financial state of a client account prior to processing, mathematically recalculated post-transaction limits, and perfectly restored the intended state.
* **Automated Safety Nets (Fail-Safes):**
  * *Data Isolation Verification:* Scraped row-level data during execution to guarantee cross-client payment errors were impossible.
  * *Infinite Loop Prevention:* Detected UI freezing or duplicate DOM elements and automatically bypassed stuck records.
  * *Final Integrity Check:* Ran a post-processing mathematical validation, automatically triggering a "Kill Switch" (account lock) if database discrepancies were found.
* **GUI Integration:** Featured a built-in Tkinter UI for secure, non-technical credential injection and dynamic Excel batch-file selection.

## 🛠️ Technology Stack
* **Language:** Python 3.10+
* **Browser Automation:** Playwright
* **Data Parsing:** OpenPyXL, CSV
* **Interface:** Tkinter
