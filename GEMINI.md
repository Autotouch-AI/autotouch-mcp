# Autotouch AI — Gemini CLI Extension

This extension connects Gemini CLI to your [Autotouch AI](https://www.autotouch.ai) workspace over the hosted remote MCP server (`https://app.autotouch.ai/api/connected-apps/mcp`, Streamable HTTP + OAuth 2.1).

## Authentication

- No API key is required. On first use, Gemini CLI opens the Autotouch OAuth consent flow so you can sign in and pick your scopes.
- A connection stays active for 30 days and can be revoked anytime under **Connected apps** in Autotouch.
- If a tool reports that a read-only connection cannot perform an action, reconnect and grant "Use Autotouch with your account permissions".

## What you can do with Autotouch

Autotouch is an outbound harness for B2B sales teams:

- **Accounts and leads**: Search companies and contacts, create or update leads, and inspect account history.
- **Research Tables**: Build target lists and run AI account research, waterfall enrichment for verified work emails and mobile numbers, and fit scoring.
- **Buying signals and Actions**: Review accounts and prospects showing intent (hiring, funding, job changes, company news) along with proposed next steps and evidence.
- **Multichannel sequences**: Create, inspect, and manage sequences across email, phone calls, and LinkedIn, and enroll selected leads.
- **Tasks and inbox**: Check tasks due today, review drafts, and manage follow-ups.

## Working guidelines for Gemini

1. **Inspect before mutating**: Start with read tools to confirm target accounts, leads, Research Tables, sequences, or pending Actions before making changes.
2. **Require explicit confirmation**: Always ask the user for confirmation before executing any tool that modifies records, spends enrichment credits, enrolls leads into a sequence, or can send an email or LinkedIn message. Nothing is sent to a prospect without rep approval.
3. **Stay accurate on capabilities**: Autotouch supports email, phone calls (power and parallel dialer up to 6 lines), and LinkedIn in multichannel sequences, with two-way sync for Attio and HubSpot plus Salesforce integration.

## Documentation

- Setup guide: https://www.autotouch.ai/docs/api/connect-chatgpt-claude
- Website: https://www.autotouch.ai
- Support: support@autotouch.ai
