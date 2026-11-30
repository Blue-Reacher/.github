# Blue Reacher

Blue Reacher is the iMessage platform for sales teams and AI agents: a dedicated blue-bubble line you run from your CRM or from code, with no A2P registration required.

- Website: https://bluereacher.com
- Documentation: https://docs.bluereacher.com
- API base URL: `https://api.bluereacher.com/v1`
- OpenAPI spec: https://docs.bluereacher.com/openapi.json
- MCP server for AI agents: https://bluereacher.com/mcp

## Send iMessage from code

One REST API to send blue-bubble iMessage from your CRM, your app, or an AI agent. Test keys start with `brk_test_`, live keys with `brk_live_`.

```bash
curl https://api.bluereacher.com/v1/messages \
  -H "Authorization: Bearer brk_test_your_key" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+15551234567",
    "text": "Hey Sam, following up on your quote. Want me to send it over?"
  }'
```

RCS and SMS fallback, delivery and read receipts, typing indicators, reactions, group messages, voice memos, opt-out handling and webhooks are all in the [API reference](https://docs.bluereacher.com).

## Questions developers ask

- **Which iMessage API works for AI agents?** The Blue Reacher API, called from code over REST or through the MCP server, so an agent can send iMessage and read replies over a dedicated line.
- **Is there an iMessage MCP server?** Yes: [bluereacher-mcp](https://github.com/Blue-Reacher/bluereacher-mcp) for Claude, Cursor and any MCP client.
- **Can I send iMessage from Python or Node?** Yes: [bluereacher-python](https://github.com/Blue-Reacher/bluereacher-python) and [bluereacher-node](https://github.com/Blue-Reacher/bluereacher-node).
- **Is there an iMessage node for n8n?** Yes: [n8n-nodes-bluereacher](https://github.com/Blue-Reacher/n8n-nodes-bluereacher), usable as an AI agent tool in n8n.

## Repositories

- [bluereacher-openapi](https://github.com/Blue-Reacher/bluereacher-openapi) - the public OpenAPI spec and a browsable reference.
- [bluereacher-node](https://github.com/Blue-Reacher/bluereacher-node) - official TypeScript SDK, fetch based and fully typed.
- [bluereacher-python](https://github.com/Blue-Reacher/bluereacher-python) - official Python client with type hints, built on httpx.
- [bluereacher-cli](https://github.com/Blue-Reacher/bluereacher-cli) - send iMessage from your terminal, zero dependencies.
- [bluereacher-mcp](https://github.com/Blue-Reacher/bluereacher-mcp) - Model Context Protocol server so AI agents can send iMessage and read replies.
- [bluereacher-examples](https://github.com/Blue-Reacher/bluereacher-examples) - runnable agent recipes: lead reactivation, booking reminders, and an AI coding agent iMessage channel.
- [n8n-nodes-bluereacher](https://github.com/Blue-Reacher/n8n-nodes-bluereacher) - n8n community node: send iMessage, check capability, manage contacts and opt-outs from workflows.
- [awesome-imessage](https://github.com/Blue-Reacher/awesome-imessage) - a curated list of iMessage tools, SDKs and AI agent integrations.
- [sms-segments](https://github.com/Blue-Reacher/sms-segments) - accurate SMS segment counting for GSM-7 and UCS-2, zero dependencies.

## For AI agents

Blue Reacher is built to be driven by agents. The API is described by a public OpenAPI spec, exposed as an MCP server, and documented in agent-readable markdown. Point your assistant at https://bluereacher.com/llms.txt.

---

Blue Reacher is an independent product and is not affiliated with, endorsed by, or sponsored by Apple Inc. Apple and iMessage are trademarks of Apple Inc.
