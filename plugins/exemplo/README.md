# Plugin Exemplo — Convez

Plugin de demonstração do marketplace [Convez](https://convez.dev). Serve de **modelo** para você criar o seu próprio plugin de Claude Code.

## O que ele inclui

| Componente | Arquivo | O que faz |
|------------|---------|-----------|
| Manifesto | `.claude-plugin/plugin.json` | Metadados do plugin (nome, autor, licença, keywords) |
| Skill | `skills/exemplo/SKILL.md` | Skill em PT-BR invocável via `/exemplo` ou automaticamente pelo Claude |
| Servidor MCP | `.mcp.json` | Registra o [Context7](https://context7.com) automaticamente na instalação — sem editar `settings.json` na mão |

## Instalação

```bash
claude plugin marketplace add helbertparanhos/convez-marketplace
claude plugin install exemplo@convez
```

Ou, dentro do Claude Code:

```
/plugin marketplace add helbertparanhos/convez-marketplace
/plugin install exemplo@convez
```

## Variáveis de ambiente

| Variável | Obrigatória | Onde obter |
|----------|-------------|------------|
| `CONTEXT7_API_KEY` | Para usar o MCP de demonstração | https://context7.com |

O plugin instala e a skill funciona sem a chave — apenas o servidor MCP Context7 ficará inativo até você configurá-la:

```bash
# Unix/macOS
export CONTEXT7_API_KEY="sua-chave"

# Windows (PowerShell)
$env:CONTEXT7_API_KEY = "sua-chave"
```

Reinicie a sessão do Claude Code depois de configurar.

## Teste rápido

Depois de instalar, rode dentro do Claude Code:

```
/exemplo
```

A skill confirma a instalação, explica a anatomia do plugin e (se a chave estiver configurada) demonstra o MCP buscando documentação de uma biblioteca.

## Use como modelo

1. Copie esta pasta e renomeie (`plugins/meu-plugin/`)
2. Edite `plugin.json` (o campo `name` é o único obrigatório)
3. Escreva sua skill em `skills/<nome>/SKILL.md` (frontmatter `name` + `description`)
4. Se seu plugin embute um MCP, declare-o em `.mcp.json` — use `${MINHA_VAR}` para segredos e `${CLAUDE_PLUGIN_ROOT}` para caminhos dentro do plugin
5. Valide com `claude plugin validate .` na pasta do plugin

Guia completo: https://code.claude.com/docs/en/plugins
