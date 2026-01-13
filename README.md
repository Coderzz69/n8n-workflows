# n8n Cold Email & Follow-Up Automation

This project consists of two n8n workflows designed to automate the process of sending personalized cold emails using AI and tracking replies for follow-ups.

## Workflows

### 1. Cold Email Automation (`Cold Email.json`)
This workflow automates the generation and sending of personalized cold emails.

**Key Features:**
- **Manual Trigger**: Initiated manually for testing or on-demand execution.
- **Google Sheets Integration**: Fetches lead data (Name, Email, Role, etc.) from a Google Sheet.
- **Duplicate Check**: Filters out leads that have already been contacted (checks "Send Status").
- **AI Content Generation**: Uses **Google Gemini (PaLM)** to generate personalized email subjects and bodies based on the recipient's role and background.
- **PDF Attachment**: Downloads a specific PDF file (e.g., a portfolio or brochure) from Google Drive to attach to the email.
- **Gmail Integration**: Sends the generated email with the attachment via Gmail.
- **Status Logging**: Updates the Google Sheet with the "SENT" status, timestamp, and Gmail Thread ID.

### 2. Gmail Follow-Up Tracker (`Gmail Follow-Up.json`)
This workflow monitors sent emails for replies and notifies you via Discord.

**Key Features:**
- **Scheduled Trigger**: Runs automatically every 6 hours.
- **Reply Detection**: Checks Gmail threads for replies from the recipient (filtering out your own sent messages).
- **Status Update**: Updates the Google Sheet "Replied" column to "YES" if a reply is detected.
- **Discord Notifications**:
  - Sends a notification when a reply is received, including the lead's name and email.
  - Sends a summary message after checking all rows.

## Prerequisites

To run these workflows, you need:
- **n8n**: Installed locally or cloud-hosted.
- **Google Cloud Console Project**: With APIs enabled for:
  - Google Sheets API
  - Gmail API
  - Google Drive API
  - Google PaLM API (for Gemini)
- **Discord Webhook**: For notifications.

## Setup Instructions

1.  **Import Workflows**:
    - Import `Cold Email.json` and `Gmail Follow-Up.json` into your n8n instance.

2.  **Configure Credentials**:
    - Set up the following credentials in n8n:
        - `Google Sheets account` (OAuth2)
        - `Gmail account` (OAuth2)
        - `Google Drive account` (OAuth2)
        - `Google Gemini(PaLM) Api account` (API Key)
        - `Discord Webhook account` (Webhook URL)

3.  **Google Sheet Structure**:
    - Create a Google Sheet with the following columns:
        - `Name`
        - `Email`
        - `Who is he?` (Role/Designation)
        - `Send Status` (Updated by workflow)
        - `Time` (Updated by workflow)
        - `ThreadID` (Updated by workflow)
        - `Replied` (Updated by workflow)

4.  **Update IDs**:
    - In the workflows, update the `documentId` and `sheetName` fields in the Google Sheets nodes to match your specific sheet.
    - Update the `fileId` in the Google Drive node (Cold Email workflow) to point to your attachment.
    - Update the Discord Webhook URL if not using the credential manager for it.

## Usage

1.  Populate your Google Sheet with leads.
2.  Run the **Cold Email** workflow manually to send emails.
3.  Activate the **Gmail Follow-Up** workflow to automatically check for replies every 6 hours.
