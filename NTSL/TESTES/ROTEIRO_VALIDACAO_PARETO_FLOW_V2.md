# Roteiro de validação — PARETO FLOW V2

| Campo | Valor |
|---|---|
| Fonte | `NTSL/INDICADORES/PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl` |
| Versão | 2.0.0 |
| Plataforma | Profit One / NTSL 4.4 |
| Mercados | WINFUT e WDOFUT |
| Referência observada | WINFUT 60.000 negócios por candle; configuração WDOFUT identificada por teste |
| Estado | FONTE EXPERIMENTAL; COMPILAÇÃO E RECONCILIAÇÃO PENDENTES |

## 1. Compilação e renderização

- [ ] Compilar sem erros no Profit One.
- [ ] Confirmar Plot 1 (volume financeiro).
- [ ] Confirmar Plot 2 (quantidade de contratos).
- [ ] Confirmar Plot 3 (deslocamento absoluto).
- [ ] Confirmar os três plots em WINFUT.
- [ ] Confirmar os três plots em WDOFUT.
- [ ] Registar versão/build do Profit e evidência visual.

## 2. Reconciliação matemática

| ID | Verificação | Resultado esperado | Estado |
|---|---|---|---|
| V2-T01 | Plot 1 versus Volume | Coincidência com cálculo independente | PENDENTE |
| V2-T02 | Plot 2 versus Quantity | Coincidência com cálculo independente da série nativa | PENDENTE |
| V2-T03 | Plot 3 versus OHLC | Coincidência com soma dos maiores deslocamentos absolutos | PENDENTE |
| V2-T04 | Janela 50 / corte 20% | Selecionar 10 maiores observações por métrica | PENDENTE |
| V2-T05 | Volume constante | Concentração igual à fração selecionada, salvo arredondamento | PENDENTE |
| V2-T06 | Quantity constante | Concentração igual à fração selecionada, salvo arredondamento | PENDENTE |
| V2-T07 | Movimento constante | Concentração igual à fração selecionada, salvo arredondamento | PENDENTE |
| V2-T08 | Soma de uma métrica igual a zero | Plot correspondente permanece em zero | PENDENTE |
| V2-T09 | Janela/corte inválidos | Três plots permanecem em zero | PENDENTE |

## 3. Sensibilidade

Executar e registar as combinações:
- Janelas: 20, 50 e 100.
- Cortes: 10%, 20%, 30% e 50%.
- Mercados: WINFUT e WDOFUT, separadamente.

Não selecionar parâmetros por rentabilidade retrospectiva isolada. Procurar estabilidade, coerência e comportamento em períodos distintos.

## 4. Regra para gráficos de 60.000 negócios

Em gráficos configurados por quantidade fixa de negócios, essa contagem é determinada pelo tipo de candle. Não utilizar `Trades()` como variável de concentração nessa configuração. A dimensão de atividade variável analisada no Plot 2 é `Quantity` (contratos), não número de negócios. A configuração do WINFUT de referência é 60.000; verificar a configuração efetiva do WDOFUT em cada validação.

## 5. Bloqueios conhecidos

- As planilhas históricas incluem OHLC e volume financeiro, mas não uma série histórica independente de Quantity.
- A coluna 67 das planilhas é a média móvel de 20 observações do volume financeiro, não contratos negociados.
- A reconciliação do Plot 2 deverá usar a série nativa Quantity do Profit; não inferir Quantity por divisão ou multiplicação do volume financeiro.
- A V2 não calcula Volume-at-Price, agressão ou absorção institucional.

## 6. Critério de aprovação

A V2 só poderá ser marcada como validada após compilação, três plots confirmados, reconciliação matemática independente e testes separados em WINFUT e WDOFUT. A aprovação de compilação não implica validação funcional nem operacional.
