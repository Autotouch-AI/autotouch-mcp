# Autotouch MCP server

Work your [Autotouch](https://www.autotouch.ai) workspace from GitHub Copilot, ChatGPT, Claude, Claude Code, Google Antigravity, Gemini CLI and any other MCP client. Autotouch is an AI sales engagement platform: research accounts, find contacts, build lists, and run multichannel sequences and tasks.

This is a hosted (remote) MCP server. There is nothing to install or run locally. This repository holds the documentation and the registry entry; the server itself runs at Autotouch.

| | |
|---|---|
| Server URL | `https://app.autotouch.ai/api/connected-apps/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (sign in to Autotouch, approve on a consent screen). No API key. |
| Registry name | `ai.autotouch/autotouch` |
| Docs | [Connect Autotouch to ChatGPT and Claude](https://www.autotouch.ai/docs/api/connect-chatgpt-claude) |

## What it does

From the conversation you can:

- Find companies and people.
- Build a list into a Research Table.
- Run research and enrichment on a table: company and person research, verified work emails and mobile numbers, and fit scoring.
- Create and update leads.
- Create and review multichannel sequences (email, LinkedIn and calls) and enroll the leads you choose.
- See and manage tasks.
- Review Actions (accounts and prospects showing intent, with a proposed next step) and approve or dismiss them.

In hosts that support in-chat app views, Research Tables, sequence review and Tasks open as views inside the conversation.

## Requirements

An Autotouch account. Sign up at [autotouch.ai](https://www.autotouch.ai).

## Configure

### GitHub Copilot in VS Code

Add to `.vscode/mcp.json` in your workspace (or your user `mcp.json`):

```json
{
  "servers": {
    "autotouch": {
      "type": "http",
      "url": "https://app.autotouch.ai/api/connected-apps/mcp"
    }
  }
}
```

Start the server from the MCP view and sign in to Autotouch when prompted.

### Claude Code

```bash
claude mcp add --transport http autotouch https://app.autotouch.ai/api/connected-apps/mcp
```

Then authenticate when prompted.

### Claude

Add Autotouch as a custom connector, enter the server URL above, then sign in and approve the permissions you want.

### ChatGPT

Add Autotouch as a custom app or connector, enter the server URL above, then sign in and approve the permissions you want.

### Install in Google Antigravity / Gemini CLI / Kiro / Cursor

Google Antigravity: this repository is an Antigravity plugin (`.antigravity-plugin/plugin.json` and `mcp_config.json`). Install it from its GitHub URL, `https://github.com/Autotouch-AI/autotouch-mcp`, or via the Antigravity Marketplace once listed.

Gemini CLI:

```bash
gemini extensions install https://github.com/Autotouch-AI/autotouch-mcp
```

Kiro: this repository is a Kiro power (`plugin.json` and `mcp.json`). Add it from its GitHub URL, `https://github.com/Autotouch-AI/autotouch-mcp`.

Cursor: this repository is a Cursor plugin (`.cursor-plugin/plugin.json` and `mcp.json`). Until it is listed in the Cursor Marketplace, add the server from `mcp.json` to your Cursor MCP settings.

Sign in to Autotouch when prompted. No API key is needed.

### Other MCP clients

Point any client that supports remote Streamable HTTP servers with OAuth at `https://app.autotouch.ai/api/connected-apps/mcp`.

## Use

Try prompts like:

- "Build a list of SDR managers at B2B software companies in New York and put it in a Research Table."
- "Which of my accounts are showing buying signals this week, and what should I do next?"
- "Show my open tasks and open the sequence they belong to."

## Permissions and safety

On the consent screen you choose what to grant:

- Read Research Tables.
- Read sequences and drafts.
- Read tasks.
- Use Autotouch with your account permissions (needed for anything that acts).

The assistant acts as you, with your existing Autotouch permissions and workspace credits. Anything that changes data, spends credits or can reach a person asks for your confirmation first. Sequence sends follow that sequence's approval settings. A read-only connection cannot run actions.

A connection lasts 30 days. To disconnect, open **Connected apps** in Autotouch and remove the connection.

## Contact data and opt-outs

**Contact data.** Business contact details come from third-party business data providers, public web sources and records your team adds. We process them on the basis of legitimate interests in business-to-business sales. Anyone listed can ask for access, correction or removal at [support@autotouch.ai](mailto:support@autotouch.ai).

**Opt-outs.** You can add an unsubscribe link to sequence emails. When someone unsubscribes, their address is blocked in your workspace and their active sequences end. You're responsible for following the outreach laws that apply to you.

**Data from your assistant.** What you ask the assistant to save, such as leads, notes and sequences, is stored in your Autotouch workspace and stays there until it is deleted. See the [privacy policy](https://www.autotouch.ai/privacy-policy).

## Troubleshooting

- **The connection expired.** Reconnect from your client and approve again.
- **A read-only connection asks you to reconnect.** Reconnect and approve "Use Autotouch with your account permissions".
- **An action is waiting for confirmation.** Confirm in your client to continue, or decline to stop.

## Support

[support@autotouch.ai](mailto:support@autotouch.ai) · [Privacy](https://www.autotouch.ai/privacy-policy) · [Terms](https://www.autotouch.ai/terms-of-service) · [Security](https://www.autotouch.ai/security)
