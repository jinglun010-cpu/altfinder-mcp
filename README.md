# AltFinder MCP Server

Official remote **Streamable HTTP** MCP Server for **[AltFinder](https://altfinder.cn)** — an open-source alternatives, MCP server, and Agent skill selection catalog covering **950+ projects, commercial comparison matrices, and multi-tool workflows**.

### Data Methodology & Transparency
AltFinder combines **automated objective collection** with **human-spot-checked comparison matrices** (rather than claiming manual hands-on verification of every listed repo):
- **Automated objective signals**: GitHub repository activity, SPDX license detection, Docker/release deployment signals, domestic HTTP reachability probes, and structured analysis from official docs/READMEs.
- **Human-spot-checked core matrices**: Side-by-side 4-route comparisons (Open-Source Self-Hosted, Commercial SaaS, Multi-Tool Workflows, Agent + MCP) highlighting the **80% covered vs. 20% missing**, Open-Core paywall notes (SSO/RBAC/Audit), and source-linked caveats.
- Every profile links back to official documentation, pricing pages, or GitHub Issues so you can verify critical decisions at the source.

> **中文简介**：[AltFinder](https://altfinder.cn) 官方远程只读 MCP Server。基于 GitHub 客观指标、官方文档、国内网络探针与 AI 结构化整理，收录 950+ 款开源工具、MCP Server 与 Agent Skill，并对核心商业软件平替矩阵进行人工抽核，聚焦协议边界、企业特性收费墙线索、国内可用性与避坑参考。

---

## Endpoint & Authentication

- **Remote Endpoint (Streamable HTTP)**: `https://altfinder.cn/api/mcp`
- **Authentication Required**: Calling MCP tools requires a **free Bearer API key** (`Authorization: Bearer <key>`, 30 requests/min). Anonymous tool calls are not supported.
  1. Sign in via email magic link at **https://altfinder.cn/login**
  2. Open **Account (`/account`)** and generate your free key (`af_live_...`)

---

## Available Read-Only Tools

| Tool | Description |
| :--- | :--- |
| `altcatalog_catalog_search` | Search indexed software alternatives, MCP servers, comparison topics, and combo workflows by software name or workflow pain point. Returns canonical slugs. |
| `altcatalog_software` | Fetch a tool's structured selection profile: GitHub metrics, SPDX license, deployment tier, enterprise paywall notes (SSO/RBAC/Audit), China reachability probe, peer deltas, and source-linked caveats. |
| `altcatalog_vs` | Fetch a commercial software's 4-route side-by-side comparison (e.g. Notion, Confluence, Jira, Airtable, Zapier, Cursor, Postman, Adobe PDF) with feature coverage counts, cost comparisons, and explicit boundaries. |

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
