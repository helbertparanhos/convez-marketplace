# Convez — Marketplace de Plugins para Claude Code 🇧🇷

Marketplace brasileiro de plugins para o [Claude Code](https://code.claude.com): skills, agents, hooks e servidores MCP curados pela [Convez](https://convez.dev), em português.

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
npx convez-ai install exemplo
```

> O CLI `convez` é um wrapper dos comandos nativos `claude plugin` — veja [convez.dev](https://convez.dev) para buscar plugins com o comando de instalação pronto.

## Plugins disponíveis

| Plugin | Descrição | Instalação |
|--------|-----------|------------|
| `easypanel` | Easypanel completo: deploys, serviços, logs, bancos (57 tools) | `claude plugin install easypanel@convez` |
| `vercel-pro` | Vercel completa: deployments, domínios, DNS, logs (65+ tools) | `claude plugin install vercel-pro@convez` |
| `resend` | Resend: e-mails, domínios, broadcasts + diagnóstico de entrega | `claude plugin install resend@convez` |
| `postforme` | Agende e publique em 9 redes sociais (27+ tools) | `claude plugin install postforme@convez` |
| `clickup-pro` | ClickUp completo: tasks, docs, sprints, time tracking (161 tools) | `claude plugin install clickup-pro@convez` |
| `exemplo` | Plugin de demonstração: skill PT-BR + MCP Context7 embutido | `claude plugin install exemplo@convez` |

<!-- comunidade:inicio (gerado por scripts/marketplace, não edite à mão) -->
### Da comunidade

Plugins de outros autores, referenciados no repositório de cada um e fixados num commit conferido (`sha`). Entram pelo critério da Convez: nota mínima, licença permissiva, repositório ativo, `claude plugin validate` aprovado e instalação testada.

| Plugin | Descrição | Instalação |
|--------|-----------|------------|
| [`superpowers`](https://github.com/obra/superpowers) | Exemplo de plugin externo: referenciado direto do repositório GitHub do autor, sem hospedar o código aqui. | `claude plugin install superpowers@convez` |
| [`ecc`](https://github.com/affaan-m/ECC) | Sistema operacional nativo para workflows de agentes IA multi-plataforma | `claude plugin install ecc@convez` |
| [`caveman`](https://github.com/JuliusBrussee/caveman) | Comprime prosa técnica em 75%, mantém 100% de precisão | `claude plugin install caveman@convez` |
| [`vizro-e2e-flow`](https://github.com/mckinsey/vizro) | Toolkit low-code para dashboards e apps de dados em Python | `claude plugin install vizro-e2e-flow@convez` |
| [`gsd-core`](https://github.com/open-gsd/gsd-core) | Meta-prompting spec-driven para agentes de IA com loop de 5 fases | `claude plugin install gsd-core@convez` |
| [`harness`](https://github.com/revfactory/harness) | Converta descrições de domínio em times de agentes com skills automáticas | `claude plugin install harness@convez` |
| [`qmd`](https://github.com/tobi/qmd) | Busca híbrida local em markdown com BM25, vetorial e reranking LLM | `claude plugin install qmd@convez` |
| [`plannotator`](https://github.com/backnotprop/plannotator) | Revise planos, código e diffs de agentes IA com anotações visuais colaborativas | `claude plugin install plannotator@convez` |
| [`arcadedb`](https://github.com/ArcadeData/arcadedb) | DBMS multi-modelo com SQL, Cypher, Gremlin e vector embeddings | `claude plugin install arcadedb@convez` |
| [`dbhub`](https://github.com/bytebase/dbhub) | Gateway MCP leve para consultas seguras em múltiplos bancos de dados | `claude plugin install dbhub@convez` |
| [`gograph`](https://github.com/ozgurcd/gograph) | Grafo de chamadas Go para agentes IA — análise local, zero tokens em grep | `claude plugin install gograph@convez` |
| [`evalview`](https://github.com/hidai25/eval-view) | Testes de regressão para agentes IA — detecte mudanças silenciosas antes dos usuários | `claude plugin install evalview@convez` |
| [`gosqlx`](https://github.com/ajitpratap0/GoSQLX) | Parser SQL ultra-rápido para Go: 1.38M ops/sec, zero-copy, 8 dialetos | `claude plugin install gosqlx@convez` |
| [`network-ai`](https://github.com/Jovancoding/Network-AI) | Orquestrador multi-agente com guardrails, estado compartilhado e 29 adapters | `claude plugin install network-ai@convez` |
| [`aimock`](https://github.com/CopilotKit/aimock) | Mock de todas as APIs de IA em um servidor local para testes | `claude plugin install aimock@convez` |
| [`martinloop`](https://github.com/Keesan12/martin-loop) | Controle e segurança para agentes de IA coding com orçamento, verificação e auditoria | `claude plugin install martinloop@convez` |
| [`adeu-redlining`](https://github.com/dealfluence/adeu) | Tradutor bidirecional docx ↔ LLM com track changes automáticas | `claude plugin install adeu-redlining@convez` |
| [`libretto`](https://github.com/cashew-labs/libretto) | Toolkit de automação browser com CLI token-eficiente para agentes de IA | `claude plugin install libretto@convez` |
| [`bagel`](https://github.com/Extelligence-ai/bagel) | Converse com seus sensores e logs robóticos em linguagem natural | `claude plugin install bagel@convez` |
| [`forge`](https://github.com/TT-Wang/forge) | Plan-execute-validate loop com paralelismo e retry inteligente | `claude plugin install forge@convez` |
| [`context-optimizer`](https://github.com/egorfedorov/claude-context-optimizer) | Rastreie tokens e economize em chamadas API do Claude | `claude plugin install context-optimizer@convez` |
| [`vmware-aiops`](https://github.com/vmware-skills/VMware-AIops) | Automação inteligente de VMs e infraestrutura VMware com IA | `claude plugin install vmware-aiops@convez` |
| [`memi`](https://github.com/memi-design/memi) | Design-system memory para coding agents não quebrarem seu design | `claude plugin install memi@convez` |
| [`consensus`](https://github.com/AltimateAI/claude-consensus) | Revisão multi-modelo com síntese consensual para código e planos | `claude plugin install consensus@convez` |
| [`oss-autopilot`](https://github.com/costajohnt/oss-autopilot) | Autopilot alimentado por IA para gerenciar PRs e contribuições OSS | `claude plugin install oss-autopilot@convez` |
| [`bloom`](https://github.com/Li-Evan/BloomTutor) | Tutoria 1-on-1 de IA que se adapta ao seu jeito de aprender | `claude plugin install bloom@convez` |
| [`draft`](https://github.com/drafthq/draft) | Spec e plano antes de codar: fluxos estruturados de desenvolvimento guiado por contexto, para features e correções | `claude plugin install draft@convez` |
| [`outlook-assistant`](https://github.com/littlebearapps/outlook-assistant) | Gerenciador de Outlook inteligente via IA — emails, calendário e contatos | `claude plugin install outlook-assistant@convez` |
| [`mk-qa-master`](https://github.com/kao273183/mk-qa-master) | MCP server para automação e análise de testes cross-framework (web, mobile, API) | `claude plugin install mk-qa-master@convez` |
| [`mycelium`](https://github.com/haabe/mycelium) | Agente pensa antes de codificar: questiona risco, audiência e premissas | `claude plugin install mycelium@convez` |
| [`defang`](https://github.com/DefangLabs/defang) | Deploy Docker Compose para AWS/GCP com um comando | `claude plugin install defang@convez` |
<!-- comunidade:fim -->

> Os plugins de MCP exigem variáveis de ambiente (chaves de API) — veja o README de cada um em [`plugins/`](plugins/).

A lista completa e atualizada fica em [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) e no site [convez.dev](https://convez.dev).

## Como funciona

- Um **marketplace** é um repositório com `.claude-plugin/marketplace.json` listando plugins.
- Os plugins podem ser **hospedados aqui** (pasta [`plugins/`](plugins/)) ou **referenciados de repositórios externos** (`"source": {"source": "github", "repo": "autor/repo"}`) — assim agregamos plugins da comunidade BR sem hospedar o código.
- Um **plugin** pode conter skills, commands, agents, hooks e um `.mcp.json` que registra servidores MCP **automaticamente na instalação** — sem editar `settings.json` na mão.

## Quero listar meu plugin aqui

1. Estruture seu repo conforme o [plugin exemplo](plugins/exemplo/) (`.claude-plugin/plugin.json` é o mínimo).
2. Valide com `claude plugin validate .`
3. Abra uma issue ou PR adicionando seu plugin ao `marketplace.json` com `"source": {"source": "github", "repo": "seu-usuario/seu-repo"}`.
4. Quer alcance global? Submeta também ao diretório oficial da Anthropic — guia em PT-BR no [convez.dev](https://convez.dev).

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

- 🌐 Site/diretório: https://convez.dev
- 📚 Docs oficiais de plugins: https://code.claude.com/docs/en/plugins-reference
- 🏪 Criar seu próprio marketplace: https://code.claude.com/docs/en/plugin-marketplaces

---

Mantido por [Convez](https://convez.dev) · Licença MIT
