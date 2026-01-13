# n8n Workflows

Collection of n8n automation workflows.

## Workflows

### Invoice Processing Workflow
- **Files**: `Workflow_1_email_dev.json` `Workflow_2_endpoint_dev.json`
- **Purpose**: Converts incoming invoices into standardized formats using OpenAI
- **Trigger**: Email (IMAP), Webhook call.
- **Output**: Formatted invoice sent to destination mailbox/Webhook response

## Usage

1. Import workflow JSON to n8n instance
2. Configure credentials (email, OpenAI API key)
3. Activate workflow

## Requirements

- n8n instance
- Email account (IMAP + SMTP)
- OpenAI API key