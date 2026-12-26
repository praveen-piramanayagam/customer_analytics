CUSTOMER ANALYTICS — CUSTOMER INTERACTION GAP DETECTOR

OVERVIEW
An AI-assisted CRM data-quality prototype that compares authorized external interaction exports (calls, emails, WhatsApp messages and meetings) with CRM activity exports. It highlights interactions that may be missing from the CRM, identifies possible customer commitments and flags follow-up tasks that may need review.

HOW IT WORKS
1. Upload an external interaction CSV and a CRM activity CSV.
2. Python/Flask and pandas normalize the column names and prepare the rows.
3. Candidate CRM records are identified using customer ID and a configurable date window (same date or within +/- 1, 2 or 3 days).
4. Gemini AI compares the meaning of the external interaction with candidate CRM activities, checks for possible commitments and follow-up tasks, and returns structured findings.
5. The results dashboard groups records as matched, potential_missing, follow_up_gap or needs_review, with a reason, suggested action and confidence indicator.
6. If Gemini is unavailable, a local rule-based fallback provides preliminary findings for human review.

TECHNOLOGY
- Frontend: HTML and CSS (Jinja-rendered Flask template)
- Backend: Python, Flask and pandas
- AI analysis: Google Gemini API using the google-genai SDK
- Deployment: Render
- Inputs: CSV exports from external interaction logs and CRM activities

RUN LOCALLY
1. Install Python 3.10 or newer.
2. Create and activate a virtual environment:
   python -m venv .venv
   Windows: .venv\Scripts\activate
   macOS/Linux: source .venv/bin/activate
3. Install dependencies:
   pip install -r requirements.txt
4. Set your Gemini API key as an environment variable:
   Windows PowerShell: $env:GEMINI_API_KEY="your_key"
   Windows CMD: set GEMINI_API_KEY=your_key
   macOS/Linux: export GEMINI_API_KEY="your_key"
5. Optional model setting (defaults to gemini-2.5-flash):
   GEMINI_MODEL=gemini-2.5-flash
6. Start the application:
   python app.py
7. Open http://127.0.0.1:5000

CSV INPUTS
External interactions: customer_id, interaction_date, channel, interaction_text, deal_id (deal_id optional).
CRM activities: customer_id, activity_date, activity_type, notes, deal_id, follow_up_task, task_due_date (optional fields accepted).
The application also accepts common alternative names for customer ID, date, channel and text columns.

PROTOTYPE LIMITATIONS
- This version uses CSV exports; it is not connected to a live Zoho CRM instance.
- It does not automatically read WhatsApp, email inboxes or phone calls.
- Current application limits are 60 external interaction rows and 180 CRM activity rows per run.
- Uploaded CSV files are processed in memory and are not saved to disk by the application. When Gemini is available, relevant record text is sent to the configured Gemini API.
- Use synthetic/anonymized identifiers and only upload data you are authorized to process.
- Results are recommendations for review, not proof of a CRM error. Verify findings before updating CRM records.
- AI API usage may incur charges depending on your provider/account.

PROJECT POSITIONING
Customer Interaction Gap Detector demonstrates how customer analytics and AI-assisted review can improve visibility of CRM data quality, customer commitments and follow-up execution. Live CRM integration, automated connectors and production-grade access controls are future enhancements.
