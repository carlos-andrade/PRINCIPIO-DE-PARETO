# Roteiro de validação — Pareto Flow NTSL V1

| Campo | Valor |
|---|---|
| Componente | PARETO FLOW V1 |
| Fonte | `../INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl` |
| Estado | COMPILAÇÃO CONFIRMADA; TRÊS JANELAS WINFUT RECONCILIADAS; VALIDAÇÃO WDOFUT E TESTES FUNCIONAIS PENDENTES |
| Ambiente | Profit One / NTSL 4.4 |
| Mercados com compilação evidenciada | WINFUT e WDOFUT |
| Gráficos evidenciados | WINFUT 60.000 negócios; WDOZ26 5.000 negócios |
| Mercado ainda pendente de reconciliação funcional | WINFUT e WDOFUT |

## 1. Gate de compilação

- [x] Importar o fonte no Editor de Estratégias do Profit.
- [x] Compilar sem erros — confirmação visual enviada pelo utilizador em 28/11/2026.
- [x] Confirmar que os dois plots são exibidos no gráfico WINFUT.
- [x] Confirmar que os dois plots são exibidos no gráfico WDOFUT.
- [x] Registar evidência visual da compilação e plotagem nos dois mercados nesta conversa.
- [ ] Registar versão exata/build do Profit, se necessário para reprodução.

**Resultado:** compilação confirmada pelo utilizador nos dois mercados. A evidência WINFUT apresenta o indicador PARETO_FLOW [50 20] num gráfico de 60.000 negócios, com duas séries plotadas. A evidência WDOFUT apresenta o indicador [50 20] num gráfico WDOZ26 de 5.000 negócios, também com duas séries plotadas. Estas evidências comprovam compilação e renderização nos dois mercados, mas não comprovam ainda a exatidão matemática dos cálculos.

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
- [x] Executar em gráfico WDOFUT e confirmar compilação/plotagem.
- [ ] Confirmar que cada gráfico calcula apenas os seus próprios dados.
- [x] Reproduzir independentemente uma janela WINFUT de 50 candles: 21,4487847% volume e 43,0017606% deslocamento, coincidentes com 21,45% e 43,00% visíveis na captura do Profit.
- [ ] Confirmar timestamp da barra da captura contra a janela exportada.
- [x] Reconciliar segunda janela WINFUT (23/09/2026 13:13): cálculo independente 21,8403322% / 37,8356174%; Profit 21,84 / 37,84.
- [x] Reconciliar terceira janela WINFUT (11/06/2026 15:32): cálculo independente 21,2287658% / 46,4093953%; Profit 21,23 / 46,41.
- [ ] Repetir a reconciliação em WDOFUT.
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

- A compilação e a renderização estão confirmadas em WINFUT e WDOFUT.
- Uma janela da planilha WINFUT reproduziu os valores 21,45% e 43,00% visíveis na captura, após arredondamento; a identidade temporal da barra ainda precisa de confirmação.
- A reconciliação multijanela e a validação funcional completa continuam pendentes.
- Não existe evidência de backtest/replay.
- O cálculo de deslocamento utiliza diferenças entre fechamentos consecutivos.
- O cálculo é temporal e não equivale a Volume-at-Price.
- A imagem do gráfico mostra os dois plots, mas não substitui a reconciliação matemática dos valores.
