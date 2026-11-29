# Média Móvel Diária — Especificação V1

| Campo | Valor |
|---|---|
| Identificador | MM-DIARIA-001 |
| Fonte | `NTSL/INDICADORES/MM_DIARIA_V1.ntsl` |
| Versão | 1.0.0 |
| Plataforma-alvo | Profit One / NTSL 4.4 |
| Tipo | Indicador |
| Estado | FONTE EXPERIMENTAL; compilação e validação pendentes |
| Modelo | B — SMA de período fixo restrita ao pregão |
| Fonte de preço | `Close` |
| Reset | Abertura configurada do pregão |
| Período padrão | 20 candles |

## 1. Objetivo

Calcular uma média móvel aritmética simples (SMA) de período fixo sem transportar candles do pregão anterior para a janela corrente. A média somente é apresentada depois de acumulados N fechamentos válidos desde a abertura configurada.

## 2. Parâmetros

| Parâmetro | Padrão | Descrição |
|---|---:|---|
| `PeriodoMedia` | 20 | Número de candles na janela móvel |
| `HoraInicioPregao` | 900 | Hora de abertura no timezone da bolsa, no formato HHMM |

O horário 0900 é uma configuração inicial para o uso em mercados futuros brasileiros. Deve ser confirmado para o ativo, sessão e template de gráfico utilizados. Horários especiais e sessões noturnas exigem ajuste explícito.

## 3. Definição matemática

Seja (P_t=Close_t), (N=PeriodoMedia), e (k) a quantidade de candles válidos desde a abertura da sessão atual.

A saída só existe quando (k\geq N):

[
MM_t = \frac{1}{N}\sum_{i=0}^{N-1}P_{t-i}
]

A soma é atualizada incrementalmente. Quando a quantidade de candles excede N, o fechamento que sai da janela é subtraído. O contador e a soma são zerados no início identificado da sessão.

**Regra central:** nenhum candle anterior ao reset da sessão pode integrar a janela da média corrente.

## 4. Regra de reinicialização

O indicador utiliza `TimeExchange()`, documentada no Manual NTSL 4.4 como horário do candle no timezone da bolsa. A flag `AguardandoAbertura` é armada enquanto o horário do candle está abaixo de `HoraInicioPregao`; no primeiro candle avaliado a partir do horário configurado, a soma e o contador são reinicializados.

A flag também é armada na inicialização do histórico carregado. Como fallback para gráficos sem candles pré-abertura, uma mudança em `Date()` com `TimeExchange()` já igual ou superior ao horário configurado também arma o reset. A combinação deve ser validada no Profit em ativos com sessão noturna ou data de negociação distinta da data civil; nesses casos, o horário configurado deve representar a abertura efetiva que se deseja usar.

## 5. Comportamento esperado

- Antes da abertura configurada: sem plot.
- Do primeiro candle da sessão até N−1 candles: sem plot, pois a janela ainda está incompleta.
- No N-ésimo candle: primeiro valor da SMA, igual à média dos N fechamentos da sessão.
- A partir do candle N+1: média móvel dos últimos N fechamentos, todos pertencentes à sessão atual.
- Na abertura da sessão seguinte: reiniciar a janela; não carregar valores do pregão anterior.

## 6. Limitações conhecidas

1. **Gráficos atemporais:** o candle é uma unidade de negócios/volume, não uma unidade temporal fixa. Um candle pode começar antes e terminar depois da hora de abertura. O NTSL avalia o candle como uma unidade; esta V1 não divide o candle nem reconstrói negócios intrabar.
2. **Histórico e data de negociação:** a detecção combina a flag armada antes da abertura com a mudança de `Date()` como fallback. Em ativos com sessão noturna, a data atribuída pela plataforma e o início operacional do pregão podem não coincidir com a data civil; confirmar esse comportamento no gráfico real.
3. **Sessões especiais:** feriados, horários reduzidos, leilões e sessões noturnas podem exigir uma regra de calendário/horário mais específica.
4. O indicador não é uma VWAP, TWAP, preço médio ponderado ou sinal de entrada/saída.

## 7. Referência técnica

Manual NTSL — Documentação Módulo Estratégias, versão 4.4, 03/08/2026:
- seção 16.56: `TimeExchange()`, horário do candle no timezone da bolsa;
- seção 16.55: `Time()`, horário de abertura do candle;
- seção 16.15: `Date()`, data do candle;
- seção 19.17: `NoPlot()`, remoção de um plot;
- seção 25.8: `Media()`, média móvel aritmética. Esta V1 calcula a média explicitamente para restringir a janela à sessão.

## 8. Critério de estado

O fonte permanece experimental até compilar no Profit One, reconciliar os valores com cálculo independente e passar os testes de sessão descritos em `NTSL/TESTES/ROTEIRO_VALIDACAO_MM_DIARIA_V1.md`. Não declarar validação apenas com inspeção estática do código.
