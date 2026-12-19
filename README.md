# Invoice Capture and Payment Follow-ups Automation

An AI-powered workflow automation solution built using **n8n, Google Gemini, Google Sheets, and JavaScript** to simplify invoice management, automate payment follow-ups, record customer payments, and generate cash flow reports.

## Project Overview

Managing invoices and tracking customer payments manually can be time-consuming and prone to errors. This project aims to automate the invoice management process by combining AI-powered document extraction with workflow automation.

The system consists of five independent n8n workflows that handle different stages of the invoice and payment management lifecycle.

## Problem Statement

Businesses often face challenges such as:

- Manual invoice data entry.
- Difficulty tracking invoice due dates.
- Delayed payment follow-ups.
- Duplicate payment records.
- Manual calculation of outstanding balances.
- Time-consuming financial reporting.

This project addresses these challenges through an automated invoice management system.

## Project Workflows

### 1. Invoice Capture Automation

- Detects newly uploaded invoice PDFs through Google Drive.
- Downloads and extracts invoice information.
- Handles normal text-based and scanned PDF invoices.
- Uses Google Gemini to extract structured invoice details.
- Uses JavaScript to validate and normalize extracted data.
- Checks for duplicate invoice numbers.
- Stores validated invoice information in Google Sheets.

### 2. Daily Payment Reminders and Admin Escalation

- Runs automatically using a Schedule Trigger.
- Retrieves invoice records from Google Sheets.
- Calculates the number of days remaining until the due date.
- Categorizes invoices into:
  - Payment due in 3 days.
  - Payment due today.
  - Overdue invoices.
- Sends automated email reminders through Gmail.
- Escalates significantly overdue invoices to the administrator.
- Maintains reminder history and updates invoice records.

### 3. Payment Recording Automation

- Collects payment information through an n8n form.
- Validates payment amounts against the outstanding invoice balance.
- Checks payment references to prevent duplicate entries.
- Stores payment transactions in Google Sheets.
- Calculates total payments received and the remaining balance.
- Automatically updates invoice payment status.
- Sends payment confirmation emails through Gmail.

### 4. Weekly Cash Flow Report

- Runs automatically on a scheduled basis.
- Retrieves invoice and payment information from Google Sheets.
- Calculates:
  - Collections received last week.
  - Amount due this week.
  - Total overdue balance.
  - Number of overdue invoices.
  - Number of pending invoices.
- Generates an HTML-formatted financial report.
- Sends the weekly report to the business owner through Gmail.

### 5. Owner AI Chatbot

- Provides a conversational interface for the business owner.
- Uses an AI Agent powered by Google Gemini.
- Connects to Google Sheets to retrieve invoice and payment information.
- Allows the owner to ask questions in natural language.
- Helps retrieve pending invoices, overdue payments, outstanding balances, and payment history.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Google Gemini | AI-powered invoice extraction and chatbot |
| Google Drive | Invoice PDF storage |
| Google Sheets | Invoice and payment database |
| Gmail | Automated reminders and notifications |
| JavaScript | Data validation, date calculations, and business logic |

## System Architecture

```text
             INVOICE MANAGEMENT SYSTEM
                        |
       +----------------+----------------+
       |                |                |
      WF1              WF2              WF3
  Invoice Capture   Payment Reminders  Payment Recording
       |                |                |
       +----------------+----------------+
                        |
                  Google Sheets
               Invoice and Payment Data
                        |
                 +------+------+
                 |             |
                WF4           WF5
            Cash Flow       Owner AI
              Report        Chatbot
                 |             |
               Gmail       AI Responses
```

## Database Structure

The project uses Google Sheets as its central data storage.

### Invoice_Ledger

Stores invoice details, customer information, payment status, outstanding balance, and reminder information.

### Payment_Records

Maintains individual payment transactions, including payment references and dates.

### Customer_Details

Stores customer contact information and payment terms.

### Reminder_Log

Maintains a history of payment reminders and their communication channels.

## Key Features

- AI-powered invoice information extraction.
- Support for scanned and normal PDF invoices.
- Automated invoice validation.
- Duplicate invoice detection.
- Scheduled customer payment reminders.
- Automatic admin escalation.
- Duplicate payment prevention.
- Automatic payment balance calculation.
- Weekly cash flow reporting.
- AI-powered business-owner chatbot.

## Repository Structure

```text
Invoice-Capture-and-Payment-Followups-Automation/
│
├── workflows/
│   ├── WF1_Invoice_Capture.json
│   ├── WF2_Daily_Reminders.json
│   ├── WF3_Payment_Recording.json
│   ├── WF4_Weekly_Cashflow_Report.json
│   └── WF5_Owner_AI_Chatbot.json
│
├── screenshots/
│   ├── WF1.png
│   ├── WF2.png
│   ├── WF3.png
│   ├── WF4.png
│   └── WF5.png
│
└── README.md
```

## Setup and Usage

1. Install or access an n8n instance.
2. Configure Google Drive, Google Sheets, Gmail, and Google Gemini credentials.
3. Create the Google Sheets database with the required worksheets and column headers.
4. Import the workflow JSON files into n8n.
5. Configure credentials and update the Google Drive folder and Google Sheets references.
6. Configure the required email recipients and workflow schedules.
7. Test each workflow using sample invoice and payment data.
8. Activate the workflows after successful testing.

**Note:** Credentials are not included in this repository. Users must configure their own credentials before executing the workflows.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building multi-step automation workflows using n8n.
- Integrating AI models into real-world business processes.
- Working with APIs and Google Workspace services.
- Implementing conditional logic and JavaScript-based data processing.
- Managing structured invoice and payment data.
- Designing automated business solutions.

## Acknowledgements

I would like to express my sincere gratitude to **Innomatics Research Labs** for providing a valuable learning environment and hands-on experience.

Special thanks to my mentor **Sai Manoj** for his continuous guidance and support.

I am also grateful to **Kanav Bansal, CTO**, for the inspiration and opportunity to learn through practical projects.

---

**Project:** Invoice Capture and Payment Follow-ups Automation

**Platform:** n8n

**Domain:** AI and Workflow Automation
