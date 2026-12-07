# AI Agent Email Automation

An AI-powered automation workflow built using **n8n, OpenAI, Gmail and Google Sheets**.

## Project Overview

This project uses an AI Agent to understand user instructions and perform automated tasks using connected tools.

## Workflow Architecture

![AI Agent Workflow](workflow.png)

## Technologies Used

- n8n – Workflow Automation
- OpenAI – AI Chat Model
- Simple Memory – Conversation Context
- Gmail API – Email Automation
- Google Sheets – Spreadsheet Data Retrieval

## Key Features

- Chat-based interaction with an AI Agent.
- AI-powered processing of user instructions.
- Conversation memory.
- Reading data from Google Sheets.
- Sending automated emails through Gmail.

## Example Use Case

The user can request a report based on spreadsheet data, and the AI Agent can retrieve the relevant information and send the report through Gmail.

## Project Files

- `ai-agent-email-automation.json` – Exported n8n workflow.
- `workflow.png` – Workflow architecture screenshot.

## Setup

1. Import the JSON file into n8n.
2. Configure OpenAI credentials.
3. Connect Gmail credentials.
4. Connect Google Sheets credentials.
5. Activate or publish the workflow as appropriate.
6. Start interacting through the chat trigger.

## Author

Created as an AI-powered workflow automation project.
