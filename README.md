# AltFinder MCP Server

Official remote **Streamable HTTP** MCP Server for **[AltFinder](https://altfinder.cn)** — a verified software & open-source alternatives decision catalog covering **950+ open-source tools, MCP servers, Agent skills, commercial comparison matrices, and combo workflows**.

Unlike generic directory listings, AltFinder focuses on **verifiable engineering facts**:
- **License & Open-Core paywall boundaries** (MIT / Apache-2.0 / AGPL-3.0 / BSL-1.1 / enterprise gates on SSO, RBAC, and Audit Logs)
- **Side-by-side 4-route comparisons** (Open-Source Self-Hosted, Cost-Effective SaaS, Multi-Tool Workflows, Agent + MCP) showing the **80% covered vs. 20% missing**
- **Real China usability probes** (direct network access, Chinese UI support, payment threshold, Docker/deployment complexity)
- **12-month pitfall evidence** with direct GitHub Issue / Release references

> **中文简介**：[AltFinder](https://altfinder.cn) 官方远程只读 MCP Server。面向开发者与 AI Agent，提供已核验的开源平替、企业收费墙（SSO/RBAC/审计）、国内落地体检、近 12 个月避坑证据及商业软件四路线对照查询。

---

## Endpoint & Authentication

- **Remote Endpoint (Streamable HTTP)**: `https://altfinder.cn/api/mcp`
- **Discovery**: `initialize` and `tools/list` work anonymously.
- **Tool Calls**: Require a **free Bearer API key** (`Authorization: Bearer <key>`, 30 requests/min).
  1. Sign in via email magic link at **https://altfinder.cn/login**
  2. Open **Account (`/account`)** and generate your free key (`af_live_...`)

---

## Available Read-Only Tools

| Tool | Description |
| :--- | :--- |
| `altcatalog_catalog_search` | Search verified software alternatives, MCP servers, comparison topics, and combo workflows by software name or workflow pain point. Returns canonical slugs. |
| `altcatalog_software` | Fetch one tool's full verified selection profile: GitHub metrics, license, deploy tier, enterprise paywall checks (SSO/RBAC/Audit), China usability probe, peer comparisons, and pitfall evidence. |
| `altcatalog_vs` | Fetch a commercial software's 4-route side-by-side comparison (e.g. Notion, Confluence, Jira, Airtable, Zapier, Cursor, Postman, Adobe PDF) with feature coverage counts, cost deltas, and explicit boundaries. |

---

## Quick Setup (Cursor / Claude Code / Hermes / Generic Remote MCP)

```json
{
  "mcpServers": {
    "altfinder": {
      "url": "https://altfinder.cn/api/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_ALTFINDER_KEY>"
      }
    }
  }
}
```

### Verify with `curl`

```bash
curl -X POST https://altfinder.cn/api/mcp \
  -H "Authorization: Bearer <YOUR_ALTFINDER_KEY>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"altcatalog_catalog_search","arguments":{"query":"Notion"}}}'
```

---

## Links

- Website: https://altfinder.cn
- Side-by-Side Comparisons: https://altfinder.cn/vs
- Open-Source Software Directory: https://altfinder.cn/software
- MCP & Agent Skill Directory: https://altfinder.cn/mcp
- Machine-Readable Index (`llms.txt`): https://altfinder.cn/llms.txt
