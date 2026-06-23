# AI Automation Workflows 🤖

A collection of real-world AI automation workflows built with n8n, Groq AI, and various integrations. These workflows are production-ready and currently being offered as services to clinics, real estate agencies, and businesses in Pakistan, Australia, and Europe.

---

## 🏥 Workflow 1 — Clinic Lead Automation

### What It Does
When a patient submits an appointment request form, this workflow:
- ✅ Validates the submission
- ✅ Saves patient data to Google Sheets (auto CRM)
- ✅ Uses Groq AI (LLaMA 3.3) to write a personalized confirmation email
- ✅ Sends the email to the patient instantly
- ✅ Notifies the clinic owner on Slack with full patient details

**Zero human intervention. Runs 24/7.**

### Tech Stack
- **n8n** — Workflow automation
- **Groq AI (LLaMA 3.3-70b)** — AI email generation
- **Google Sheets** — Patient data storage / CRM
- **SMTP (Gmail)** — Automated email delivery
- **Slack** — Real-time clinic owner alerts

### Flow Diagram
```
Patient Form Submit
      ↓
Webhook (n8n)
      ↓
IF node — validate email
      ↓
Append to Google Sheets
      ↓
Groq AI — generate personalized email
      ↓
Send Email to Patient
      ↓
Slack Alert to Clinic Owner
```

### Patient Data Captured
```json
{
  "name": "Patient Name",
  "email": "patient@email.com",
  "phone": "03001234567",
  "symptom": "Description of issue",
  "preferred_time": "Tomorrow morning",
  "doctor": "General Physician"
}
```

---

## 🚀 Setup Guide

### Prerequisites
- n8n instance (self-hosted on Railway or local)
- Groq API key — [console.groq.com](https://console.groq.com)
- Google Sheets API credentials
- Gmail account with App Password enabled
- Slack workspace with webhook URL

### Installation

**Step 1 — Clone the repo**
```bash
git clone https://github.com/JAWADAHMAD-18/ai-automation-workflows.git
cd ai-automation-workflows
```

**Step 2 — Import workflow into n8n**
- Open your n8n instance
- Go to Workflows → Import
- Select the JSON file from `/workflows` folder

**Step 3 — Set up credentials in n8n**

Add these credentials in n8n (never hardcode in JSON):

| Credential | Where to Get |
|------------|-------------|
| Groq API Key | console.groq.com → API Keys |
| Google Sheets OAuth | Google Cloud Console |
| Gmail SMTP | Gmail → App Passwords |
| Slack Webhook | Slack → Incoming Webhooks |

**Step 4 — Activate workflow**
- Toggle workflow to **Active** in n8n
- Test with a sample POST request to your webhook URL

### Test the Workflow
Send this to your webhook URL via Postman:
```json
{
  "name": "Ahmed Khan",
  "email": "test@email.com",
  "phone": "03001234567",
  "symptom": "severe headache and fever",
  "preferred_time": "Tomorrow morning",
  "doctor": "General Physician"
}
```

**Expected result:**
- Row added to Google Sheets ✅
- AI-written email delivered to patient ✅
- Slack alert sent to clinic owner ✅

---

## 📁 Repo Structure

```
ai-automation-workflows/
│
├── workflows/
│   └── clinic-lead-automation.json
│
├── docs/
│   └── clinic-workflow-diagram.png
│
└── README.md
```

---

## 🔒 Security Notes

- Never commit API keys or credentials to GitHub
- All credentials are stored encrypted inside n8n
- Exported workflow JSONs contain zero sensitive data
- For any Node.js integrations, use `.env` files and add to `.gitignore`

---

## 🛠️ Coming Soon

- [ ] Voice Calling Agent — AI answers patient calls, books appointments automatically
- [ ] Real Estate Lead Qualifier — AI qualifies property inquiries via voice
- [ ] Multi-clinic Dashboard — manage all automations from one React UI
- [ ] WhatsApp Integration — patient notifications via WhatsApp

---

## 💼 Services

These workflows are available as done-for-you services.

**Clinic Automation Package — Starting $300**
- Full setup and deployment
- Custom AI prompt for your clinic
- Google Sheets CRM setup
- 1 month support included

**Contact:**
- 💼 [LinkedIn](https://linkedin.com/in/jawad-tech)
- 🐙 [GitHub](https://github.com/JAWADAHMAD-18)

---

Built by Jawad Ahmad — Full Stack Developer & AI Automation Engineer
