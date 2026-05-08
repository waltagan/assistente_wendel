Acione a skill `gestao-projetos` com o seguinte contexto:

Argumento recebido: $ARGUMENTS

## Interpretar o argumento

- Se o argumento contém o nome de uma empresa: filtrar projetos dessa empresa
- Se o argumento contém o nome de um projeto específico: mostrar o detalhe desse projeto
- Se o argumento é "novo" ou "criar": modo criação de projeto — perguntar empresa, nome e objetivo
- Se nenhum argumento: mostrar status de projetos de todas as empresas (visão consolidada)

## Visão consolidada (sem argumento)

```
**Status de Projetos — [Data]**

[Empresa 1]
  [nome] — [status] — próximo passo: [ação]

[Empresa 2]
  [nome] — [status] — próximo passo: [ação]
```

Seguir as regras de formatação e salvamento da skill `gestao-projetos`.
