# AI Contract & Document Diff Auditor (n8n + Google Gemini)

An automated legal and financial auditing pipeline built in **n8n** that compares two versions of a contract (Original vs. Updated PDF), detects all material discrepancies using **Google Gemini AI**, generates a formal audit report in **Google Docs**, and logs a summary entry into **Google Sheets**.

![Workflow Architecture](workflow-schema.png)

## 🎯 Business Problem Solved
Manual comparison of multi-page contracts and vendor revisions is slow and prone to human error—subtle changes in payment terms, VAT, penalties, delivery conditions, or unilateral termination clauses often go unnoticed. This workflow automates the entire differential audit in seconds.

## ⚙️ How It Works
1. **Form Trigger (`On form submission`):** Web form accepting the document title and two PDF files (`old_version` and `new_version`).
2. **Dual PDF Text Extraction (`Extract Old PDF` & `Extract New PDF`):** Extracts clean text from both uploaded contract versions sequentially.
3. **AI Differential Audit (`Google Gemini`):** Acts as a strict financial and legal auditor, comparing clauses and returning a validated **JSON** schema with risk ratings (`Critical`, `High`, `Medium`, `Low`) and impact analysis.
4. **Report Formatting (`Parse Audit JSON`):** Parses the AI JSON output and builds a structured executive audit report.
5. **Automated Documentation (`Google Docs`):** Creates a new Google Doc in a designated Drive folder and populates it with the full clause-by-clause comparison.
6. **Registry Logging (`Google Sheets`):** Appends a summary row (date, title, total changes, critical risk count, executive summary, and direct Google Doc link) to the audit registry spreadsheet.

## 📊 Sample Output
![Audit Registry Output](sample-report.png)

## 🚀 Quick Setup Guide
1. Download the `.json` workflow file from this repository and import it into your **n8n** instance (`Workflows` → `Import from File`).
2. Connect your credentials in n8n:
   - **Google Gemini (PaLM) API**
   - **Google Docs OAuth2**
   - **Google Sheets OAuth2**
3. Select your target Google Drive folder in the `Create Audit Doc` node and your spreadsheet in the `Log to Registry` node.
4. Activate the workflow and open the **Production Form URL** to run your first contract audit.

## 🛠️ Tech Stack
- **Orchestration:** n8n (Form Trigger, Extract from File, Code/JavaScript)
- **AI Engine:** Google Gemini (`gemini-3-flash-preview` with Structured JSON Output)
- **Storage & Reporting:** Google Drive, Google Docs, Google Sheets
