<h1 align="center">n8n Automation Portfolio</h1>
<p align="center">Real-world n8n workflows by <a href="https://github.com/esteyakemon-star">Esteyak Emon</a> — AI Automation Engineer</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"/>
  <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/>
  <img src="https://img.shields.io/badge/Messenger-0866FF?style=for-the-badge&logo=messenger&logoColor=white" alt="Messenger"/>
  <img src="https://img.shields.io/badge/AI%20Agents-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="AI Agents"/>
</p>

---

## Overview

This repository collects n8n workflows I've built for real business problems. Every workflow is exported as JSON, so you can import it directly into your own n8n instance and see exactly how it works.

## Workflows

### Lead generation — [`workflows/lead-generation`](workflows/lead-generation)

| Workflow | What it does |
|---|---|
| [Form → Google Sheets](workflows/lead-generation/form-to-google-sheets.json) | Webhook receives form leads → saves each one to Google Sheets → notifies the team on Telegram |
| [Google Form → Telegram](workflows/lead-generation/google-form-to-telegram.json) | Google Form responses are logged to Google Sheets and sent as instant Telegram alerts |
| [Telegram message alerts](workflows/lead-generation/telegram-message-alerts.json) | Watches an RSS feed and pushes every new item to Telegram as a formatted alert |
| [Daily Reminder](workflows/lead-generation/Daily%20Reminder.json) | Scheduled trigger that sends a daily reminder message on Telegram |

### AI Messenger chatbots for Facebook pages — [`workflows/page-automations`](workflows/page-automations)

| Workflow | What it does |
|---|---|
| [Ducon Construction bot](workflows/page-automations/ducon-construction-safe-upload.json) | AI agent that replies to Messenger customers of a construction-chemicals company — answers using business data from Google Sheets, with conversation memory (Alibaba Cloud LLM) |
| [Elite Create bot](workflows/page-automations/elite-create-automation-safe-upload.json) | Gemini-powered AI agent for a business page — looks up Google Sheets data, keeps conversation memory and replies via the Meta Graph API |

## How to use

1. Download any `.json` file from the `workflows` folder
2. In n8n, open **Workflows → Import from File**
3. Connect your own credentials (Google, Telegram, AI model) and add your Facebook page access token — no secrets are stored in these files
4. Activate the workflow

## More of my work

Beyond this repo, I build AI chatbots for WhatsApp and Messenger, voice support bots, cold email + WhatsApp outreach systems, email list verification, and operations bots that turn team chat updates into Google Sheets reports.

**Want something similar for your business?** Reach me on [Fiverr](https://www.fiverr.com/esteyakemon) or visit my [GitHub profile](https://github.com/esteyakemon-star).
