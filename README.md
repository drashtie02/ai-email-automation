# Maharshi Udyog – AI Sales Enquiry & Email Automation System

An AI-powered application designed to help Maharshi Udyog manage customer enquiries, organize sales leads, and automate email handling using Large Language Models (LLMs).

## Features

### 1. AI Sales Enquiry Management
- Capture customer enquiries through an API.
- Extract customer details such as name, company, email, phone number, and machine requirements.
- Automatically categorize enquiries into:
  - New Machine Enquiry
  - Spare Parts Enquiry
  - Service Enquiry
  - General Enquiry
- Assign High, Medium, or Low priority based on customer requirements.
- Generate personalized follow-up email drafts.
- Update enquiry details, priority, and sales status.
- View, retrieve, and delete enquiries.

### 2. AI Email Automation
- Process incoming customer emails using AI.
- Categorize emails into Sales, Service, Spare Parts, and Accounts.
- Identify urgent customer requests.
- Assign emails to the appropriate department.
- Generate professional email reply drafts.
- Edit drafts and manage approval status.
- Send approved follow-up emails using the Resend API.

### 3. Dashboard
- Web-based interface for managing enquiries.
- Email automation dashboard.
- View customer information and AI-generated results.
- Manage email drafts and approval status.

## Technology Stack

**Backend**
- Python
- FastAPI
- SQLAlchemy
- PostgreSQL

**AI & LLM**
- Groq API
- JSON-based structured AI responses
- AI-powered information extraction and classification

**Frontend**
- HTML
- CSS
- JavaScript

**Email Integration**
- Resend API

## Project Structure

```text
ai-email-automation/
│
├── main.py
├── index.html
├── email_automation.html
├── requirements.txt
├── pyproject.toml
├── README.md
├── .gitignore
└── .env
```

## Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=your_postgresql_connection_string
GROQ_API_KEY=your_groq_api_key
RESEND_API_KEY=your_resend_api_key
SENDER_EMAIL=your_sender_email
SENDER_NAME=Maharshi Udyog Sales Team
COMPANY_PHONE=your_company_phone
```

Keep your credentials private. Never commit the `.env` file to GitHub.

## Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/drashtie02/ai-email-automation.git
cd ai-email-automation
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the environment**

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Configure environment variables**

Create the `.env` file and add the required credentials.

**6. Start the application**

```bash
python -m uvicorn main:app --reload
```

**7. Open the application**

- Dashboard: http://127.0.0.1:8000/dashboard
- Email Automation: http://127.0.0.1:8000/email-automation
- API Documentation: http://127.0.0.1:8000/docs

## Main API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/enquiries` | Create and process an enquiry |
| GET | `/en
