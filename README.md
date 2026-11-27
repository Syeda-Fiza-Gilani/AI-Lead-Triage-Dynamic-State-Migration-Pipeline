# 🚀 AI Lead Triage & State Migration Pipeline (n8n + JavaScript + Gemini)

An n8n workflow that takes lead form submissions, checks them with custom JavaScript, scores them with Google Gemini, and keeps them organized in Google Sheets. If a returning lead's priority changes, the workflow moves their row to the correct tab. I built it to learn how to manage data and state in a workflow, not just add new rows.

<img width="1229" height="491" alt="Workflow screenshot" src="https://github.com/user-attachments/assets/110366f5-a163-43ec-ae06-8df4539cbdea" />

## How It Works
1. A custom HTML form sends the lead to an n8n webhook
2. A JavaScript Code node validates the data, so bad submissions are stopped early
3. The workflow checks the sheet tabs to see if this lead already exists
4. If nothing has changed, it skips the AI step to save tokens
5. Gemini scores the lead's intent from their project details and budget
6. If the priority changed (`old_tab !== new_tab`), the row is deleted from the old tab and added to the new one
7. Slack and Gmail send an alert and a follow-up based on the score

## Built With
n8n, JavaScript (Code nodes), Google Gemini, Google Sheets API, Slack, Gmail API, HTML form

## What I Learned
- Writing custom JavaScript inside n8n Code nodes
- Validating and deduplicating data before spending API calls
- Moving records between Google Sheets tabs when their status changes
- Using an LLM to score leads and branching the workflow on the result

## Setup
```bash
git clone https://github.com/Syeda-Fiza-Gilani/AI-Lead-Triage-Dynamic-State-Migration-Pipeline.git
```

1. In n8n, go to **Workflows > Import from File** and select `main_workflow.json`
2. Add credentials for Google Sheets, Gemini, Slack, and Gmail
3. Set the webhook URL from n8n in the form at `assets/index.html`
4. Submit a test lead and watch it move through the workflow

*API keys, webhook URLs, and test data were removed from the exported workflow file.*
