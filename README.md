# Close the support loop and send CSAT between Jira, Gmail, WhatsApp and HubSpot

An n8n workflow that automates closing Jira support tickets by sending customer auto-replies and CSAT requests via WhatsApp or Gmail, saving responses to Jira, and optionally logging notes in HubSpot.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/19320-close-the-support-loop-and-send-csat-between-jira-gmail-whatsapp-and-hubspot/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Close the support loop and send CSAT between Jira, Gmail, WhatsApp and HubSpot workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This workflow closes the loop on Jira support tickets by sending customer auto-replies and CSAT requests via WhatsApp (WAHA) or Gmail, then saving CSAT responses back to Jira and optionally logging notes to HubSpot.

## How it works

1. Receives a new ticket payload from another n8n workflow run, loads the close-loop configuration, and normalizes the message details for the customer’s channel.
2. Checks whether an acknowledgement can be sent, then sends the auto-reply via WAHA WhatsApp API or Gmail.
3. Optionally creates a HubSpot note (and associates it to the contact) when a HubSpot contact ID is provided.
4. Adds a Jira comment and label to mark that the customer auto-reply was sent.
5. Receives a Jira webhook when an issue transitions to (or is in) Done, validates a shared token, and skips tickets that already have a CSAT-sent label.
6. Fetches the Jira issue to determine channel and contact details, builds a CSAT form link, and sends the CSAT request via WAHA WhatsApp API or Gmail.
7. Adds a Jira comment and label to record that the CSAT request was sent, then accepts CSAT form submissions, writes the score (and optional custom field) to Jira, and optionally logs the CSAT as a HubSpot note.

## Setup

1. Add Jira HTTP Basic credentials (email + API token) and update the Jira base URL, project key, Done status name, label names, and custom field IDs in the embedded configuration code.
2. Configure the Jira webhook to POST to this workflow’s “jira-csat” webhook URL and include the shared token (query parameter or x-webhook-token header) matching the workflow configuration.
3. Connect a Gmail OAuth2 account for sending customer emails and set the sender account you want to use.
4. Provide WAHA (WhatsApp HTTP API) header-auth credentials and confirm your WAHA base URL and session ID are correct for sending WhatsApp messages.
5. If you use HubSpot logging, add a HubSpot private app token as header auth and ensure the Jira ticket contains the HubSpot contact ID custom field.
6. After importing the template, copy the CSAT Form Trigger webhook path into the “CSAT Form Path Config” node so generated form links point to the correct form endpoint.

## FAQ

**What platforms does this workflow integrate with?**  
It integrates with Jira, Gmail, WhatsApp (via WAHA API), and HubSpot.

**How does the workflow send CSAT requests to customers?**  
CSAT requests are sent via WhatsApp using the WAHA API or via Gmail email.

**Can the workflow log CSAT responses in HubSpot?**  
Yes, it can optionally log CSAT responses as notes in HubSpot if a contact ID is provided.

## Related n8n templates from Intuz

- [Generate unique GPT-4 tweets on a schedule, skip duplicates via Google Sheets, and post them to Twitter (X) automatically.](https://github.com/Intuz-production/Twitter-Post-Automation)
- [Turn confirmed Airtable sales orders into QuickBooks invoices — find or create the customer, generate the invoice, and write the Invoice ID back to Airtable.](https://github.com/Intuz-production/Airtable-to-QuickBooks-invoice-automation)
- [Get instant Slack alerts when QuickBooks invoices are created or updated — customer, amount, and due date in your team channel, in real time.](https://github.com/Intuz-production/QuickBooks-Slack-Automation)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
