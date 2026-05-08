---
name: briefing-diario
description: Gera o briefing estruturado do dia. Use quando o usuário pedir "briefing", "meu dia", "o que tenho hoje", "me prepara para o dia", ou qualquer variação de resumo matinal.
---

# Skill: Briefing Diário

Gera o briefing executivo do dia de Wendel — o que está na agenda, o que precisa de decisão, o que está em risco.

## Fontes de dados (usar as que estiverem disponíveis)

1. **Google Calendar** — eventos do dia (via MCP Google Workspace, se configurado)
2. **Gmail** — emails não lidos ou urgentes (via MCP Google Workspace, se configurado)
3. **Tarefas pendentes** — `dados/assistente.sqlite` tabela `tarefas` com prazo para hoje ou vencidas
4. **Projetos ativos** — `dados/assistente.sqlite` tabela `projetos` com status 'ativo'
5. **Briefing anterior** — `rotinas/briefings/` para continuidade

## Formato de entrega

```
### Briefing — [DIA DA SEMANA], [DD/MM/YYYY]

**Agenda do dia**
- [HH:MM] [evento/reunião] — [com quem / onde]
- (sem eventos registrados)

**Radar de emails**
- [assunto] — [remetente] — [ação necessária]
- (sem emails urgentes)

**Tarefas para hoje**
- [ ] [tarefa] — [empresa] — [prazo]

**Projetos em movimento**
- [empresa] [projeto] — [status] — [próximo passo]

**Decisões pendentes**
- [item que precisa de decisão de Wendel]

**Alertas**
- [qualquer coisa em risco, atrasada ou que merece atenção]
```

## Comportamento

- Se Google Calendar não estiver configurado: omitir seção Agenda ou pedir para Wendel informar reuniões do dia
- Se Gmail não estiver configurado: omitir seção Radar de emails
- Salvar o briefing em `rotinas/briefings/YYYY-MM-DD.md`
- Registrar na tabela `rotinas_log`: rotina='briefing-diario', status='ok', resumo=[data]
