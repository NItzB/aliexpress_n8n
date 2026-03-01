# AliExpress Affiliate n8n Automation

This repository contains an end-to-end, self-hosted automation stack for generating, reviewing, and publishing AliExpress affiliate marketing posts to WhatsApp groups using n8n, Google Sheets, Gemini AI, and the Evolution API.

## Project Structure
*   `docker-compose.yml`: The core infrastructure stack containing n8n, Evolution API, PostgreSQL, and Redis.
*   `prompts/hebrew_social_post.txt`: The system prompt used by the AI to convert raw product features into engaging Hebrew Sabra-style marketing copy.
*   `workflows/aliexpress_affiliate_workflow_1.json`: W1 - The Generator. Polls Google Sheets, interacts with AI, and sends a draft post to a private WhatsApp Test Group.
*   `workflows/listener_hitl_workflow_2.json`: W2 - The Listener. A webhook that listens to replies in WhatsApp. Parses "Approve" or "Reject" commands and updates the Google Sheet automatically.
*   `workflows/publisher_hitl_workflow_3.json`: W3 - The Publisher. A scheduled cron job that takes "Approved" rows from the sheet and posts them to the Main WhatsApp Audience Group.

## Requirements
*   Docker & Docker Compose
*   Google Sheets API Credentials
*   Google Gemini API Key
*   A connected WhatsApp account (via Evolution API QR code scan)

## How It Works (The HITL Flow)
1.  **Data Entry**: Add a new row to your Google Sheet with the `product_name`, `product_features`, `image_url`, and `affiliate_link`.
2.  **Generation**: Workflow 1 detects the new row, generates the Hebrew copy, creates a shortlink, and sends the proposed message + image to your private "Test Group" on WhatsApp. It marks the sheet as `⏳ Pending Approval`.
3.  **Human Review**: In WhatsApp, look at the message. Reply to it with `Approve` or `Reject [reason]`.
4.  **Logging**: Workflow 2 immediately intercepts your reply, matches it back to the exact row in Google Sheets, and updates the status to `✅ Approved` or `❌ Rejected`.
5.  **Publishing**: Every 3 hours, Workflow 3 wakes up, finds an `✅ Approved` message, sends it to the "Main Group", and updates the sheet to `🚀 Published`.

## Setup
1.  Run `docker compose up -d`
2.  Access n8n at `http://localhost:5678`
3.  Access Evolution API docs at `http://localhost:8080/docs`
4.  Generate a WhatsApp Session in Evolution API and scan the QR code.
5.  Import the 3 JSON workflows into n8n and activate them.
