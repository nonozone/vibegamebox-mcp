# VibeGameBox MCP Server (`vibegamebox-mcp`)

> Official Zero-Auth Remote Streamable HTTP MCP server for **[VibeGameBox](https://vibegamebox.com)** — the open directory & free sandboxed hosting platform for indie & AI/vibe-coded web games.

Connect `https://vibegamebox.com/mcp/` to **Cursor, Claude Code, Codex, Windsurf, or Antigravity** so your AI coding agent can:
1. **Preflight & Host Web Games Free** (`preflight_game_check`, `create_upload_ticket`, `upload_game_asset`) — host HTML5, Cocos, Unity WebGL (`.br`/`.gz`), Godot, and Three.js builds on sandboxed `play.vibegamebox.com`
2. **Publish & Manage Directly from Your IDE** (`submit_game`, `update_game`, `claim_game`, `get_submission_status`)
3. **Inspect Real Playtest Retention & Bug Notes** (`get_game_telemetry`) — live 15s–5m playtest retention and player feedback
4. **Search Games & Fetch Creator Badges** (`search_games`, `get_game`, `get_game_badge`, `request_badge_boost`, `get_publishing_guide`)

---

## Quick Setup (Zero API Key Required)

### Claude Code CLI
```bash
claude mcp add --transport http vibegamebox https://vibegamebox.com/mcp/
```

### Cursor / Antigravity / Windsurf (`mcp_config.json`)
```json
{
  "mcpServers": {
    "vibegamebox": {
      "url": "https://vibegamebox.com/mcp/"
    }
  }
}
```

### Discovery Endpoints
- **Streamable HTTP Endpoint**: `https://vibegamebox.com/mcp/`
- **MCP Manifest**: `https://vibegamebox.com/.well-known/mcp.json`
- **Interactive Docs & Guide**: `https://vibegamebox.com/mcp/`
- **Contact**: `hello@vibegamebox.com`

---

## Available MCP Tools

| Tool | Description |
| :--- | :--- |
| `preflight_game_check` | Validate your web game bundle structure and hosting readiness |
| `create_upload_ticket` | Create an upload ticket for hosting your game build on `play.vibegamebox.com` |
| `upload_game_asset` | Upload HTML5, Unity WebGL, Godot, Cocos, or Three.js build files |
| `submit_game` | Submit a playable web game to the VibeGameBox directory |
| `update_game` | Update game metadata, links, or build details |
| `claim_game` | Claim ownership of an existing game listing |
| `get_submission_status` | Check review and publication status |
| `get_game` | Retrieve structured details for a listed game |
| `get_game_telemetry` | Inspect live 15s–5m playtest retention and player bug notes |
| `search_games` | Search indie & AI-built web games on VibeGameBox |
| `get_game_badge` | Generate embeddable HTML / Markdown Creator README badges |
| `request_badge_boost` | Verify your embedded badge to unlock Fast-Track review and boost |
| `get_publishing_guide` | Fetch best-practice publishing & leaderboard SDK instructions |

## Prompts & Resources
- **Prompts**: `publish-web-game`, `publish-wechat-minigame`, `iterate-from-playtest`
- **Resources**: `vibegamebox://sdk/leaderboard-postmessage`, `vibegamebox://spec/submission-checklist`, `vibegamebox://charts/weekly`
