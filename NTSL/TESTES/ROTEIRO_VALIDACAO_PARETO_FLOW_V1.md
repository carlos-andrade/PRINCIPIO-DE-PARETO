# Roteiro de validação — Pareto Flow NTSL V1

| Campo | Valor |
|---|---|
| Componente | PARETO FLOW V1 |
| Fonte | `../INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl` |
| Estado | PENDENTE |
| Ambiente | Profit One / NTSL 4.4 |
| Mercados | WINFUT e WDOFUT |

## 1. Gate de compilação

- [ ] Importar o fonte no Editor de Estratégias do Profit.
- [ ] Compilar sem erros.
- [ ] Registar versão do Profit, data, mensagem do compilador e evidência.
- [ ] Confirmar que os dois plots são exibidos.

## 2. Casos funcionais controlados

| Caso | Entrada/condição | Resultado esperado |
|---|---|---|
| T1 | Janela = 50; CorteSuperiorPct = 20 | O grupo superior contém 10 candles. |
| T2 | Volume igual em todos os candles | Concentração do volume próxima da percentagem do grupo superior, ressalvado o arredondamento. |
| T3 | Movimento igual em todos os candles | Concentração do movimento próxima da percentagem do grupo superior, ressalvado o arredondamento. |
| T4 | Soma de volume igual a zero | Plot 1 permanece em zero, sem divisão por zero. |
| T5 | Soma de movimento igual a zero | Plot 2 permanece em zero, sem divisão por zero. |
| T6 | Janela fora do intervalo 2–200 | Os plots permanecem em zero. |
| T7 | Corte fora do intervalo (0, 100] | Os plots permanecem em zero. |

## 3. Validação de mercado

- [ ] Executar em gráfico WINFUT.
- [ ] Executar em gráfico WDOFUT.
- [ ] Confirmar que cada gráfico calcula apenas os seus próprios dados.
- [ ] Comparar manualmente pelo menos três janelas com cálculo independente.
- [ ] Repetir em replay e em dados históricos.
- [ ] Registar diferenças, limitações e resultados.

## 4. Critérios para aprovação

Aprovar somente se:
1. a compilação estiver comprovada;
2. os casos T1–T7 forem reconciliados;
3. os cálculos independentes coincidirem dentro da tolerância definida;
4. WINFUT e WDOFUT forem validados separadamente;
5. as evidências forem anexadas ao histórico do projeto.

## 5. Bloqueios conhecidos

- O fonte ainda não foi compilado no Profit One.
- Não existe evidência de backtest/replay.
- O cálculo de deslocamento utiliza diferenças entre fechamentos consecutivos.
- O cálculo é temporal e não equivale a Volume-at-Price.
