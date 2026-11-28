# PARETO FLOW — Especificação Técnica V1

**Estado:** especificação aprovada; implementação experimental parcial  
**Versão:** 1.0.0  
**Plataforma-alvo:** Profit One / NTSL 4.4  
**Mercados:** WINFUT e WDOFUT  
**Granularidades pretendidas:** temporal e por preço  
**Finalidade:** análise visual e identificação de condições candidatas a investigação operacional

## 1. Objetivo

O Pareto Flow mede como diferentes unidades de observação contribuem para métricas de atividade e resultado de preço. A ferramenta deve revelar concentração observada, sem assumir que a distribuição siga 80/20.

Pergunta central: quais candles ou regiões de preço concentram a atividade negociada e qual parcela do deslocamento de preço está associada a essas unidades?

O indicador não identifica participantes institucionais, não prova absorção e não garante vantagem operacional.

## 2. Decisões aprovadas

- Uma base matemática comum para WINFUT e WDOFUT.
- Execução em cada gráfico/ativo, sem misturar automaticamente os denominadores dos dois mercados.
- Granularidade temporal e por preço como dimensões independentes.
- Visualização e sinalização contextual, sem execução automática de ordens na V1.
- Parâmetros de concentração configuráveis e análise de sensibilidade.
- Nenhum limiar universal 80/20 ou classificação automática de “Pareto” por conveniência.

## 3. Vocabulário operacional

- **Unidade de análise:** candle, no módulo temporal; nível/faixa de preço, no módulo por preço.
- **Atividade:** volume financeiro ou quantidade negociada, sempre identificados separadamente.
- **Deslocamento:** variação absoluta do fechamento entre candles; não equivale a retorno líquido nem a lucro.
- **Concentração:** parcela acumulada da métrica atribuída às unidades ordenadas por contribuição decrescente.
- **Eficiência de deslocamento:** deslocamento absoluto dividido por uma medida de atividade, somente quando as unidades e escalas forem compatíveis.
- **Proxy OHLC:** aproximação derivada dos dados agregados de candle; não é observação direta dos negócios em cada preço.

## 4. Métricas e fórmulas

Para unidades (i=1,ldots,n), com contribuição não negativa (x_i), ordenadas de forma decrescente:

`participacao_i = x_i / soma(x_j)`

`participacao_acumulada(k) = soma(i=1..k, participacao_i)`

Para uma fração de corte configurável (q), a concentração observada é:

`C(q) = soma(das k maiores contribuicoes) / soma(de todas as contribuicoes)`

onde `k = max(1, arredondar(n * q))`.

O valor de `q` é um parâmetro de inspeção, não uma hipótese sobre a distribuição. Relatar sempre o par `(q, C(q))`; não apresentar apenas o percentual acumulado.

Métricas independentes:
1. concentração de volume financeiro;
2. concentração de quantidade negociada;
3. concentração de deslocamento absoluto;
4. posteriormente, concentração por faixa de preço;
5. posteriormente, eficiência de deslocamento por atividade, com normalização e unidade explícitas.

Não somar volume, quantidade, deslocamento, agressão ou volatilidade numa pontuação composta sem especificação, normalização e validação próprias.

## 5. Módulo temporal — V1 experimental

A unidade é cada candle da janela móvel selecionada. O protótipo NTSL calcula separadamente:
- participação acumulada do volume financeiro dos candles de maior contribuição;
- participação acumulada do deslocamento absoluto dos candles de maior contribuição.

O protótipo ordena os valores da janela e calcula a parcela correspondente ao corte configurado. A janela é móvel, não uma sessão completa. A V1 não deve ser interpretada como distribuição intradiária completa nem como perfil de negócios.

### Entradas do protótipo
- `Janela`: número de candles observados.
- `CorteSuperiorPct`: fração percentual de candles que compõe o grupo superior.
- `Volume`: série financeira disponibilizada pelo gráfico.
- `Close`: série de fechamento.

### Saídas
- `Plot`: concentração de volume financeiro, em percentagem.
- `Plot2`: concentração do deslocamento absoluto, em percentagem.

### Limitações
- O corte é configurável e pode alterar a leitura.
- O resultado depende da periodicidade e do tipo de gráfico.
- Barras iniciais, dados ausentes, volume zero e mudanças de sessão exigem validação.
- O volume financeiro agregado do candle não informa em qual preço cada negócio ocorreu.
- Não há identificação de agressor ou de participante no cálculo deste protótipo.

## 6. Módulo por preço — requisito e bloqueio de plataforma

O desenho-alvo agrupa atividade por níveis/faixas de preço e calcula concentração por volume financeiro, quantidade e negócios.

O manual NTSL 4.4 documenta `VolumeAtPrice()` com tipos `vtFinancial`, `vtQuantity` e `vtTrades`, mas informa que a função é exclusiva do Profit Ultra e de modalidades específicas de automação. O mesmo manual alerta que o histórico do Volume Profile não é extenso, limitando backtests.

Consequentemente:
- Não chamar o módulo OHLC de “volume-at-price real”.
- Não declarar a implementação por preço concluída no Profit One sem fonte de dados equivalente.
- Avaliar uma alternativa com dados de negócios/footprint exportáveis e compatibilidade contratual da plataforma.
- Se for usado rateio OHLC, identificá-lo como estimativa/proxy e documentar a regra de alocação; não misturá-lo com dados reais por preço.

## 7. Mercados: WINFUT e WDOFUT

O mesmo código pode ser aplicado separadamente aos gráficos de WINFUT e WDOFUT, desde que o feed e as séries estejam disponíveis. Os parâmetros devem ser calibrados e avaliados separadamente. Não comparar valores brutos de volume financeiro entre contratos sem considerar multiplicador, liquidez, escala e unidade.

A V1 não exige correlação multiativo nem assume sincronização entre candles. O manual alerta para possíveis diferenças temporais em séries auxiliares e gráficos atemporais.

## 8. Sinalização operacional — não é recomendação de trade

A V1 apenas expõe métricas de concentração. As hipóteses a testar em versões futuras são:
- alta concentração de atividade com baixo deslocamento subsequente: possível absorção/equilíbrio;
- alta concentração de deslocamento: expansão concentrada;
- divergência entre concentração de atividade e deslocamento: perda de eficiência potencial.

Essas situações são hipóteses, não diagnósticos. Exigem validação com dados de agressão, sequência de negócios, contexto de volatilidade e evolução posterior do preço.

Não gerar ordens, setas de compra/venda ou alertas categóricos nesta etapa.

## 9. Critérios de validação

1. Conferir manualmente uma amostra de candles e reproduzir as somas.
2. Verificar denominadores nulos, volume zero, janela incompleta e valores negativos.
3. Testar múltiplas janelas e cortes; reportar sensibilidade.
4. Testar WINFUT e WDOFUT separadamente.
5. Repetir em gráficos temporais e atemporais, identificando diferenças.
6. Comparar replay/backtest e execução em tempo real.
7. Evitar look-ahead: cada leitura deve usar apenas dados disponíveis no instante analisado.
8. Separar desenvolvimento, validação e teste fora da amostra.
9. Incluir custos, slippage e latência apenas quando avaliar utilidade operacional.
10. Conservar resultados negativos e períodos em que a hipótese falhar.

## 10. Critérios de aceitação da V1

- Código-fonte documentado e revisável.
- Compilação confirmada no Profit One/NTSL 4.4.
- Cálculos reconciliados manualmente.
- Testes em WINFUT e WDOFUT.
- Módulo temporal identificado como janela de candles.
- Módulo por preço explicitamente pendente enquanto não houver fonte compatível.
- Nenhuma afirmação de rentabilidade ou de aderência à proporção 80/20 sem evidência.

## 11. Fonte técnica

Manual NTSL — Documentação Módulo Estratégias, versão 4.4, 03/08/2026, fornecido no projeto:
- seção 4.2: séries `Open`, `Close`, `High`, `Low`, `Quantity` e `Volume`;
- seção 4.3: arrays;
- seção 4.4: função `Asset` e limitações de múltiplos ativos;
- seção 20.158: `VolumeAgent()`;
- seção 20.158/20.159 conforme índice do PDF: `VolumeAtPrice()` e limitações de disponibilidade/histórico (confirmar numeração na edição local antes de citação editorial definitiva).

Documento interno de referência; não substitui validação de compilação na instalação do usuário.
