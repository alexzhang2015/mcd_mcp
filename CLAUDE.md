# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a McDonald's China MCP (Model Context Protocol) integration project. It provides Claude Code skills to interact with McDonald's coupon and campaign services.

## MCP Server

The project connects to McDonald's remote MCP server at `https://mcp.mcd.cn/mcp-servers/mcd-mcp` using HTTP transport. Configuration is in `.mcp.json`.

**Important**: McDonald's documentation specifies `"type": "streamablehttp"` but Claude Code requires `"type": "http"`. The HTTP transport correctly handles the streamable HTTP protocol.

### Configuration (`.mcp.json`)

```json
{
  "mcpServers": {
    "mcd-mcp": {
      "type": "http",
      "url": "https://mcp.mcd.cn/mcp-servers/mcd-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

Get your MCP Token from: https://open.mcd.cn/mcp/doc

## Available MCP Tools

| Tool | Description |
|------|-------------|
| `campaign-calender` | Query monthly marketing campaigns (accepts optional `specifiedDate` in yyyy-MM-dd format) |
| `available-coupons` | List coupons available to claim from "麦麦省" |
| `auto-bind-coupons` | Auto-claim all available coupons |
| `my-coupons` | Query user's claimed coupons |
| `now-time-info` | Get current server time |

## Custom Slash Commands

Located in `.claude/commands/`, triggered with `/command-name`:

| Command | Description |
|---------|-------------|
| `/mcd` | 麦当劳MCP通用助手 |
| `/mcd-activities` | 查询活动日历 |
| `/mcd-coupons` | 查询可领取的优惠券 |
| `/mcd-claim` | 一键领取所有优惠券 |
| `/mcd-my-coupons` | 查询我的优惠券 |

## Skills (自然语言触发)

Located in `.claude/skills/`, automatically triggered by natural language:

| Skill | Trigger Examples |
|-------|------------------|
| `mcd` | "麦当劳有什么优惠"、"帮我查一下麦当劳" |
| `mcd-activities` | "有什么活动"、"最近有啥优惠活动" |
| `mcd-coupons` | "有什么券可以领"、"能领哪些券" |
| `mcd-claim` | "帮我领券"、"一键领取" |
| `mcd-my-coupons` | "我有什么券"、"我领了哪些券" |

## Project Structure

```
.claude/
├── settings.json           # MCP server configuration
├── commands/               # Slash commands (explicit /command trigger)
│   ├── mcd.md
│   ├── mcd-activities.md
│   ├── mcd-coupons.md
│   ├── mcd-claim.md
│   └── mcd-my-coupons.md
└── skills/                 # Skills (natural language auto-trigger)
    ├── mcd/SKILL.md
    ├── mcd-activities/SKILL.md
    ├── mcd-coupons/SKILL.md
    ├── mcd-claim/SKILL.md
    └── mcd-my-coupons/SKILL.md
```
