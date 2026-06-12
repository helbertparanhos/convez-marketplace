# Convez — Marketplace de Plugins para Claude Code 🇧🇷

Marketplace brasileiro de plugins para o [Claude Code](https://code.claude.com): skills, agents, hooks e servidores MCP curados pela [Convez](https://convez.ai), em português.

## Instalação rápida

### 1. Adicione o marketplace (uma vez só)

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
```

### 2. Instale um plugin

```bash
claude plugin install exemplo@convez
```

### Ou faça tudo pelo modo interativo

Dentro do Claude Code:

```
/plugin marketplace add helbertparanhos/convez-marketplace
/plugin
```

O comando `/plugin` abre a interface interativa — na aba **Discover** você navega pelos plugins do marketplace `convez` e instala com Enter.

### Ou em 1 comando, via npx

```bash
npx convez install exemplo
```

> O CLI `convez` é um wrapper dos comandos nativos `claude plugin` — veja [convez.ai](https://convez.ai) para buscar plugins com o comando de instalação pronto.

## Plugins disponíveis

| Plugin | Descrição | Instalação |
|--------|-----------|------------|
| `easypanel` | Easypanel completo: deploys, serviços, logs, bancos (57 tools) | `claude plugin install easypanel@convez` |
| `vercel-pro` | Vercel completa: deployments, domínios, DNS, logs (65+ tools) | `claude plugin install vercel-pro@convez` |
| `resend` | Resend: e-mails, domínios, broadcasts + diagnóstico de entrega | `claude plugin install resend@convez` |
| `postforme` | Agende e publique em 9 redes sociais (27+ tools) | `claude plugin install postforme@convez` |
| `clickup-pro` | ClickUp completo: tasks, docs, sprints, time tracking (161 tools) | `claude plugin install clickup-pro@convez` |
| `exemplo` | Plugin de demonstração: skill PT-BR + MCP Context7 embutido | `claude plugin install exemplo@convez` |
| `superpowers` | Plugin externo (repo do autor), agregado pelo marketplace | `claude plugin install superpowers@convez` |

> Os plugins de MCP exigem variáveis de ambiente (chaves de API) — veja o README de cada um em [`plugins/`](plugins/).

A lista completa e atualizada fica em [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) e no site [convez.ai](https://convez.ai).

## Como funciona

- Um **marketplace** é um repositório com `.claude-plugin/marketplace.json` listando plugins.
- Os plugins podem ser **hospedados aqui** (pasta [`plugins/`](plugins/)) ou **referenciados de repositórios externos** (`"source": {"source": "github", "repo": "autor/repo"}`) — assim agregamos plugins da comunidade BR sem hospedar o código.
- Um **plugin** pode conter skills, commands, agents, hooks e um `.mcp.json` que registra servidores MCP **automaticamente na instalação** — sem editar `settings.json` na mão.

## Quero listar meu plugin aqui

1. Estruture seu repo conforme o [plugin exemplo](plugins/exemplo/) (`.claude-plugin/plugin.json` é o mínimo).
2. Valide com `claude plugin validate .`
3. Abra uma issue ou PR adicionando seu plugin ao `marketplace.json` com `"source": {"source": "github", "repo": "seu-usuario/seu-repo"}`.
4. Quer alcance global? Submeta também ao diretório oficial da Anthropic — guia em PT-BR no [convez.ai](https://convez.ai).

## Atualizações

```bash
# Atualizar o catálogo do marketplace
claude plugin marketplace update convez

# Atualizar um plugin instalado
claude plugin update exemplo

# Remover
claude plugin uninstall exemplo
```

## Links

- 🌐 Site/diretório: https://convez.ai
- 📚 Docs oficiais de plugins: https://code.claude.com/docs/en/plugins-reference
- 🏪 Criar seu próprio marketplace: https://code.claude.com/docs/en/plugin-marketplaces

---

Mantido por [Convez](https://convez.ai) · Licença MIT
