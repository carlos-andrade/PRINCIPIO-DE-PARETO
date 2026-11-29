# Roteiro de validação — MEF Diária V1

| Campo | Valor |
|---|---|
| Fonte | NTSL/INDICADORES/MEF_DIARIA_V1.ntsl |
| Especificação | docs/MEF_DIARIA_ESPECIFICACAO_V1.md |
| Plataforma | Profit One / NTSL 4.4 |
| Período padrão | 20 candles |
| Preço | OHLC4 |
| Peso | Quantity, natural |
| Reset | Date + TimeExchange >= 09:00 |
| Estado | PENDENTE DE EXECUÇÃO NO PROFIT |

## 1. Gate de compilação

- [ ] Importar o fonte no Editor de Estratégias.
- [ ] Compilar sem erros no Profit One / NTSL 4.4.
- [ ] Confirmar Plot 1 (MEF) e Plot 2 (média aritmética OHLC4).
- [ ] Confirmar que ambos permanecem ocultos antes de completar N candles elegíveis.
- [ ] Registar build, ativo, tipo de gráfico, horário configurado e evidência visual.

## 2. Casos determinísticos

Usar PeriodoMedia=2 e HoraInicioPregao compatível com os dados do teste.

| Candle | OHLC | Quantity | OHLC4 |
|---:|---|---:|---:|
| 1 | O=100, H=104, L=98, C=102 | 10 | 101 |
| 2 | O=102, H=108, L=100, C=106 | 30 | 104 |
| 3 | O=106, H=110, L=104, C=108 | 20 | 107 |

Resultados esperados:
- Após candle 1: sem plot (janela incompleta).
- Após candle 2: MEF = (101×10 + 104×30) / 40 = **103,25**; Plot 2 = (101+104)/2 = **102,50**.
- Após candle 3: janela candles 2+3; MEF = (104×30 + 107×20) / 50 = **105,20**; Plot 2 = (104+107)/2 = **105,50**.

## 3. Casos de sessão

| ID | Cenário | Resultado esperado | Estado |
|---|---|---|---|
| T04 | Candle com horário anterior a 09:00 | Não entra na janela. | PENDENTE |
| T05 | Primeiro candle elegível após 09:00 | Entra como primeira observação; ainda sem plot. | PENDENTE |
| T06 | N−1 candles elegíveis | Sem plot. | PENDENTE |
| T07 | N candles elegíveis | Primeiro valor válido nos dois plots. | PENDENTE |
| T08 | N+1 candles elegíveis | Exclui o mais antigo e inclui o atual. | PENDENTE |
| T09 | Mudança de Date | Candles da data anterior não entram na nova janela. | PENDENTE |
| T10 | Quantity total igual a zero | Sem divisão por zero; plots ocultos. | PENDENTE |
| T11 | Período abaixo de 2 ou acima de 200 | Plots ocultos; sem cálculo. | PENDENTE |
| T12 | Quantidade extrema em um candle | Peso proporcional natural, sem cap ou clipping. | PENDENTE |

## 4. Matriz por mercado e gráfico

- [ ] WINFUT — gráfico temporal.
- [ ] WINFUT — gráfico atemporal de 60.000 negócios por candle.
- [ ] WDOFUT — gráfico temporal.
- [ ] WDOFUT — gráfico atemporal utilizado na operação.
- [ ] Confirmar Quantity em ambos os ativos.
- [ ] Confirmar horário de abertura e data atribuída pelo feed.
- [ ] Repetir em pelo menos três pregões completos.

## 5. Reconciliação independente

Para cada candle da amostra, exportar OHLC e Quantity. Calcular fora do Profit:
1. OHLC4 por candle;
2. OHLC4 × Quantity;
3. soma dos produtos na janela;
4. soma de Quantity na janela;
5. quociente da MEF;
6. média aritmética de OHLC4.

Tolerância: no máximo um tick de preço, considerando a precisão exibida pela plataforma. Diferenças maiores bloqueiam a aprovação.

## 6. Riscos específicos

- Verificar se Date representa a data operacional adequada para o pregão do ativo.
- Verificar candles atemporais que cruzem 09:00: não presumir fracionamento intrabar.
- Confirmar que o histórico carregado inclui candles desde a abertura; ausência de histórico não pode ser confundida com início real da sessão.
- Sessões noturnas ou calendário especial não estão cobertos pela regra V1.

## 7. Registo da execução

| Campo | Valor |
|---|---|
| Data/hora | PENDENTE |
| Build Profit | PENDENTE |
| Ativo | PENDENTE |
| Gráfico/template | PENDENTE |
| Período | 20 |
| Hora de abertura | 09:00 (confirmar) |
| Resultado compilação | PENDENTE |
| Resultado testes | PENDENTE |
| Evidências | PENDENTE |
