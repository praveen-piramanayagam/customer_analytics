# Customer Analytics — Customer Interaction Gap Detector

An AI-assisted CRM data-quality prototype that compares external interaction logs with CRM activity exports, identifies possible missing records, extracts customer commitments and flags follow-up gaps for human review.

**Live application:** https://customer-analytics-v1dd.onrender.com/  
**Technology:** Python · Flask · pandas · HTML/CSS · Google Gemini API · Render

## How it works

1. Upload an external interaction CSV (calls, emails, WhatsApp messages or meetings) and a CRM activities CSV.
2. The Flask backend uses pandas to normalize input columns and identify candidate CRM activities by customer ID and a configurable date window.
3. Gemini AI compares the meaning of external interactions with candidate CRM records, identifies possible customer commitments and checks whether related follow-up tasks are present.
4. The dashboard groups findings as matched, potential missing, follow-up gap or needs review, with an evidence-based reason, recommended action and confidence indicator.
5. When Gemini is temporarily unavailable, a local rule-based fallback can provide preliminary findings.

## Architecture

- **Frontend:** HTML and CSS rendered through a Flask/Jinja template.
- **Backend:** Python, Flask and pandas.
- **AI layer:** Google Gemini API via the `google-genai` SDK.
- **Deployment:** Render.
- **Input method:** User-supplied CSV exports.

## Run locally

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set your Gemini API key as an environment variable:
   ```bash
   # Windows PowerShell
   $env:GEMINI_API_KEY="your_key"
   # Windows CMD
   set GEMINI_API_KEY=your_key
   # macOS / Linux
   export GEMINI_API_KEY="your_key"
   ```
5. Optional model setting (default: `gemini-2.5-flash`):
   ```bash
   GEMINI_MODEL=gemini-2.5-flash
   ```
6. Start the app:
   ```bash
   python app.py
   ```
7. Open http://127.0.0.1:5000.

## CSV columns

- **External interactions:** `customer_id`, `interaction_date`, `channel`, `interaction_text`, optional `deal_id`.
- **CRM activities:** `customer_id`, `activity_date`, `activity_type`, `notes`, optional `deal_id`, `follow_up_task`, `task_due_date`.

Common alternative column names are accepted. The date matching window can be configured from the interface (same date through ±3 days).

## Limitations and data handling

- This prototype uses CSV exports; it is **not connected to a live Zoho CRM instance** and does not automatically read WhatsApp, email inboxes or phone calls.
- The current app limits each run to 60 external interactions and 180 CRM activity rows.
- Uploaded files are processed in memory and are not saved to disk by the application. When Gemini is available, relevant record text is sent to the configured Gemini API.
- Use synthetic/anonymized identifiers and only upload information you are authorized to process.
- Findings are suggestions, not proof of a CRM error. Verify records before changing the CRM.
- AI API usage may incur charges depending on the provider/account.

## Future enhancements

Live CRM integration, automated communication-channel connectors, improved access controls and production-grade audit trails.
