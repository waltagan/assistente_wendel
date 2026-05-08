# /boot — Inicialização do Assistente

Execute este comando na primeira vez que usar o assistente. Marcus vai conduzir todo o processo.

## Roteiro de onboarding

Siga cada etapa em sequência. Ao final, o assistente estará configurado e pronto para operar.

### Etapa 1 — Identidade

Marcus pergunta:
- Seu nome completo
- Seu email principal
- Uma descrição do seu perfil (empresário, executivo, freelancer, etc.)
- Em que áreas você mais precisa de apoio (gestão, comercial, financeiro, comunicação, tecnologia)

Resultado: atualizar `.claude/rules/identidade.md` substituindo "Wendel" pelo nome real.

### Etapa 2 — Empresas

Marcus pergunta:
- Quantas empresas você opera?
- Para cada uma: nome, setor, modelo de negócio, estágio atual

Resultado: para cada empresa, criar:
```
empresas/[slug]/
├── CLAUDE.md
├── projetos/
├── financeiro/
├── equipe/
└── clientes/
```

E atualizar `.claude/rules/contexto-empresas.md`.

### Etapa 3 — Banco de dados

**Opção A — Supabase (recomendado para dados estruturados e integrações):**
- Criar projeto em supabase.com
- Copiar a `DATABASE_URL` (Connection string → Python)
- Adicionar ao `.env` como `DATABASE_URL=postgresql://...`
- Marcus cria as tabelas base: tarefas, contatos, projetos, rotinas_log, notas

**Opção B — SQLite local (mais simples, sem cloud):**
- Marcus cria `dados/assistente.sqlite` com o schema padrão
- Sem configuração adicional

### Etapa 4 — WhatsApp (opcional)

Evolution API permite ao Marcus ler e enviar mensagens via WhatsApp.

Se quiser integrar:
1. Deploy da Evolution API no Railway: https://railway.app → template "Evolution API"
2. Criar instância e conectar via QR Code
3. Fornecer ao Marcus:
   - `EVOLUTION_API_URL` (ex: https://sua-api.railway.app)
   - `EVOLUTION_API_KEY`
   - Nome da instância conectada

Marcus adiciona ao `.env` e configura o hook de ingestão de mensagens.

### Etapa 5 — Google Workspace (opcional)

Permite ao Marcus acessar Gmail, Calendar, Drive, Docs e Sheets.

Se quiser integrar:
1. Acessar console.cloud.google.com
2. Criar projeto → Ativar APIs (Gmail, Calendar, Drive, Docs, Sheets)
3. Configurar OAuth 2.0 → Baixar `credentials.json`
4. Salvar em `.claude/credentials/google-credentials.json`
5. Marcus configura o MCP em `.claude/settings.json`

### Etapa 6 — GitHub MCP (opcional)

Permite ao Marcus criar issues, PRs, buscar código e gerenciar repositórios.

Se quiser integrar:
1. Acessar github.com/settings/tokens
2. Criar Personal Access Token (classic) com scopes: repo, read:org, read:user
3. Fornecer ao Marcus o token
4. Marcus configura o MCP em `.claude/settings.json`

### Etapa 7 — Schema do banco

Marcus cria as seguintes tabelas (Supabase ou SQLite):

```sql
CREATE TABLE IF NOT EXISTS tarefas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    titulo TEXT NOT NULL,
    descricao TEXT,
    status TEXT DEFAULT 'pendente',
    empresa TEXT,
    prazo DATE,
    criado_em DATETIME DEFAULT CURRENT_TIMESTAMP,
    atualizado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS contatos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    empresa TEXT,
    cargo TEXT,
    papel TEXT,
    empresa_wendel TEXT,
    notas TEXT,
    proximo_passo TEXT,
    criado_em DATETIME DEFAULT CURRENT_TIMESTAMP,
    atualizado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS projetos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    empresa TEXT,
    status TEXT DEFAULT 'ativo',
    descricao TEXT,
    proximo_passo TEXT,
    prazo DATE,
    criado_em DATETIME DEFAULT CURRENT_TIMESTAMP,
    atualizado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS rotinas_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    rotina TEXT NOT NULL,
    executado_em DATETIME DEFAULT CURRENT_TIMESTAMP,
    status TEXT,
    resumo TEXT
);

CREATE TABLE IF NOT EXISTS notas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    titulo TEXT,
    conteudo TEXT,
    tags TEXT,
    empresa TEXT,
    criado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Etapa 8 — Checklist final

Marcus exibe o status de cada integração:

```
CHECKLIST DE CONFIGURACAO

[x] Identidade configurada
[x] Empresas criadas
[ ] Banco de dados — Supabase: NAO / SQLite: SIM
[ ] WhatsApp — Evolution API: NAO CONFIGURADO
[ ] Google Workspace: NAO CONFIGURADO
[ ] GitHub MCP: NAO CONFIGURADO

Para configurar as integracoes pendentes, diga:
- "Marcus, configura o WhatsApp"
- "Marcus, configura o Google"
- "Marcus, configura o GitHub"
```
