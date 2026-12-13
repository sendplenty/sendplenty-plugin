# SendPlenty for Claude and Grok

Connects Claude (Claude.ai, Claude Desktop, Claude Code, Cowork) and Grok Build to
[SendPlenty](https://sendplenty.com) through its remote MCP server.

Run your email marketing by chat: build contact lists, draft and schedule campaigns, send yourself a test and read opens and clicks afterwards.

## What the tools can do

The tools read and change your SendPlenty account. They can add, edit, import,
move and delete contacts and contact lists, export lists, create, edit,
duplicate, schedule, cancel and send email campaigns to your contacts, send
test emails, create and edit templates and email categories, set up sending
domains and senders, connect a domain and change its DNS records, update your
company settings, leave a company and transfer company ownership to another
member. Sending a campaign emails real people; the assistant asks you before
it schedules or sends one.

## Install

**Claude Code**

```
/plugin marketplace add sendplenty/sendplenty-plugin
/plugin install sendplenty@sendplenty-plugin
```

**Gemini CLI**

```
gemini extensions install https://github.com/sendplenty/sendplenty-plugin
```

**Claude.ai / Desktop / Grok (grok.com):** add a custom connector with this URL:

```
https://app.sendplenty.com/api/v0/mcp/tools
```

You sign in with your SendPlenty account the first time a tool is used.

## Network endpoints and credentials

- MCP server: `https://app.sendplenty.com/api/v0/mcp/tools` (streamable HTTP).
- Sign-in: OAuth 2.0 with PKCE against `https://app.sendplenty.com`. The plugin stores no
  credentials and asks for no API keys.

## Contents

- `.mcp.json`: the remote MCP server.
- `skills/sendplenty/SKILL.md`: how to use the tools safely.

## Support

- Website: https://sendplenty.com
- Privacy: https://sendplenty.com/privacy
- Terms: https://sendplenty.com/terms

## License

MIT
