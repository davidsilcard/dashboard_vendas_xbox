# exercicio_v2.xlsx

## Visao geral

`exercicio_v2.xlsx` e a versao mais atual da planilha de dashboard do projeto.

Ela foi montada a partir da base do `exercicio.xlsx`, alinhada com o modelo do `objetivo.xlsx`, e recebeu uma segunda camada de melhorias para uso mais pratico no Excel.

## Arquivos da pasta

- `exercicio_v2.xlsx`: versao final com dashboard V2
- `exercicio.xlsx`: versao otimizada antes da camada V2
- `objetivo.xlsx`: arquivo de referencia visual e funcional
- `exercicio.pre_melhorias.xlsx`: copia da versao antes das melhorias de automacao
- `exercicio.backup.xlsx`: backup da base original
- `exercicio.namespace_backup.xlsx`: backup tecnico antes da correcao de namespaces
- `exercicio_v2.corrupt_backup.xlsx`: backup da tentativa anterior da V2 que apresentou corrupcao no Excel

## Estrutura da planilha

O arquivo `exercicio_v2.xlsx` possui 4 abas:

- `A̳ssets` (oculta): paleta de cores, logos e icones usados no layout
- `B̳ases` (oculta): tabela principal com os dados de assinaturas
- `C̳álculos` (oculta): area de apoio com tabelas dinamicas, formulas e metricas da V2
- `D̳ashboard` (visivel): painel principal para consulta

## Melhorias aplicadas

### Automacao da base

- `Subscription Price` calculado por formula a partir do plano
- `EA Play Season Pass Price` calculado por formula a partir da flag `Yes/No`
- `Minecraft Season Pass Price` calculado por formula a partir da flag `Yes/No`
- `Total Value` calculado automaticamente
- validacoes de lista adicionadas nas colunas de entrada principais
- refresh e recalculo configurados para ocorrer ao abrir o arquivo

### Dashboard V2

- bloco novo de resumo executivo no dashboard
- 6 KPIs:
  - total revenue
  - annual revenue
  - average ticket
  - renewal rate
  - EA attach rate
  - Minecraft attach rate
- 2 quadros de resumo:
  - revenue by plan
  - revenue by subscription type
- atualizacao visual do texto de versao no dashboard

## Como usar

1. Abra `exercicio_v2.xlsx` no Excel.
2. Aguarde o refresh automatico interno.
3. Confira a aba `D̳ashboard`.
4. Se fizer alteracoes na base, salve o arquivo apos o Excel recalcular os dados.

## Observacoes

- As abas tecnicas estao ocultas para manter o foco no dashboard.
- A versao V2 foi ajustada para evitar o erro de corrupcao causado por namespaces faltando no pacote Open XML.
- Se quiser evoluir para uma V3, os proximos passos mais naturais sao:
  - comparativos mensais
  - indicadores de churn/retencao
  - layout mais forte para apresentacao executiva
