# Resend MCP — plugin Convez

O servidor MCP mais completo da API [Resend](https://resend.com): envio de e-mails, gestão de domínios, contatos, broadcasts, templates e webhooks — mais uma camada única de **debug/diagnóstico** (análise de deliverability, troubleshooting de DNS, inspeção de e-mails). Servidor MCP: [`resend-email-mcp`](https://www.npmjs.com/package/resend-email-mcp).

## Instalação

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
claude plugin install resend@convez
```

## Variáveis de ambiente

| Variável | Obrigatória | O que é | Onde obter |
|----------|-------------|---------|------------|
| `RESEND_API_KEY` | Sim | Chave de API (`re_...`) | resend.com → API Keys |
| `RESEND_FROM` | Não | Remetente padrão (ex.: `Acme <oi@acme.com>`) | Domínio verificado na Resend |

```bash
# Unix/macOS
export RESEND_API_KEY="re_sua-chave"
export RESEND_FROM="Sua Marca <oi@seudominio.com>"

# Windows (PowerShell)
$env:RESEND_API_KEY = "re_sua-chave"
$env:RESEND_FROM = "Sua Marca <oi@seudominio.com>"
```

Reinicie a sessão do Claude Code depois de configurar.

## Teste rápido

Peça ao Claude: *"liste meus domínios da Resend"* — deve responder com os domínios e o status de verificação de cada um.
