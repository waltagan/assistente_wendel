# Boot — Configuração Inicial do Assistente

Este arquivo é o roteiro de onboarding. Na primeira conversa, execute `/boot` ou peça ao Marcus para inicializar o assistente. Ele vai conduzir cada etapa abaixo.

## O que o boot faz

Marcus vai coletar as informações necessárias e configurar:

1. **Identidade do usuário** — nome, email, perfil profissional
2. **Empresas** — quantas, setor, modelo de negócio, estrutura de pastas
3. **Banco de dados** — Supabase (recomendado) ou SQLite local
4. **WhatsApp** — Evolution API (Railway ou self-hosted)
5. **Google Workspace** — Gmail, Calendar, Drive (via MCP)
6. **GitHub** — conta e token para MCP GitHub
7. **Banco local SQLite** — criar `dados/assistente.sqlite` com schema padrão
8. **Finalizar** — atualizar `CLAUDE.md` e `.claude/rules/contexto-empresas.md`

## Como executar o boot

Abra o Cursor IDE na pasta deste repositório e envie a mensagem:

```
/boot
```

Ou simplesmente diga: "Marcus, inicializa o assistente para mim."

## Pré-requisitos antes do boot

- [ ] Claude Code instalado e autenticado (`claude` no terminal)
- [ ] Cursor IDE com extensão Claude Code ativa
- [ ] Conta GitHub criada e `gh` autenticado (`gh auth login`)
- [ ] Homebrew instalado (Mac) — ou equivalente no seu SO
- [ ] Node.js instalado (`node --version`)
- [ ] Python 3 instalado (`python3 --version`)

## Integrações opcionais (configurar durante o boot)

### Supabase (banco de dados na nuvem)
- Criar projeto em supabase.com
- Copiar `DATABASE_URL` para `.env`
- O Marcus vai criar as tabelas necessárias

### Evolution API (WhatsApp)
- Deploy via Railway (recomendado) ou self-hosted
- Documentação: https://doc.evolution-api.com
- O Marcus vai configurar o webhook e a instância

### Google Workspace MCP
- Configurar OAuth no Google Cloud Console
- Scopes necessários: Gmail, Calendar, Drive, Docs, Sheets
- O Marcus vai guiar o processo

## Estrutura criada após o boot

```
assistente_wendel/
├── CLAUDE.md                    ← atualizado com seu contexto
├── .env                         ← suas credenciais (não commitar!)
├── .claude/
│   ├── settings.json            ← permissões e MCPs configurados
│   └── rules/
│       └── contexto-empresas.md ← suas empresas
├── empresas/
│   └── [sua-empresa]/
│       └── CLAUDE.md
└── dados/
    └── assistente.sqlite        ← banco local inicializado
```

## Prompt do boot (copiado internamente pelo comando /boot)

Marcus vai executar o seguinte roteiro:

1. Perguntar nome completo e email principal
2. Perguntar quantas empresas operas e pedir nome + setor de cada uma
3. Para cada empresa: criar estrutura de pasta e CLAUDE.md
4. Perguntar se já tem Supabase → se sim, pedir DATABASE_URL → se não, guiar criação
5. Perguntar se quer integrar WhatsApp → se sim, pedir URL da Evolution API + API Key
6. Perguntar se quer Google Workspace → se sim, guiar configuração do MCP
7. Perguntar GitHub username → configurar MCP GitHub
8. Criar `dados/assistente.sqlite` com schema padrão
9. Atualizar `CLAUDE.md` e `contexto-empresas.md` com tudo coletado
10. Mostrar checklist final do que foi configurado e o que ainda falta
