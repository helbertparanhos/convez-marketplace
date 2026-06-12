# ClickUp MCP Pro — plugin Convez

O servidor MCP mais completo do [ClickUp](https://clickup.com): **161 tools tipadas** cobrindo toda a API v2/v3 — tasks, listas, docs, chat, metas, sprints, time tracking, webhooks e guests — além do escape hatch `clickup_raw` e modo readonly de segurança. Servidor MCP: [`clickup-mcp-pro`](https://www.npmjs.com/package/clickup-mcp-pro).

## Instalação

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
claude plugin install clickup-pro@convez
```

## Variáveis de ambiente

| Variável | Obrigatória | O que é | Onde obter |
|----------|-------------|---------|------------|
| `CLICKUP_API_TOKEN` | Sim | Token pessoal (`pk_...`) | ClickUp → Settings → Apps → API Token |
| `CLICKUP_TEAM_ID` | Não | ID do workspace | número na URL do ClickUp (`app.clickup.com/{id}/...`) |

```bash
# Unix/macOS
export CLICKUP_API_TOKEN="pk_seu-token"

# Windows (PowerShell)
$env:CLICKUP_API_TOKEN = "pk_seu-token"
```

Reinicie a sessão do Claude Code depois de configurar.

## Teste rápido

Peça ao Claude: *"mostra a hierarquia do meu workspace do ClickUp"* — deve responder com spaces, folders e listas.
