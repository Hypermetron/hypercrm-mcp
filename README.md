# HyperCRM MCP server

[HyperCRM](https://hypercrm.app) is practice software for clinics: patients, scheduling, billing, forms, reporting and the practice website, in English and Greek. Its MCP server lets an AI assistant work with your practice's data, with the same permissions you have when you sign in.

This repository describes the server. HyperCRM hosts it, so there is nothing to install or run yourself.

| | |
| --- | --- |
| Endpoint | `https://hypercrm.app/api/v1/mcp` |
| Transport | Streamable HTTP (JSON-RPC 2.0) |
| Auth | OAuth 2.1 with PKCE and dynamic client registration |
| Registry name | `app.hypercrm/hypercrm` |
| Full reference | <https://hypercrm.app/docs/mcp> |

## What it can do

75 tools, grouped by area:

| Area | Tools | Examples |
| --- | --- | --- |
| Patients | 10 | find a patient, read their record and notes, add a note |
| Treatment courses | 4 | plan a course of treatment and log its visits |
| Appointments | 6 | today's agenda, free slots, book or move an appointment |
| Billing and invoices | 7 | outstanding balances, record a charge, issue and send an invoice |
| Forms | 5 | intake and consent forms and their submissions |
| Files | 2 | read a patient file through a signed link |
| Catalogue | 7 | chairs, locations, services and patient tags |
| Practice and people | 9 | practice profile, team members, invitations |
| Analytics and search | 6 | dashboard figures, revenue and appointment reports, audit log, search |
| Notifications | 2 | your own inbox |
| Website | 9 | the practice website, its pages and its blog |
| Dental chart | 6 | dental chart and gum chart exams (dental practices only) |

Every tool declares MCP annotations (`title`, `readOnlyHint`, `destructiveHint`, `openWorldHint`), so a client can tell reads from writes, and writes from deletes, before calling anything.

## Setup

You need a HyperCRM account on the Complete plan. There is no API key to copy: the first time your client connects, it registers itself and opens a browser window where you sign in and approve access.

**VS Code / GitHub Copilot** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "hypercrm": {
      "type": "http",
      "url": "https://hypercrm.app/api/v1/mcp"
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http hypercrm https://hypercrm.app/api/v1/mcp
```

**Other clients:** add a remote (streamable HTTP) server with the URL `https://hypercrm.app/api/v1/mcp`.

## Usage

Once connected, ask in plain language. For example:

- "What does tomorrow's schedule look like?"
- "Find a free 45-minute slot for a cleaning next week."
- "Which patients have an outstanding balance over €100?"
- "Add a note to Maria Papadopoulou's record: called to confirm, prefers mornings."
- "How did revenue this month compare with last month?"

## Security

- Each token is tied to one practice. The practice is taken from the token, never from tool arguments, so an assistant cannot reach another practice's data.
- Owner-only actions (reports, the audit log, practice settings, staff changes, website writes) stay owner-only over MCP.
- Access tokens last about an hour, and refresh tokens are single-use and rotated on every refresh. Tokens are opaque and stored only as hashes.

## Support

- Documentation: <https://hypercrm.app/docs/mcp>
- Email: hello@hypercrm.app

HyperCRM is made by [Hypermetron](https://hypermetron.com) in Athens.
