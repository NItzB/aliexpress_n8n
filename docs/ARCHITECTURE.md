# AliExpress Affiliate Auto-Poster Architecture

This document records the current state, architecture, and known workarounds for the `aliexpress_n8n` automation project.

## 1. Core Architecture

The system consists of a self-hosted n8n instance and an Evolution API instance running via Docker Compose.

*   **n8n**: Execution engine for the workflow.
*   **Evolution API**: Acts as the WhatsApp Business API bridge.
    *   *Version Note:* We are using a custom-built Docker image (`evolution-api:v2.3.7-local`) compiled directly from the official GitHub source. This is because the official v2.2.3 and v2.2.4 images on Docker Hub have a known bug causing `SessionError: No sessions` exclusively when sending messages to WhatsApp Groups. The v2.3.7 build auto-detects the Baileys version and resolves the group messaging bug.
*   **PostgreSQL**: Database for Evolution API.
*   **Redis**: Caching layer for Evolution API (currently disabled in compose file in favor of local memory caching for stability).

## 2. Default Workflow Design

The n8n workflow (`workflows/aliexpress_affiliate_workflow.json`) follows this sequence:

1.  **Schedule Trigger**: Runs every 5 minutes.
2.  **Read Google Sheet**: Connects to the `ali_express_products` sheet and reads all rows.
3.  **Find Unprocessed Row (Code Node)**: Filters the rows to find the *first* row where the `status` column is empty. Stops execution if no new rows are found.
4.  **Download Image (HTTP Request)**: Fetches the raw image data from the AliExpress `image_url` into a binary buffer.
5.  **Convert Image to Base64 (Code Node)**: Converts the binary buffer into a raw Base64 string.
    *   *Why?* AliExpress anti-bot protection (403/404 Forbidden) blocks the Evolution API internal Axios client from downloading the image directly if passed as a URL. By downloading it inside n8n first and passing the Base64 string to Evolution API, we bypass this restriction.
6.  **Shorten Link (HTTP Request)**: Hits the TinyURL API to convert the long AliExpress affiliate link into a short URL.
7.  **Basic LLM Chain (Gemini)**: Uses Google Gemini 1.5/2.5 Flash to generate a Hebrew, Sabra-style sales pitch with emojis and bullet points. Instructed to place the exact shortened link at the bottom.
8.  **Safety Guard + Prepare Send (Code Node)**:
    *   Validates the destination Group ID (`120363424254733127@g.us`).
    *   Appends the short link to the end of the AI text if the AI omitted it.
    *   Constructs the full JSON payload for Evolution API. It dynamically chooses between the `sendMedia` endpoint (if a Base64 image is processed) or `sendText` (if no image exists), and uses `JSON.stringify()` to safely escape all Hebrew text, quotes, and newlines.
9.  **Send to WhatsApp (HTTP Request)**: Sends the pre-built JSON payload to Evolution API.
10. **Mark as Sent (Google Sheet)**: Updates the original Google Sheet row, locating it by `product_name`, and writes `✅ Sent [Date]` into the `status` column to ensure it is not processed again on the next polling cycle.

## 3. Known Issues & Workarounds

### Gemini API Rate Limits (429)
*   **Symptom**: `[429 Too Many Requests] You exceeded your current quota`.
*   **Cause**: The Google Cloud Free Tier for Gemini 1.5/2.5 Flash allows a maximum of 20 requests per day.
*   **Solution**: Wait for the daily reset, or attach a billing account in Google AI Studio to enable Pay-as-you-go. The cost for Gemini Flash is negligible (~$0.01 per 10,000 posts). The workflow specifically limits execution to the `flash` models to prevent accidental high charges from `pro` models.

### WhatsApp Notification Badges
*   **Symptom**: Messages arrive in the target WhatsApp group, but the group does not display a green "unread messages" bubble/count on the user's phone.
*   **Cause**: The Evolution API session is linked to the user's *own* personal phone number. WhatsApp naturally suppresses unread notifications for messages sent by the device owner.
*   **Solution**: To have the notification badge appear for the owner, the QR code must be scanned utilizing a secondary/dummy phone number running WhatsApp Business.

### AliExpress Image 404/403 Errors
*   **Symptom**: `AxiosError: Request failed with status code 404` or `403` from Evolution API.
*   **Cause**: Evolution API attempts to download the image URL to send it, but AliExpress CDN servers block the bot request.
*   **Current Solution**: The workflow has been redesigned to use the "Download Image" -> "Convert to Base64" sequence documented above.

## 4. Environment Setup

*   The environment variables for custom instances, API keys, and target groups are managed within `docker-compose.yml` and the n8n Code Nodes.
*   Group ID string format must end with `@g.us` for WhatsApp groups.
