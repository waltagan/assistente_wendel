---
name: self-improvement
description: Captures learnings, errors, and corrections to enable continuous improvement. Use when a command fails, the user corrects Claude, a capability is missing, an API fails, or a better approach is discovered.
---

# Skill: Self-Improvement

Captura aprendizados, erros e correções para melhorar continuamente o assistente.

## Quando acionar

1. Um comando ou operação falha inesperadamente
2. Wendel corrige uma resposta ("não, isso está errado", "na verdade...")
3. Wendel pede uma capability que não existe ainda
4. Uma API ou ferramenta externa falha
5. Marcus percebe que seu conhecimento está desatualizado
6. Uma abordagem melhor é descoberta para uma tarefa recorrente

## Como registrar

### Erros (`.learnings/ERRORS.md`)
```
## [YYYY-MM-DD] — [Título do erro]
**Contexto:** o que estava sendo feito
**Erro:** o que aconteceu
**Causa:** por que aconteceu
**Solução:** o que resolveu
**Prevenção:** como evitar no futuro
```

### Learnings (`.learnings/LEARNINGS.md`)
```
## [YYYY-MM-DD] — [Título do aprendizado]
**Contexto:** onde isso surgiu
**Aprendizado:** o que foi descoberto
**Aplicação:** quando/como usar esse conhecimento
```

### Feature requests (`.learnings/FEATURE_REQUESTS.md`)
```
## [YYYY-MM-DD] — [Título da feature]
**Pedido:** o que Wendel pediu
**Contexto:** por que precisa disso
**Prioridade:** alta / média / baixa
**Status:** pendente / em desenvolvimento / implementado
```

## Antes de tarefas complexas
Revisar `.learnings/ERRORS.md` e `.learnings/LEARNINGS.md` para evitar repetir erros conhecidos.
