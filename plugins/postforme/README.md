# Post for Me MCP — plugin Convez

O servidor MCP mais completo da API [Post for Me](https://postforme.dev): **27+ tools tipadas** para agendar e publicar conteúdo em **9 plataformas** (Instagram, Facebook, TikTok, YouTube, X, LinkedIn, Pinterest, Threads, Bluesky) — posts, agendamento, drafts, upload de mídia, analytics, contas sociais, previews e webhooks. Servidor MCP: [`postforme-mcp-pro`](https://www.npmjs.com/package/postforme-mcp-pro).

## Instalação

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
claude plugin install postforme@convez
```

## Variáveis de ambiente (obrigatórias)

| Variável | O que é | Onde obter |
|----------|---------|------------|
| `POSTFORME_API_KEY` | Chave de API (`pfm_...`) | postforme.dev → dashboard → API Keys |

```bash
# Unix/macOS
export POSTFORME_API_KEY="pfm_sua-chave"

# Windows (PowerShell)
$env:POSTFORME_API_KEY = "pfm_sua-chave"
```

Reinicie a sessão do Claude Code depois de configurar.

## Teste rápido

Peça ao Claude: *"liste minhas contas sociais conectadas no Post for Me"* — deve responder com as contas e plataformas vinculadas.
