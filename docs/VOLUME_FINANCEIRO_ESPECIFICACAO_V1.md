# Indicador de Volume Financeiro — Especificação V1

**Versão:** 1.0.0  
**Estado:** fonte publicado; compilação e validação pendentes  
**Plataforma:** Profit One / NTSL 4.4  
**Mercados:** WINFUT e WDOFUT, analisados separadamente

## 1. Objetivo

Exibir o volume financeiro nativo de cada candle e uma média aritmética móvel como referência contextual. A V1 é deliberadamente simples: medir atividade financeira sem inferir direção ou intenção dos participantes.

## 2. Fonte de dados e semântica

O Manual NTSL 4.4, seção 4.2, define:
- `Volume`: volume financeiro do candle;
- `Quantity`: quantidade de contratos negociados.

A implementação usa exclusivamente `Volume`. Não calcula volume financeiro por `Close * Quantity`, pois isso substituiria a série financeira fornecida pela plataforma por uma aproximação inadequada.

## 3. Fórmulas

Volume financeiro do candle (t):

`VF_t = Volume_t`

Média aritmética móvel de período (N):

`MédiaVF_t = (1/N) × soma(VF_{t-i}), i=0..N-1`

O período padrão é 20 candles e pode ser alterado pelo parâmetro `PeriodoMedia`.

## 4. Saídas visuais

| Plot | Conteúdo | Tipo |
|---|---|---|
| Plot 1 | Volume financeiro por candle | Histograma |
| Plot 2 | Média móvel aritmética do volume financeiro | Linha |

Cores do Plot 1:
- Verde: volume atual maior ou igual à média;
- Vermelho: volume atual inferior à média.

A cor é apenas uma comparação de magnitude. Não representa compra, venda ou agressão.

## 5. Regras de utilização

- Aplicar separadamente nos gráficos de WINFUT e WDOFUT.
- Interpretar valores em função do ativo, feed, período e tipo de gráfico.
- Em gráficos atemporais, a unidade é o candle definido pelo próprio gráfico.
- Não comparar diretamente valores absolutos de ativos/contratos diferentes sem harmonizar unidade e contexto.

## 6. Limitações

A V1 não:
- separa agressão compradora e vendedora;
- identifica absorção;
- identifica participantes institucionais;
- distribui negócios por nível de preço;
- usa book de ofertas ou cumulative delta;
- emite sinais operacionais ou ordens.

Volume elevado com pouco deslocamento de preço pode ser uma hipótese de investigação de absorção/equilíbrio, mas não é conclusão produzida por este indicador. Para essa análise, será necessário cruzar volume financeiro com deslocamento, delta e sequência de negócios.

## 7. Critérios de validação

A validação exige compilação no Profit One, comparação da série Plot 1 com `Volume`, reconciliação independente da média, teste das cores e execução separada em WINFUT e WDOFUT. O roteiro está em `NTSL/TESTES/ROTEIRO_VALIDACAO_VOLUME_FINANCEIRO_V1.md`.

## 8. Referência técnica

Manual NTSL — Documentação Módulo Estratégias, versão 4.4, 03/08/2026:
- seção 4.2: semântica das séries `Volume` e `Quantity`;
- seção 19.19: funções Plot;
- seção 19.26: SetPlotColor;
- seção 19.28: SetPlotType (0 = linha; 1 = histograma);
- seção 25.8: Media (média móvel aritmética).
