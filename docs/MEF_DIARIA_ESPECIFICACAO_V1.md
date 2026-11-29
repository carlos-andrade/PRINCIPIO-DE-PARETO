# MEF Diária V1 — Especificação técnica

| Campo | Valor |
|---|---|
| ID | PP-NTSL-IND-005 |
| Fonte | NTSL/INDICADORES/MEF_DIARIA_V1.ntsl |
| Versão | 1.0.0 |
| Plataforma-alvo | Profit One / NTSL 4.4 |
| Mercados | WINFUT e WDOFUT, em instâncias independentes |
| Modelo | Média móvel ponderada naturalmente por contratos |
| Preço representativo | OHLC4 |
| Período inicial | 20 candles |
| Reset | Pregão identificado por Date + horário configurado |
| Estado | Fonte experimental; compilação e validação pendentes |

## 1. Objetivo

Construir uma média móvel que não represente cada candle exclusivamente pelo fechamento e que atribua maior peso aos candles com maior quantidade de contratos negociados. A janela contém somente candles da data corrente do gráfico, a partir do horário configurado para o início do pregão.

A MEF V1 é uma média móvel de preço representativo OHLC4 ponderada por quantidade de contratos (Quantity). Não é uma VWAP de negócios individuais.

## 2. Parâmetros

| Parâmetro | Padrão | Domínio | Descrição |
|---|---:|---:|---|
| PeriodoMedia | 20 | 2 a 200 | Número exato de candles na janela |
| HoraInicioPregao | 900 | HHMM | Horário de início no timezone da bolsa |

O valor 09:00 é a configuração inicial proposta para os futuros brasileiros. Deve ser confirmado no ativo e template concretos. Sessões noturnas, datas de negociação distintas da data civil e horários especiais não são cobertos pela V1.

## 3. Preço representativo do candle

Para cada candle i:

P_i = (O_i + H_i + L_i + C_i) / 4

OHLC4 utiliza os quatro pontos OHLC com pesos iguais. É um proxy geométrico do candle, não a média dos preços de cada negócio executado dentro dele.

## 4. Ponderação natural por contratos

Seja Q_i = Quantity_i, a quantidade de contratos negociados no candle. Para uma janela de N candles válidos:

MEF_t = soma(P_i * Q_i) / soma(Q_i)

A ponderação é natural: cada candle recebe exatamente o peso observado em Quantity. Não há teto, winsorização, clipping, raiz quadrada ou transformação arbitrária do peso.

Um candle com quantidade maior exerce influência proporcionalmente maior. Se um candle representar uma parcela muito grande do total, poderá dominar a média; isso é uma propriedade intencional desta versão, a ser estudada com dados, não corrigida preventivamente.

## 5. Linha comparativa

O Plot 2 apresenta a média aritmética de OHLC4 na mesma janela:

MA_OHLC4,t = soma(P_i) / N

A comparação entre Plot 1 e Plot 2 permite observar o efeito da ponderação por contratos sem misturar escalas diferentes.

## 6. Regra de pregão e elegibilidade

Um candle entra na janela somente quando:
- Date[i] = Date do candle avaliado; e
- TimeExchange[i] >= HoraInicioPregao.

O indicador reavalia diretamente os últimos N offsets em cada candle. Não depende de soma persistente ou de flag de reset entre candles. Quando a data muda, candles da data anterior deixam de ser elegíveis automaticamente.

A saída só é apresentada quando existem exatamente N candles elegíveis e a soma de Quantity é positiva. Antes disso, os dois plots ficam ocultos.

### Limitação de sessão

A regra pressupõe que a data do candle corresponda à data operacional do pregão e que o início possa ser identificado por horário no mesmo dia. Ela não resolve pregões noturnos que atravessam a meia-noite ou cuja data de negociação atribuída pelo feed não coincide com a data civil. Esses casos exigem uma regra explícita de sessão/calendário numa versão posterior.

## 7. Gráficos atemporais de 60.000 negócios

Em gráficos atemporais, cada candle é formado por uma quantidade de negócios, mas Quantity continua representando contratos negociados. A MEF usa contratos como peso, não o número de negócios que formou o candle.

Um candle pode atravessar o horário de abertura. O NTSL não fraciona o OHLC nem a quantidade desse candle por instante intrabar; a V1 classifica o candle pelo horário e data que a plataforma atribui a ele. O comportamento precisa ser observado no Profit com o template real de 60.000 negócios.

## 8. Distinção em relação à VWAP

A VWAP exata agrega preço de cada negócio ponderado pela quantidade executada. A MEF V1 agrega OHLC4 por candle ponderado por Quantity. Como cada candle é resumido em OHLC4, os preços internos e a distribuição intrabar não são recuperados. Portanto, a MEF não deve ser rotulada como VWAP nem comparada como se fosse matematicamente idêntica.

## 9. Dados, fonte e semântica

Manual NTSL — Documentação Módulo Estratégias, versão 4.4, 03/08/2026, fornecido ao projeto:
- seção 4.2: Open, High, Low, Close, Quantity e Volume; Quantity é definida como contratos negociados por candle e Volume como volume financeiro;
- seção 16.15: Date(), data do candle analisado;
- seção 16.56: TimeExchange(), horário do candle no timezone da bolsa;
- seção 20.155: VWMA(), descrita como média ponderada pelo volume de cada candle. A V1 não usa VWMA porque o peso requerido é explicitamente Quantity.

## 10. Limitações e não objetivos

- Não é preço médio real dos negócios nem VWAP tick a tick.
- Não calcula agressão compradora/vendedora, delta, book, volume-at-price ou participantes.
- Não identifica absorção institucional nem intenção.
- Não usa Volume financeiro como peso.
- Não cria pontuação composta com amplitude ou deslocamento.
- Não gera ordens nem sinais operacionais.
- Não garante resultado financeiro.
- Histórico insuficiente pode produzir janela parcial indisponível; é necessário carregar a sessão desde a abertura.

## 11. Critérios de aceitação

A MEF só poderá ser marcada como validada após:
1. compilar no Profit One / NTSL 4.4;
2. confirmar os parâmetros e os dois plots;
3. reconciliar OHLC4, Quantity, numerador, denominador e resultado em amostras independentes;
4. testar o primeiro candle elegível, o N-ésimo candle e a janela móvel N+1;
5. demonstrar que a mudança de data exclui candles anteriores;
6. testar WINFUT e WDOFUT;
7. testar o gráfico atemporal de 60.000 negócios efetivamente utilizado;
8. documentar o comportamento de candles que cruzem a abertura.

Compilação não equivale a validação matemática, funcional ou operacional.
