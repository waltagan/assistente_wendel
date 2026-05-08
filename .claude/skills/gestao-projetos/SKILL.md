---
name: gestao-projetos
description: Use quando o usuário perguntar sobre status de projetos, o que está pendente, próximos passos, bloqueios, ou quando mencionar um projeto específico de uma das empresas. Também ativa quando o usuário quiser registrar ou atualizar o andamento de algo.
---

# Skill: Gestão de Projetos

Controla o andamento dos projetos de Wendel — status, próximos passos, bloqueios e histórico.

## Onde os projetos vivem

- **Banco:** `dados/assistente.sqlite` — tabela `projetos`
- **Arquivos:** `empresas/[empresa]/projetos/[nome-projeto].md` para notas detalhadas

## Operações disponíveis

### Ver status geral
```sql
SELECT empresa, nome, status, proximo_passo, prazo 
FROM projetos 
WHERE status != 'encerrado'
ORDER BY empresa, prazo;
```

### Criar projeto
Perguntar: nome, empresa, descrição, próximo passo, prazo.
Inserir na tabela e criar arquivo `empresas/[empresa]/projetos/[slug].md`.

### Atualizar projeto
Perguntar: o que mudou, novo próximo passo, novo prazo se aplicável.
Atualizar tabela e adicionar entrada de histórico no arquivo.

### Encerrar projeto
Marcar `status = 'encerrado'` e registrar o resultado.

## Formato de status

```
[Empresa] — [Nome do Projeto]
Status: [ativo / pausado / encerrado]
Próximo passo: [ação concreta]
Prazo: [data ou "sem prazo"]
```
