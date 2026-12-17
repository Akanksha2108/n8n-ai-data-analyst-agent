# AI Data Analyst Agent

An AI-powered workflow built with n8n that helps users ask questions
about sales data stored in Google Sheets.

## Project Overview

This project uses an AI agent to understand user questions and retrieve
data from a connected Google Sheet. It can be used to explore sales
records through a chat interface.

## Tools and Technologies

- n8n — workflow automation
- Google Gemini — language model
- Google Sheets — sales data source
- Simple Memory — conversation context

## How It Works

1. The user sends a question through the chat interface.
2. The n8n Chat Trigger passes the question to the AI Agent.
3. The agent uses Google Gemini to interpret the request.
4. The agent uses the Google Sheets tool to retrieve the relevant data.
5. The agent prepares a response based on the data.

## Example Questions

- How many data rows are in the sheet?
- What is the total sales value?
- How many records have a Shipped or Disputed status?
- Which country has the highest total sales?

## Project Files

- `ai-data-analyst-workflow.json` — exported n8n workflow.

## How to Run

1. Open an n8n instance.
2. Import the workflow JSON using the workflow menu.
3. Configure your own Google Gemini and Google Sheets credentials.
4. Select a Google Sheet containing suitable sample data.
5. Test the workflow using the chat interface.

If your copy contains a Gmail tool, configure your own Gmail
credentials and email settings before testing email reports.

## Limitations

- Gemini API usage is subject to the provider's quota and availability.
- AI-generated calculations and summaries should be verified.
- The workflow requires access to the configured Google Sheet.
- A running n8n instance is required to use the agent.

## Demo Video

[Watch the AI Data Analyst Agent demonstration](https://youtu.be/KmBfTTtPPk8)

## Author

Akanksha Gupta
