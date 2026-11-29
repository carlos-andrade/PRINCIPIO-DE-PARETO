# Roteiro de validação — MM Diária NTSL V1

| Campo | Valor |
|---|---|
| Fonte | `NTSL/INDICADORES/MM_DIARIA_V1.ntsl` |
| Versão | 1.0.0 |
| Plataforma-alvo | Profit One / NTSL 4.4 |
| Estado | FONTE EXPERIMENTAL; COMPILAÇÃO PENDENTE |
| Modelo | SMA fixa, janela limitada ao pregão |
| Preço | Close |
| Período padrão | 20 |
| Abertura padrão | 09:00, timezone da bolsa |

## 1. Gate de compilação

- [ ] Importar o fonte no Editor de Estratégias do Profit.
- [ ] Compilar sem erros no Profit One / NTSL 4.4.
- [ ] Confirmar a existência de apenas uma linha (Plot 1).
- [ ] Confirmar que não há plot antes da janela de N candles.
- [ ] Registar build exata do Profit, ativo, template, período e evidência visual.

## 2. Casos funcionais

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| MM-T01 | Período N=3; fechamentos 10, 11, 12 após abertura | Primeiro plot no terceiro candle: 11. | PENDENTE |
| MM-T02 | Quarto fechamento = 13, N=3 | SMA = (11+12+13)/3 = 12; fechamento 10 sai da janela. | PENDENTE |
| MM-T03 | Reinício de sessão com novos fechamentos 20, 21, 22 | Primeiro plot da nova sessão = 21; nenhum valor anterior participa. | PENDENTE |
| MM-T04 | Apenas N−1 candles desde a abertura | Nenhuma linha válida. | PENDENTE |
| MM-T05 | Alterar N de 20 para 5 | A janela usa exatamente os cinco últimos fechamentos da sessão. | PENDENTE |
| MM-T06 | Candle antes de 09:00 | Não entra na soma nem na contagem. | PENDENTE |
| MM-T07 | Primeiro candle após 09:00 | Estado da janela inicia em zero e o candle entra como primeiro fechamento. | PENDENTE |
| MM-T08 | Histórico com vários pregões | Cada pregão reinicia sem herdar fechamentos anteriores. | PENDENTE |
| MM-T09 | Gráfico atemporal com candle atravessando 09:00 | Documentar o horário de abertura do candle e o atraso/limite intrabar; não presumir divisão do candle. | PENDENTE |
| MM-T10 | Sessão com horário especial ou noturno | Ajustar `HoraInicioPregao` e verificar se a sequência de candles arma o reset corretamente. | PENDENTE |

## 3. Reconciliação matemática independente

Para cada amostra, exportar os fechamentos e calcular externamente a média dos últimos N candles a partir do reset. Comparar candle a candle com o Plot 1.

Tolerância: diferença máxima de um tick de preço, justificada por arredondamento/formatação da plataforma. Divergências maiores devem ser investigadas antes da aprovação.

## 4. Matriz de validação

- [ ] WINFUT — gráfico temporal.
- [ ] WINFUT — gráfico atemporal de 60.000 negócios por candle, se este for o template de operação.
- [ ] WDOFUT — gráfico temporal.
- [ ] WDOFUT — gráfico atemporal utilizado pelo operador.
- [ ] Confirmar o horário de abertura correto para cada ativo/template.
- [ ] Repetir em pelo menos três pregões completos, incluindo um dia com mudança de sessão/horário, quando disponível.

## 5. Critérios de aprovação

O indicador só poderá passar para `VALIDADO_NO_PROFIT` depois de:
1. compilar sem erros na versão declarada;
2. produzir a média independente correta em todos os casos determinísticos;
3. demonstrar o reset em múltiplos pregões;
4. demonstrar que a janela não incorpora candles anteriores;
5. validar o comportamento no gráfico atemporal efetivamente utilizado;
6. guardar evidências e registar limitações observadas.

Compilação isolada não equivale a validação matemática, funcional ou operacional.

## 6. Registo de execução

| Campo | Preencher |
|---|---|
| Data/hora do teste | PENDENTE |
| Profit build | PENDENTE |
| Ativo | PENDENTE |
| Tipo de gráfico / template | PENDENTE |
| Período N | PENDENTE |
| HoraInicioPregao | PENDENTE |
| Resultado da compilação | PENDENTE |
| Evidências | PENDENTE |
| Responsável / observações | PENDENTE |
