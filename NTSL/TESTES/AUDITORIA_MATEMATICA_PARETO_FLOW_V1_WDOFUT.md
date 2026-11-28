# AUDITORIA MATEMÁTICA — PARETO FLOW V1 — WDOFUT

**Estado:** planilha recebida e inspecionada; cálculos independentes preparados; conferência visual no Profit pendente.  
**Instrumento:** WDOFUT.  
**Janela do indicador:** 50 candles.  
**Corte superior:** 20% (10 maiores observações).  
**Fonte dos dados:** ficheiro enviado pelo utilizador `PARETO — WDOFUT.xlsx`, folha `Folha10`.

## 1. Inspeção do ficheiro

- 20.001 registos de candles (mais a linha de cabeçalho).
- Período coberto: 19/03/2026 14:22 até 27/11/2026 18:26.
- Colunas OHLC: Abertura, Máxima, Mínima e Fechamento.
- Coluna `Volume Financeiro` (coluna 68): preenchida em todos os 20.001 registos; nenhum valor nulo, zero ou negativo.
- A coluna 66 (`VOLUME_FINANCEIRO_PARETO [20]`) é idêntica à coluna 68 em todos os registos.
- A coluna 67, com o mesmo nome do indicador, corresponde à média móvel simples de 20 observações da coluna 68 (confirmada no primeiro registo).
- A coluna 6 chama-se `Contador de Candles`; não deve ser interpretada como número de negócios por candle.
- Existem 335 timestamps repetidos na precisão de minuto ao longo do ficheiro. Os três timestamps selecionados abaixo são únicos na folha.
- A planilha não declara, por si só, a configuração de agregação do gráfico (por exemplo, 5.000 ou 60.000 negócios). Confirmar no cabeçalho do Profit antes da comparação visual.

## 2. Método de recálculo independente

Para cada candle de referência, foram considerados os 50 registos a partir da linha correspondente, na ordem exportada (mais recente para mais antigo).

Para cada um dos 50 candles:
- Volume: valor de `Volume Financeiro` (coluna 68).
- Deslocamento: valor absoluto da diferença entre o fechamento do candle e o fechamento do candle imediatamente anterior na sequência temporal. Na folha ordenada do mais recente para o mais antigo, isso corresponde à diferença entre o fechamento da linha atual e o da linha seguinte.

Foram somados os 10 maiores volumes e os 10 maiores deslocamentos absolutos. Cada soma foi dividida pela soma das 50 observações correspondentes e multiplicada por 100.

```
Concentração do volume (%) =
100 × soma dos 10 maiores volumes / soma dos 50 volumes

Concentração do deslocamento (%) =
100 × soma dos 10 maiores deslocamentos / soma dos 50 deslocamentos
```

Este procedimento reproduz a lógica de janela 50 / corte 20% do protótipo PARETO_FLOW. Não é cálculo de Volume-at-Price nem identifica agressão, absorção ou participantes institucionais.

## 3. Três amostras pré-calculadas para conferência no Profit

Os valores abaixo são resultados da planilha, não leituras já confirmadas no Profit.

| Amostra | Candle de referência | Fechamento | Contador de Candles | Volume — referência | Deslocamento — referência |
|---|---|---:|---:|---:|---:|
| A | 27/11/2026 18:02 | 5.559,50 | 242 | **25,57%** | **42,32%** |
| B | 23/09/2026 13:10 | 5.220,01 | 77 | **23,57%** | **35,66%** |
| C | 11/06/2026 15:31 | 5.316,92 | 130 | **23,72%** | **45,27%** |

### Valores com precisão completa

| Amostra | Volume (%) | Deslocamento (%) |
|---|---:|---:|
| A | 25,5737644556 | 42,3180592992 |
| B | 23,5656102471 | 35,6614853195 |
| C | 23,7215359754 | 45,2721435867 |

## 4. Dados para localizar os candles

| Amostra | Data/hora na planilha | Abertura | Máxima | Mínima | Fechamento | Volume financeiro |
|---|---|---:|---:|---:|---:|---:|
| A | 27/11/2026 18:02 | 5.555,00 | 5.560,00 | 5.545,00 | 5.559,50 | 974.099.375,00 |
| B | 23/09/2026 13:10 | 5.216,97 | 5.221,02 | 5.215,45 | 5.220,01 | 1.313.630.382,44 |
| C | 11/06/2026 15:31 | 5.315,88 | 5.320,02 | 5.314,85 | 5.316,92 | 872.894.480,68 |

## 5. Procedimento de validação no Profit

Para cada amostra:
1. Abrir o gráfico WDOFUT correspondente à mesma configuração de agregação utilizada na exportação.
2. Selecionar o candle pela data e hora; confirmar também fechamento e volume financeiro para evitar confusão entre candles com timestamps repetidos.
3. Manter os parâmetros PARETO_FLOW em `[50 20]`.
4. Capturar o cabeçalho do indicador com os dois plots visíveis.
5. Comparar com os valores de referência da secção 3, arredondados a duas casas decimais.

**Critério de reconciliação:** os dois plots devem coincidir com os valores independentes após arredondamento a duas casas decimais. Não ajustar os valores esperados para forçar coincidência.

## 6. Estado e limitações

- [x] Inspecionar estrutura e integridade básica da planilha.
- [x] Identificar a coluna de volume financeiro por candle.
- [x] Recalcular três janelas independentes de 50 candles.
- [ ] Confirmar a configuração de agregação do gráfico no Profit.
- [ ] Comparar amostras A, B e C com os dois plots no Profit.
- [ ] Investigar qualquer divergência antes de aprovar WDOFUT.
- [ ] Só depois atualizar o estado geral da validação multiactivo.

**Estado atual:** cálculos de referência preparados; WDOFUT ainda não está matematicamente reconciliado com a leitura do Profit. A inspeção da planilha não constitui aprovação do indicador.
