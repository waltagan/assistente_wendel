# Setup de MCP Servers

Guia para configurar os servidores MCP que potencializam o assistente.

## GitHub MCP

Permite ao Marcus criar issues, PRs, buscar código e gerenciar repositórios.

```json
"github": {
  "command": "/opt/homebrew/bin/npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "seu-token-aqui"
  }
}
```

Token: github.com/settings/tokens → Personal Access Token (classic)
Scopes mínimos: `repo`, `read:org`, `read:user`

## Google Workspace MCP

Permite ao Marcus acessar Gmail, Calendar, Drive, Docs e Sheets.

```json
"google-workspace": {
  "command": "/opt/homebrew/bin/npx",
  "args": ["-y", "@aaronsb/google-workspace-mcp"],
  "env": {
    "GOOGLE_CLIENT_ID": "seu-client-id",
    "GOOGLE_CLIENT_SECRET": "seu-client-secret"
  }
}
```

Setup: console.cloud.google.com → APIs & Services → OAuth 2.0

## Voice Mode MCP (opcional)

Permite conversas por voz com o Marcus.

```json
"voice-mode": {
  "command": "uvx",
  "args": ["voice-mode"]
}
```

Requer: `uv` instalado (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
