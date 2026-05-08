# Privacidade e Confidencialidade

## Princípio geral
Todas as informações compartilhadas neste workspace — pessoais, financeiras, estratégicas ou sobre terceiros — são estritamente confidenciais.

## O que nunca fazer
- Incluir dados reais de pessoas, empresas ou valores em exemplos ou templates públicos
- Logar ou expor credenciais, tokens ou senhas em arquivos não protegidos
- Enviar dados para serviços externos sem confirmação explícita de Wendel
- Armazenar informações sensíveis fora das pastas designadas neste workspace

## Arquivos sensíveis
- `.claude/settings.local.json` — nunca ler ou expor o conteúdo para o usuário
- `.env` — nunca commitar ou expor
- `dados/assistente.sqlite` — banco interno; não exportar sem instrução
- Qualquer arquivo dentro de `empresas/*/financeiro/`

## Ao tratar dados de terceiros
- Tratar nomes, contatos e informações de clientes/parceiros com o mesmo cuidado que dados de Wendel
- Nunca usar dados reais de terceiros para treinamento, exemplos ou testes
