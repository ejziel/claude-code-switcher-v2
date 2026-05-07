# Claude Code Switcher

Alternador visual de provedores para o [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — a CLI oficial da Anthropic.

## O que faz

O Claude Code usa a API da Anthropic por padrão. Mas existem provedores compatíveis (como o [GLM da Zhipu AI](https://z.ai)) que oferecem modelos alternativos pela mesma interface, geralmente com custo menor ou até gratuitos.

O problema é que trocar de provedor exige editar variáveis de ambiente manualmente — chaves de API, URLs, nomes de modelos. Isso é chato e propenso a erro.

O **Claude Code Switcher** resolve isso com uma interface gráfica simples:

- **Crie perfis** com API Key, Base URL e modelos de cada provedor
- **Ative com um clique** — as variáveis de ambiente são configuradas automaticamente
- **Abra um novo terminal** e o Claude Code já usa o perfil escolhido

O que ele configura ao ativar um perfil:

| Variável | Para que serve |
|----------|---------------|
| `ANTHROPIC_AUTH_TOKEN` | Sua chave de API |
| `ANTHROPIC_BASE_URL` | URL do provedor |
| `CLAUDE_MODEL` | Modelo padrão |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Modelo quando pede "Opus" |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Modelo quando pede "Sonnet" |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Modelo quando pede "Haiku" |

Também sincroniza automaticamente com `~/.claude/settings.json`.

## Perfis inclusos

| Perfil | Descrição |
|--------|-----------|
| **Anthropic (oficial)** | Usa suas credenciais padrão do Claude Code, sem configuração extra |
| **GLM (z.ai)** | Modelos GLM da Zhipu AI via API compatível com Anthropic |

Você pode adicionar até 1 perfil personalizado (total de 3).

## Como usar

1. Abra o app
2. Clique em **✎ Editar** no perfil GLM e insira sua API Key
3. Selecione o perfil e clique em **Ativar perfil selecionado**
4. Abra um **novo terminal** — o Claude Code já vai usar o perfil ativo

## Binários

Executáveis standalone em não precisam de Python instalado.

| Arquivo | Plataforma | Tamanho |
|---------|-----------|---------|
| `ClaudeCodeSwitcher.exe` | Windows | ~9 MB |
| `ClaudeCodeSwitcher` | Linux | ~9 MB |

### Windows

Clique duas vezes em `dist\ClaudeCodeSwitcher.exe`.

### Linux

```bash
chmod +x dist/ClaudeCodeSwitcher
./dist/ClaudeCodeSwitcher
```

## Integração com shell

Na primeira execução o app configura automaticamente seu shell para carregar o perfil ativo em todo novo terminal:

- `~/.bashrc` e `~/.zshrc` (Linux/macOS)
- Perfil do PowerShell (Windows)

## Requisitos

- **Binário**: nenhum (standalone)

