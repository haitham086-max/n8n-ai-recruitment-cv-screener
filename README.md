# 🤖 AI Candidate Screening & Shortlisting Engine (`n8n` + AI Agent)

An end-to-end **n8n + AI Agent** automation built for **Recruitment & Staffing Agencies** to eliminate manual CV screening, score every applicant objectively against a live Job Description, log structured evaluations to Google Sheets, and automatically draft personalized interview invitations (or polite rejections) in Gmail.

---

## 🎯 The Problem It Solves

Recruiters spend **10–15+ hours every week** manually opening PDF resumes, filtering out unqualified applicants, updating spreadsheets/ATS trackers, and writing repetitive outreach emails.

This workflow automates the entire first-pass screening pipeline in **under 10 seconds per candidate**.

---

## ⚙️ Architecture & Workflow

```mermaid
flowchart LR
    A[Candidate Application Form<br/>Role + JD + PDF CV] --> B[Extract CV Text<br/>PDF Parser]
    B --> C[AI Recruiter Agent<br/>Gemini Flash LLM]
    C --> D[Parse & Structure<br/>JSON Evaluation]
    D --> E[Log to Tracker<br/>Google Sheets]
    E --> F{Match Score >= 8?}
    F -- Yes --> G[Draft Interview Invite<br/>Gmail Drafts]
    F -- No --> H[Draft Polite Rejection<br/>Gmail Drafts]
```

### What the AI Recruiter Agent Outputs (Structured JSON):
- **Candidate Name & Email** (auto-extracted from PDF)
- **Match Score (`1–10`)** based on must-have skills, seniority, and measurable impact
- **Verdict:** `Strong Fit` (8–10) | `Potential Fit` (5–7) | `Reject` (1–4)
- **Key Strengths:** Up to 3 specific bullet points
- **Red Flags / Gaps:** Up to 2 objective gaps against the Job Description
- **Personalized Email Draft:** References a specific achievement from the candidate's CV when shortlisting

---

## 📁 Repository Structure

```text
.
├── recruitment_cv_screener_n8n.json       # Ready-to-import n8n workflow (10 nodes)
├── candidates_tracker_template.csv        # Google Sheets tracker headers template
├── test_data/
│   ├── job_description.txt                # Sample UK FinTech Senior Full-Stack Engineer JD
│   ├── CV_1_Sarah_Jenkins_Strong_Fit.pdf  # Sample Strong Fit CV (Expected: 9-10/10)
│   ├── CV_2_Marcus_Vance_Potential_Fit.pdf# Sample Potential Fit CV (Expected: 5-7/10)
│   └── CV_3_Liam_Brooks_Reject.pdf        # Sample Reject CV (Expected: 1-3/10)
└── README.md
```

---

## 🚀 Quick 3-Minute Setup

1. **Create the Candidate Tracker (Google Sheets):**
   - Open a new Google Sheet → `File > Import > Upload` → select `candidates_tracker_template.csv`.
   - *(Optional)* Add **Conditional Formatting** on column `F` (`Match Score`): Green (`>= 8`), Yellow (`5–7`), Red (`<= 4`).
   - Copy the **Sheet ID** from your browser URL.

2. **Import the Workflow into `n8n`:**
   - Open your `n8n` instance → create a new workflow → click `⋮` (Actions) → **Import from File** → choose `recruitment_cv_screener_n8n.json`.

3. **Connect Your Credentials:**
   - **Google Gemini Chat Model:** Connect your Gemini API key (configured for `models/gemini-3.5-flash-lite`; easily swappable with OpenAI/Claude).
   - **Log Candidate to Tracker (Sheets):** Connect Google Sheets and paste your Sheet ID.
   - **Gmail Draft Nodes:** Connect Gmail (creates safe drafts only — never auto-sends emails without human review).

4. **Test with Included Sample Data:**
   - Click **Execute workflow** (or activate the Production Form URL).
   - Paste `test_data/job_description.txt` and upload the 3 sample PDFs in `test_data/` to watch the scoring, color-coded logging, and email drafting in action.

---

## 🔒 Security & Privacy
- No API keys, OAuth tokens, or private spreadsheet IDs are stored in this repository.
- Email nodes default to **Draft creation** so recruiters always review before sending.

---

## 🤝 Custom Deployment for Recruitment Agencies
Need this connected directly to your **ATS/CRM** (Bullhorn, Vincere, Greenhouse, HubSpot, Recruiterflow), **Slack alerts**, or **multi-CV bulk inbox screening**?
Connect on LinkedIn for a custom 7-day deployment.
