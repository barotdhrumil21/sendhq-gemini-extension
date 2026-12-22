# SendHQ — Gemini CLI Extension

Send and receive transactional email from your verified custom domains, manage templates and DNS verification, and inspect deliverability stats — directly from Gemini CLI.

## Install

```bash
gemini extensions install https://github.com/barotdhrumil21/sendhq-gemini-extension
```

## What's Included

- **Remote MCP Server**: Connects via Streamable HTTP to `https://mcp.sendhq.cc/mcp` (OAuth 2.1 + PKCE).
- **59 Email & Deliverability Tools**: Sending (`send_email`, `send_batch`, drafts, templates), receiving (inboxes, threads, labels, attachments), domains (add, verify, DNS provider and Domain Connect links), and deliverability (events, suppressions, sender reputation, stats).
- **Context Playbook (`GEMINI.md`)**: Guides Gemini CLI to verify domains, draft safely, and confirm before sending email or deleting data.

## Example Prompts

- *"What's in my SendHQ inbox?"*
- *"Send a test email from support@ my domain saying the order shipped."*
- *"Why did the invoice email bounce?"*
- *"Show my deliverability stats for this week."*

## Links

- Website: [sendhq.cc](https://sendhq.cc)
- MCP Docs: [sendhq.cc/docs/mcp](https://sendhq.cc/docs/mcp)
- MCP Server Repo: [barotdhrumil21/sendhq-mcp](https://github.com/barotdhrumil21/sendhq-mcp)
- MCP Registry: `cc.sendhq/sendhq`
