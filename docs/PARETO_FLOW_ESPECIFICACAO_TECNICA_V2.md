# PARETO FLOW V2 — Especificação técnica

**Versão:** 2.0.0  
**Estado:** desenho e fonte experimental publicados; compilação e reconciliação no Profit One pendentes  
**Plataforma-alvo:** Profit One / NTSL 4.4  
**Mercados:** WINFUT e WDOFUT, em instâncias independentes  
**Referência observada:** WINFUT 60.000 negócios por candle; as configurações WDOFUT devem ser tratadas conforme o gráfico efetivamente utilizado (há evidência de configurações distintas).

## 1. Objetivo da evolução

A V2 amplia o módulo temporal da V1 de duas para três métricas independentes:
1. concentração de volume financeiro;
2. concentração de quantidade de contratos;
3. concentração de deslocamento absoluto do preço.

A intenção é observar se a atividade financeira, a quantidade de contratos e o deslocamento estão concentrados nos mesmos níveis relativos de contribuição. Os indicadores não serão fundidos numa pontuação única.

## 2. Semântica das séries

Conforme o Manual NTSL 4.4, seção 4.2:
- `Volume`: volume financeiro de cada candle;
- `Quantity`: contratos negociados em cada candle.

A função `Trades()`, seção 20.147, retorna o indicador Negócios. No gráfico WINFUT de referência, o candle é formado por 60.000 negócios. Nesse tipo de gráfico, a contagem de negócios é a regra de formação do candle e tende a ser constante, não sendo um discriminador útil para ordenar candles. A mesma regra vale para qualquer gráfico configurado por quantidade fixa de negócios; a configuração deve ser confirmada separadamente para WDOFUT. Por isso, a V2 não adiciona concentração de `Trades()`; preserva a contagem como característica da unidade de observação.

## 3. Unidade e fórmulas

Para cada candle (i) da janela móvel de (n) candles:

- (VF_i = Volume_i)
- (Q_i = Quantity_i)
- (D_i = |Close_i - Close_{i+1}|)

Para cada série (X) em ({VF,Q,D}), ordenar independentemente os (n) valores em ordem decrescente. Com corte (q) e (k = max(1, Round(nq/100))):

[
C_X(q) = 100 	imes rac{sum_{i=1}^{k} X_{(i)}}{sum_{i=1}^{n} X_i}
]

onde (X_{(i)}) é a i-ésima maior contribuição da métrica correspondente.

O parâmetro de corte não pressupõe que 20% das observações expliquem 80% do total. Relatar sempre o par corte/concentração.

## 4. Entradas e saídas

Entradas:
- `Janela`: 2 a 200 candles; padrão 50.
- `CorteSuperiorPct`: maior que 0 e até 100; padrão 20.

| Plot | Métrica | Série NTSL |
|---|---|---|
| Plot 1 | Concentração de volume financeiro | `Volume` |
| Plot 2 | Concentração de contratos negociados | `Quantity` |
| Plot 3 | Concentração de deslocamento absoluto | `Abs(Close[0] - Close[1])` e offsets anteriores |

Cada métrica é ordenada separadamente. Os candles que compõem o grupo superior de volume não precisam ser os mesmos que compõem o grupo superior de quantidade ou deslocamento.

## 5. O que a V2 permite investigar

- Se poucos candles concentram parcela desproporcional do volume financeiro.
- Se poucos candles concentram parcela desproporcional dos contratos.
- Se poucos candles concentram parcela desproporcional do deslocamento.
- Se a concentração relativa de atividade e deslocamento diverge ao longo da janela.

Divergência é uma observação estatística, não prova de absorção, intenção institucional, direção futura ou oportunidade de trade.

## 6. O que a V2 não faz

- Não calcula Volume-at-Price nem distribui contratos por nível de preço.
- Não identifica agressor comprador/vendedor, book, participantes ou ordens individuais.
- Não interpreta `Trades()` como variável discriminante quando o gráfico fixa 60.000 negócios por candle.
- Não soma volume financeiro, quantidade e deslocamento numa pontuação composta.
- Não emite compra/venda, não executa ordens e não promete rentabilidade.

## 7. Dados históricos e reconciliação

As planilhas fornecidas têm OHLC e volume financeiro, mas não apresentam uma coluna histórica independente de quantidade de contratos por candle. A auditoria das duas planilhas confirmou:
- coluna 66 e coluna 68: valores idênticos em todas as linhas; a coluna 68 é a referência oficial definida pelo operador;
- coluna 67: média móvel simples de 20 observações da coluna 68, calculada na ordem temporal da exportação (mais recente para mais antigo); não é `Quantity`;
- não existe coluna histórica independente de `Quantity` nos arquivos recebidos.

Portanto:
- V1 pode ser reconciliada com as planilhas para volume e deslocamento;
- o novo Plot 2 (`Quantity`) exige comparação direta com a série nativa `Quantity` no Profit;
- os prints do resumo do candle confirmam exemplos pontuais de negócios, contratos e volume, mas não substituem uma série histórica completa de Quantity;
- não estimar Quantity a partir de Volume financeiro.

## 8. Critérios de validação

1. Compilar o fonte V2 no Profit One / NTSL 4.4.
2. Confirmar os três plots em WINFUT e WDOFUT.
3. Reconciliar Plot 1 com a coluna 68 / série Volume.
4. Reconciliar Plot 3 com o cálculo independente de deslocamento da planilha.
5. Reconciliar Plot 2 com a série nativa Quantity no Profit, usando os valores do resumo dos candles e os dados disponíveis no gráfico.
6. Testar janelas 20, 50 e 100 e cortes 10%, 20%, 30% e 50%.
7. Testar soma nula, janela inválida e histórico insuficiente.
8. Confirmar que a configuração de 60.000 negócios por candle permanece identificada nos testes.
9. Não marcar como validado até obter evidência real de compilação e reconciliação.

## 9. Referência

Manual NTSL — Documentação Módulo Estratégias, versão 4.4, 03/08/2026:
- seção 4.2: séries `Quantity` e `Volume`;
- seção 4.3: arrays e indexação;
- seção 19.19: Plot, Plot2 e Plot3;
- seção 20.147: função `Trades()`.

