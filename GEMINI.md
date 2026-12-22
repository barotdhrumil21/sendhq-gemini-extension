# SendHQ MCP Playbook

SendHQ connects to `https://mcp.sendhq.cc/mcp` to let you send and receive transactional email from verified custom domains, manage templates and DNS verification, and monitor deliverability across 59 MCP tools.

Always confirm with the user before sending real emails (`send_email`, `send_batch`) or deleting domains, templates, or messages.

## Recommended Workflow

1. **Check domains & verification**: List your verified sending domains and inspect DNS / Domain Connect status before sending from a new address.
2. **Read & triage inboxes**: Inspect incoming threads, labels, and attachments in your custom-domain inbox.
3. **Draft & send safely**: Prefer creating drafts or previewing templates first; ask the user to confirm recipients, subject, and body before calling `send_email` or `send_batch`.
4. **Diagnose deliverability**: Check delivery events, bounces, suppressions, sender reputation, and weekly stats to troubleshoot missing or bounced messages.

## Links

- Website: https://sendhq.cc
- MCP Docs: https://sendhq.cc/docs/mcp
- MCP Registry: `cc.sendhq/sendhq`
