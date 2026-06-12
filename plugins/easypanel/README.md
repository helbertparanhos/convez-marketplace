# Easypanel MCP — plugin Convez

Controle total do [Easypanel](https://easypanel.io) pelo Claude Code: projetos, serviços, deploys, env vars, logs, bancos de dados, volumes, portas, compose e manutenção do servidor. **57 tools** + acesso tRPC raw. Servidor MCP: [`easypanel-mcp-server`](https://www.npmjs.com/package/easypanel-mcp-server).

## Instalação

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
claude plugin install easypanel@convez
```

## Variáveis de ambiente (obrigatórias)

| Variável | O que é | Onde obter |
|----------|---------|------------|
| `EASYPANEL_URL` | URL do seu painel (ex.: `https://painel.seudominio.com`) | Endereço da sua instalação |
| `EASYPANEL_TOKEN` | Token de API | Easypanel → Settings → API |

```bash
# Unix/macOS
export EASYPANEL_URL="https://painel.seudominio.com"
export EASYPANEL_TOKEN="seu-token"

# Windows (PowerShell)
$env:EASYPANEL_URL = "https://painel.seudominio.com"
$env:EASYPANEL_TOKEN = "seu-token"
```

Reinicie a sessão do Claude Code depois de configurar.

## Teste rápido

Peça ao Claude: *"liste meus projetos do Easypanel"* — deve responder com a lista via tool `list_projects`.
