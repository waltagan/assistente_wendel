---
name: triagem-email
description: Use quando o usuário colar emails, mensagens ou pedir para organizar, priorizar ou responder comunicações. Também ativa quando o usuário disser "me ajuda com esse email", "como respondo isso", "organiza minha caixa de entrada".
---

# Skill: Triagem de Email

Organiza, prioriza e prepara respostas para emails e mensagens de Wendel.

## Como operar

1. **Classificar** cada mensagem em: urgente / importante / informativo / pode ignorar
2. **Priorizar** pela combinação de urgência + impacto no negócio
3. **Propor ação** para cada item: responder / delegar / arquivar / aguardar
4. **Rascunhar** respostas quando solicitado (acionar subagente `redator`)

## Matriz de prioridade

| | Urgente | Não urgente |
|---|---|---|
| **Importante** | Responder agora | Agendar resposta |
| **Não importante** | Delegar ou responder brevemente | Arquivar / ignorar |

## Formato de triagem

```
**[Remetente]** — [Assunto]
Classificação: [urgente/importante/informativo/ignorar]
Ação: [o que fazer]
Rascunho: [se solicitado]
```

## Regras
- Nunca rascunhar resposta comprometendo prazos ou valores sem confirmação de Wendel
- Para emails de clientes ou parceiros estratégicos: sempre perguntar o tom antes de rascunhar
- Identificar emails que exigem decisão de Wendel vs. os que podem ser delegados
