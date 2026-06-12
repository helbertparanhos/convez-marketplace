# Vercel MCP Pro — plugin Convez

O servidor MCP mais completo da [Vercel](https://vercel.com): **65+ tools tipadas** cobrindo toda a REST API — deployments, projetos, env vars, domínios, DNS, aliases, certificados, logs, checks, webhooks, edge config e times — além do escape hatch `vercel_raw` e modo readonly de segurança. Servidor MCP: [`vercel-mcp-pro`](https://www.npmjs.com/package/vercel-mcp-pro).

## Instalação

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
claude plugin install vercel-pro@convez
```

## Variáveis de ambiente

| Variável | Obrigatória | O que é | Onde obter |
|----------|-------------|---------|------------|
| `VERCEL_TOKEN` | Sim | Token de acesso | vercel.com → Settings → Tokens |
| `VERCEL_TEAM_ID` | Não | Escopo de team (contas em time) | vercel.com → Team Settings → General |

```bash
# Unix/macOS
export VERCEL_TOKEN="seu-token"

# Windows (PowerShell)
$env:VERCEL_TOKEN = "seu-token"
```

Reinicie a sessão do Claude Code depois de configurar. Sem team? Deixe `VERCEL_TEAM_ID` sem valor — o servidor usa a conta pessoal.

## Teste rápido

Peça ao Claude: *"liste meus projetos da Vercel"* — deve responder via tool `list_projects`.
