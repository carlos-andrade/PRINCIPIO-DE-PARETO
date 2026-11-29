# AUDITORIA MATEMÁTICA — PARETO FLOW V2

| Campo | Valor |
|---|---|
| Versão analisada | PARETO FLOW V2 — concentração tripla |
| Fonte NTSL | `NTSL/INDICADORES/PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl` |
| Plataforma-alvo | Profit One / NTSL 4.4 |
| Mercados | WINFUT e WDOFUT, analisados separadamente |
| Janela de referência | 50 candles |
| Corte | 20% = 10 maiores contribuições por métrica |
| Estado | AUDITORIA INDEPENDENTE DE VOLUME E DESLOCAMENTO CONCLUÍDA NAS PLANILHAS; QUANTITY HISTÓRICO NÃO DISPONÍVEL; COMPILAÇÃO V2 PENDENTE |

## 1. Objetivo e escopo

Verificar, por recálculo independente, a matemática do PARETO FLOW V2 nas dimensões que podem ser reconstruídas a partir dos ficheiros recebidos:

1. volume financeiro (`Volume`);
2. deslocamento absoluto entre fechamentos (`Abs(Close atual - Close anterior)`);
3. quantidade de contratos (`Quantity`) — verificar disponibilidade da fonte histórica, sem estimar valores ausentes.

A auditoria matemática dos ficheiros não equivale à compilação do código NTSL, à reconciliação dos três plots no Profit ou à validação operacional.

## 2. Fontes e estrutura

| Mercado | Ficheiro | Folha | Registos | Colunas | Período exportado |
|---|---|---|---:|---:|---|
| WINFUT | `PARETO — WINFUT.xlsx` | Folha8 | 13.965 | 68 | 22/04/2026 a 27/11/2026 |
| WDOFUT | `PARETO — WDOFUT.xlsx` | Folha10 | 20.001 | 68 | 19/03/2026 a 27/11/2026 |

Os dois ficheiros estão ordenados do candle mais recente para o mais antigo. A primeira linha de dados representa o offset 0 do gráfico; os registos seguintes representam offsets históricos crescentes.

### 2.1 Integridade observada

| Verificação | WINFUT | WDOFUT |
|---|---:|---:|
| Nulos em Data/OHLC/coluna 68 | 0 | 0 |
| Valores não positivos na coluna 68 | 0 | 0 |
| Timestamps repetidos à precisão do minuto | 30 | 335 |
| Timestamps únicos | 13.935 | 19.666 |
| Coluna 66 idêntica à coluna 68 em todos os registos | Sim | Sim |

Timestamps repetidos significam que a data/hora ao minuto não é sempre uma chave única. Nas amostras deste documento, o timestamp selecionado é único. Para outras amostras, identificar o candle também por fechamento, OHLC e contador, e não apenas pelo minuto.

### 2.2 Regra das colunas 66, 67 e 68

- **Coluna 68 — `Volume Financeiro`:** fonte oficial adotada para esta auditoria.
- **Coluna 66 — `VOLUME_FINANCEIRO_PARETO [20]`:** valores idênticos à coluna 68 em todas as linhas; excluída para evitar duplicidade.
- **Coluna 67 — `VOLUME_FINANCEIRO_PARETO [20]`:** não é Quantity. Os valores correspondem à média aritmética das 20 observações da coluna 68 iniciando na linha atual da exportação descendente (janela temporal correspondente), com diferença máxima de aproximadamente 0,007 unidade, compatível com precisão/arredondamento da exportação. Não é usada nos cálculos do Pareto Flow.

A coluna 6, `Contador de Candles`, não deve ser interpretada como número de negócios nem como contratos negociados.

## 3. Método independente

Para cada candle de referência, foram recolhidas 50 observações de volume e 50 deslocamentos. Para calcular o deslocamento do último candle da janela, também é necessário o fechamento do candle imediatamente anterior na sequência temporal; por isso, são consultados 51 fechamentos.

Para uma série não negativa (X), janela (n=50), corte (q=20\%) e (k=10):

`Concentração_X = 100 × soma dos 10 maiores valores de X / soma dos 50 valores de X`

As séries são ordenadas independentemente. Os 10 maiores candles de volume não precisam ser os mesmos 10 maiores candles de deslocamento.

O cálculo de deslocamento reproduz o código NTSL V2: diferença absoluta entre fechamentos consecutivos. Não utiliza amplitude High-Low.

## 4. Resultados — WINFUT

| Amostra | Candle de referência | Volume financeiro | Deslocamento absoluto |
|---|---|---:|---:|
| A | 27/11/2026 18:05 | **21,4488% → 21,45%** | **43,0018% → 43,00%** |
| B | 11/06/2026 15:32 | **21,2288% → 21,23%** | **46,4094% → 46,41%** |
| C | 23/09/2026 13:13 | **21,8403% → 21,84%** | **37,8356% → 37,84%** |

As três janelas já tinham sido comparadas com as leituras do PARETO FLOW V1 no Profit e coincidiram após arredondamento a duas casas decimais. A V2 mantém as mesmas definições matemáticas para o Plot 1 e o Plot 3.

### 4.1 Totais reproduzíveis — WINFUT

| Amostra | Soma do volume na janela | Soma dos 10 maiores volumes | Soma dos deslocamentos | Soma dos 10 maiores deslocamentos |
|---|---:|---:|---:|---:|
| A | 372.549.856.095,00 | 79.907.416.536,00 | 11.360,00 | 4.885,00 |
| B | 371.584.483.198,72 | 78.882.799.536,52 | 7.846,45 | 3.641,49 |
| C | 374.405.204.072,88 | 81.771.340.372,84 | 12.366,76 | 4.679,04 |

## 5. Resultados — WDOFUT

| Amostra | Candle de referência | Volume financeiro | Deslocamento absoluto |
|---|---|---:|---:|
| A | 27/11/2026 18:02 | **25,5738% → 25,57%** | **42,3181% → 42,32%** |
| B | 23/09/2026 13:10 | **23,5656% → 23,57%** | **35,6615% → 35,66%** |
| C | 11/06/2026 15:31 | **23,7215% → 23,72%** | **45,2721% → 45,27%** |

Estes são valores de referência calculados independentemente a partir da planilha WDOFUT. Ainda precisam ser comparados visualmente com os plots correspondentes no Profit, usando a mesma configuração de gráfico e os mesmos candles.

### 5.1 Totais reproduzíveis — WDOFUT

| Amostra | Soma do volume na janela | Soma dos 10 maiores volumes | Soma dos deslocamentos | Soma dos 10 maiores deslocamentos |
|---|---:|---:|---:|---:|
| A | 53.038.999.630,00 | 13.564.068.835,00 | 185,50 | 78,50 |
| B | 63.738.204.966,15 | 15.020.296.960,81 | 144,75 | 51,62 |
| C | 51.263.984.029,07 | 12.160.604.413,89 | 137,06 | 62,05 |

## 6. Plot 2 — Quantity (contratos)

O Manual NTSL 4.4, seção 4.2, define `Quantity` como a quantidade de contratos negociados em cada candle e `Volume` como volume financeiro do candle.

**Bloqueio da fonte histórica:** nenhuma das duas planilhas contém uma série histórica independente de `Quantity`. A coluna 67 é uma média móvel do volume financeiro; as colunas 66 e 68 são duplicadas. Portanto, não há base documental para reconstruir o Plot 2 a partir destes ficheiros.

Não estimar Quantity dividindo o volume financeiro pelo preço, nem por qualquer fator de conversão improvisado. O volume financeiro e a quantidade de contratos são dimensões distintas.

A captura recente do gráfico WINFUT mostra três valores no cabeçalho do indicador, incluindo o Plot 2. Isso comprova que há um terceiro valor apresentado na interface, mas **não constitui reconciliação matemática independente de Quantity**.

### Evidência necessária para fechar o Plot 2

- Série nativa `Quantity` exportada do Profit para o mesmo conjunto de candles; ou
- leitura individual de Quantity dos 50 candles da janela, em formato que permita somar, ordenar e reproduzir o cálculo.

Os resumos isolados de candles enviados anteriormente servem para conferir pontos individuais, mas não substituem os 50 valores da janela.

## 7. Testes matemáticos controlados independentes

Foi testada a fórmula de concentração em vetores artificiais, fora do Profit:

| Teste | Entrada | Resultado esperado/obtido |
|---|---|---:|
| Série constante | 50 valores iguais; corte 20% | 20,00% |
| Série com um valor dominante | 100 e 49 valores iguais a 1; corte 20% | 73,15% |
| Série nula | 50 zeros | 0,00%, sem divisão por zero |
| Corte de 100% | 50 valores positivos | 100,00% |
| Série crescente de 1 a 50 | 10 maiores de 50 | 35,69% |

Estes testes verificam a fórmula independente e casos matemáticos básicos. Não substituem os casos controlados executados dentro do motor NTSL.

## 8. Conclusões e estado por dimensão

| Dimensão | Estado | Conclusão |
|---|---|---|
| Plot 1 — Volume financeiro | **RECONCILIADO NA PLANILHA** | Seis janelas recalculadas; três WINFUT já coincidiram com o Profit V1. Três WDOFUT aguardam conferência visual no Profit. |
| Plot 2 — Quantity | **BLOQUEADO POR AUSÊNCIA DE SÉRIE HISTÓRICA** | A planilha não contém contratos por candle. A série nativa do Profit é necessária. |
| Plot 3 — Deslocamento | **RECONCILIADO NA PLANILHA** | Seis janelas recalculadas; três WINFUT já coincidiram com o Profit V1. Três WDOFUT aguardam conferência visual no Profit. |
| Compilação V2 | **PENDENTE** | Não há evidência de compilação da fonte V2 nesta auditoria. |
| Validação funcional V2 | **PENDENTE** | Casos de teste devem ser executados no Profit. |

## 9. Próximas ações

1. [x] Inspecionar a integridade básica dos dois ficheiros.
2. [x] Confirmar que as colunas 66 e 68 são duplicadas e adotar a coluna 68.
3. [x] Verificar que a coluna 67 não representa Quantity.
4. [x] Recalcular três janelas WINFUT para Volume e deslocamento.
5. [x] Recalcular três janelas WDOFUT para Volume e deslocamento.
6. [x] Testar a fórmula independente com casos matemáticos controlados.
7. [ ] Comparar as três janelas WDOFUT com o Profit.
8. [ ] Obter série nativa Quantity e reconciliar o Plot 2.
9. [ ] Compilar a V2 no Profit One e confirmar os três plots nos dois mercados.
10. [ ] Executar os casos funcionais V2-T01 a V2-T09.
11. [ ] Testar sensibilidade em janelas 20, 50 e 100 e cortes 10%, 20%, 30% e 50%.

## 10. Referência técnica

Manual NTSL — Documentação Módulo Estratégias, versão 4.4, 03/08/2026, fornecido no projeto:
- seção 4.2: séries `Quantity`, `Volume` e OHLC;
- seção 4.3: arrays;
- seção 19.19: Plot, Plot2 e Plot3.

**Conclusão geral:** a matemática de volume financeiro e deslocamento foi reproduzida de forma independente em seis janelas históricas. A validação completa da V2 permanece aberta porque Quantity ainda não tem série histórica exportada, as janelas WDOFUT ainda não foram conferidas no Profit e a compilação V2 ainda precisa ser confirmada.
