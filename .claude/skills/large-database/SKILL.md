---
name: large-database
description: Use sempre que trabalhar com tabelas grandes (>1M linhas), quando uma query falhar por timeout ou lentidão, ou ao escrever queries para schemas com bigdata. Fornece protocolo de EXPLAIN ANALYZE, padrões seguros de acesso e diagnóstico de performance.
---

# Skill: Large Database

Protocolo para operar com segurança em tabelas grandes (>1M linhas) no Supabase ou PostgreSQL.

## Regra fundamental

**NUNCA** executar uma query em tabela grande sem antes:
1. Verificar se há índice na coluna filtrada
2. Fazer EXPLAIN ANALYZE para estimar o custo
3. Adicionar LIMIT se for exploratório

## Protocolo padrão

### Passo 1 — Entender a tabela
```sql
SELECT COUNT(*) FROM tabela;
SELECT pg_size_pretty(pg_total_relation_size('tabela'));
```

### Passo 2 — EXPLAIN ANALYZE antes de executar
```sql
EXPLAIN ANALYZE
SELECT ... FROM tabela WHERE coluna = 'valor' LIMIT 100;
```
Checar: Seq Scan (ruim em tabelas grandes) vs. Index Scan (bom).

### Passo 3 — Criar índice se necessário
```sql
CREATE INDEX CONCURRENTLY idx_tabela_coluna ON tabela(coluna);
```
`CONCURRENTLY` evita lock na tabela durante criação.

### Passo 4 — Query segura
```sql
SELECT colunas_necessarias  -- nunca SELECT *
FROM tabela
WHERE coluna_indexada = 'valor'
LIMIT 1000;
```

## Padrões proibidos em tabelas grandes
- `SELECT *` sem LIMIT
- `WHERE` em coluna sem índice (causa Seq Scan)
- `ORDER BY coluna_sem_indice` em tabela grande
- JOINs sem índice nas colunas de join
- `LIKE '%texto%'` (não usa índice — usar full-text search)
