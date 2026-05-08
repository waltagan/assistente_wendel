Crie ou atualize a estrutura de uma empresa no workspace.

Argumento recebido: $ARGUMENTS

## Modo CRIAR (quando a empresa não existe ainda)

1. Pedir as seguintes informações se não estiverem no argumento:
   - Nome da empresa
   - Setor / o que faz
   - Modelo de negócio (clientes, receita)
   - Estágio atual
   - Prioridade principal agora

2. Criar a estrutura de pastas:
```
empresas/[slug-da-empresa]/
├── CLAUDE.md
├── projetos/
├── financeiro/
├── equipe/
└── clientes/
```

3. Gerar o `CLAUDE.md` da empresa com as seções:
   - O que é
   - Modelo de negócio
   - Contexto estratégico
   - Estrutura de pastas
   - Como o assistente deve ajudar nessa empresa

4. Atualizar `.claude/rules/contexto-empresas.md` adicionando a nova empresa

## Modo ATUALIZAR (quando a empresa já existe)

Se o argumento indica atualização (ex: "atualiza [Empresa]", "adiciona contexto"):
- Identificar qual empresa
- Perguntar o que mudou
- Atualizar o `CLAUDE.md` da empresa e o `contexto-empresas.md`
