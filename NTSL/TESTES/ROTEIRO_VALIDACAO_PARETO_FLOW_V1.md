# Roteiro de validação — Pareto Flow NTSL V1

| Campo | Valor |
|---|---|
| Componente | PARETO FLOW V1 |
| Fonte | `../INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl` |
| Estado | COMPILAÇÃO CONFIRMADA; VALIDAÇÃO FUNCIONAL PENDENTE |
| Ambiente | Profit One / NTSL 4.4 |
| Mercado evidenciado | WINFUT — gráfico de 60.000 negócios |
| Mercado ainda pendente | WDOFUT |

## 1. Gate de compilação

- [x] Importar o fonte no Editor de Estratégias do Profit.
- [x] Compilar sem erros — confirmação visual enviada pelo utilizador em 28/11/2026.
- [x] Confirmar que os dois plots são exibidos no gráfico WINFUT.
- [x] Registar evidência visual da compilação e plotagem nesta conversa.
- [ ] Registar versão exata/build do Profit, se necessário para reprodução.

**Resultado:** compilação confirmada pelo utilizador. A imagem apresenta o indicador PARETO_FLOW [50 20] no gráfico WINFUT 60.000T, com duas séries plotadas. Este resultado comprova compilação e renderização, mas não comprova ainda a exatidão matemática dos cálculos.

## 2. Casos funcionais controlados

| Caso | Entrada/condição | Resultado esperado | Estado |
|---|---|---|---|
| T1 | Janela = 50; CorteSuperiorPct = 20 | O grupo superior contém 10 candles. | PENDENTE |
| T2 | Volume igual em todos os candles | Concentração do volume próxima da percentagem do grupo superior, ressalvado o arredondamento. | PENDENTE |
| T3 | Movimento igual em todos os candles | Concentração do movimento próxima da percentagem do grupo superior, ressalvado o arredondamento. | PENDENTE |
| T4 | Soma de volume igual a zero | Plot 1 permanece em zero, sem divisão por zero. | PENDENTE |
| T5 | Soma de movimento igual a zero | Plot 2 permanece em zero, sem divisão por zero. | PENDENTE |
| T6 | Janela fora do intervalo 2–200 | Os plots permanecem em zero. | PENDENTE |
| T7 | Corte fora do intervalo (0, 100] | Os plots permanecem em zero. | PENDENTE |

## 3. Validação de mercado

- [x] Executar em gráfico WINFUT.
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

## 5. Limitações e bloqueios remanescentes

- A compilação está confirmada; a validação funcional ainda não.
- Não existe evidência de backtest/replay.
- O cálculo de deslocamento utiliza diferenças entre fechamentos consecutivos.
- O cálculo é temporal e não equivale a Volume-at-Price.
- A imagem do gráfico mostra os dois plots, mas não substitui a reconciliação matemática dos valores.
