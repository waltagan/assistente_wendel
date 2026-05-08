Adicione ou atualize um contato no CRM leve do workspace.

Argumento recebido: $ARGUMENTS

## Interpretar o argumento

O argumento pode ser:
- Nome e empresa: "João Silva da Petrobras"
- Nome com contexto: "Maria da empresa X, cliente, reunião semana que vem"
- Atualização: "atualiza contato João Silva — virou gerente de compras"

## Modo CRIAR contato

1. Coletar as informações (do argumento ou perguntando):
   - Nome completo
   - Empresa e cargo
   - Relação com Wendel (cliente, parceiro, fornecedor, prospect, investidor, etc.)
   - Qual empresa de Wendel está relacionada
   - Contexto livre (o que é importante saber sobre essa pessoa)
   - Próximo passo com esse contato

2. Criar o arquivo `conhecimento/contatos/[nome-sobrenome].md`:

```markdown
# [Nome Completo]

- **Empresa:** 
- **Cargo:** 
- **Relação:** [cliente / parceiro / fornecedor / prospect / outro]
- **Empresa de Wendel:** [nome da empresa]
- **Adicionado em:** [data]
- **Última interação:** [data]

## Contexto
[notas livres sobre a pessoa — o que é importante saber]

## Próximo passo
- [ ] [ação] — [prazo]

## Histórico de interações
- [data] — [o que aconteceu]
```

## Modo ATUALIZAR contato

- Localizar o arquivo em `conhecimento/contatos/`
- Atualizar os campos que mudaram
- Adicionar entrada no `## Histórico de interações` com data e o que mudou

## Regras
- Slug do arquivo: minúsculas, sem acento, espaços substituídos por hífen (ex: `joao-silva.md`)
- Nunca deletar contatos — apenas marcar como `[inativo]` no nome se necessário
- Sempre datar adições e atualizações
