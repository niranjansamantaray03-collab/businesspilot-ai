# BusinessPilot AI

A standalone business automation assistant built with FastAPI and a lightweight HTML dashboard. It deploys directly to Render as a Python Web Service. No n8n and no Docker required.

## Features

- Business plan outlines
- Marketing campaign drafts
- Preliminary lead qualification
- Email drafting (does not send email)
- Meeting summary templates
- Task history and human review/approval status
- Gemini API integration when `GEMINI_API_KEY` is configured
- Demo mode with local templates when no API key is configured

## Important free-tier limitations

This starter stores task history in process memory. On a free Render web service, the service can spin down after 15 minutes without inbound traffic, restart, or redeploy, and local/in-memory state is not durable. Do not use this version as a production system or for sensitive customer records. Render free Postgres also has a 30-day expiry. For durable business use, connect a persistent database and choose suitable hosting.

## Run locally (Windows PowerShell)

```powershell
cd C:\path\to\businesspilot-ai
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
# Optional: edit .env and add GEMINI_API_KEY
$env:GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
uvicorn main:app --reload
```

Open http://127.0.0.1:8000

If PowerShell blocks activation, run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## Deploy to Render

1. Push this folder to a GitHub repository.
2. In Render, choose **New → Blueprint**.
3. Connect the GitHub repository containing `render.yaml`.
4. Review the resources. Select the Free web service.
5. Deploy without an API key to use demo mode. To enable Gemini later, add `GEMINI_API_KEY` under the service's Environment settings and redeploy.
6. Deploy. Render uses `pip install -r requirements.txt` and starts `uvicorn main:app --host 0.0.0.0 --port $PORT`.
7. Open the generated `https://...onrender.com` URL.

Alternatively choose **New → Web Service**, select the repository, use:
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Plan: Free

## GitHub commands

Replace `YOUR_GITHUB_USERNAME` with your GitHub username:

```powershell
git init
git add .
git commit -m "Initial BusinessPilot AI app"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/businesspilot-ai.git
git push -u origin main
```

## API endpoints

- `GET /health`
- `GET /api/tasks`
- `POST /api/tasks`
- `POST /api/tasks/approve`
- `POST /api/tasks/reject`

Example request:

```json
{
  "task_type": "marketing_campaign",
  "company": "Example Technologies",
  "audience": "Small business owners in India",
  "input_text": "Create a 2-week campaign for our AI automation service."
}
```

## Security and scope

- Do not commit `.env` or API keys.
- Set secrets in Render Environment settings.
- Approval only changes the task status. It does not send emails, publish content, contact leads, or execute external transactions.
- Validate all AI-generated content before using it.
