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
| [Daily Reminder](workflows/lead-generation/daily-reminder.json) | Scheduled trigger that sends a daily reminder message on Telegram |

### AI Messenger chatbots for Facebook pages — [`workflows/page-automations`](workflows/page-automations)

| Workflow | What it does |
|---|---|
| [AI Messenger Sales Bot (Bangla)](workflows/page-automations/ai-messenger-sales-bot-bangla.json) | Bangla/Banglish sales assistant for a construction-chemicals business — answers from Google Sheets service data, collects leads one question at a time, logs bookings to Google Sheets, returns structured JSON (Alibaba Cloud Qwen LLM) |
| [AI Messenger Support Bot (Gemini)](workflows/page-automations/ai-messenger-support-bot-gemini.json) | Gemini-powered support bot for a flooring business — answers pricing and service questions, saves booking requests to Google Sheets, keeps conversation memory and replies via the Meta Graph API |

## How to use

1. Download any `.json` file from the `workflows` folder
2. In n8n, open **Workflows → Import from File**
3. Connect your own credentials (Google, Telegram, AI model), replace placeholders such as `YOUR_GOOGLE_SHEET_ID`, `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` and `{{COMPANY_NAME}}` in the AI prompts — all credentials and client details have been removed from these files
4. Activate the workflow

## More of my work

Beyond this repo, I build AI chatbots for WhatsApp and Messenger, voice support bots, cold email + WhatsApp outreach systems, email list verification, and operations bots that turn team chat updates into Google Sheets reports.

**Want something similar for your business?** Reach me on [Fiverr](https://www.fiverr.com/esteyakemon) or visit my [GitHub profile](https://github.com/esteyakemon-star).
