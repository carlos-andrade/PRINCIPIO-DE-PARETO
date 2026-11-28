# Auditoria matemática inicial — PARETO FLOW V1 / WINFUT

| Campo | Valor |
|---|---|
| Artefacto analisado | `PARETO — WINFUT.xlsx` |
| Folha | `Folha8` |
| Registos | 13.965 linhas de dados |
| Colunas | 68 |
| Mercado declarado pelo utilizador | WINFUT |
| Janela auditada | 50 candles |
| Corte | 20% = 10 candles |
| Data/hora do candle mais recente da janela | 27/11/2026 18:05 |
| Data/hora do candle anterior usado no deslocamento final | 27/11/2026 12:00 |
| Estado | PRIMEIRA RECONCILIAÇÃO NUMÉRICA COINCIDENTE; IDENTIDADE TEMPORAL A CONFIRMAR |

## 1. Estrutura encontrada

A folha contém as colunas `Data`, `Abertura`, `Máxima`, `Mínima`, `Fechamento` e `Contador de Candles`, além de colunas de indicadores. Foi encontrada a coluna `Volume Financeiro`, preenchida nos 13.965 registos.

A coluna `Volume Financeiro` é numericamente idêntica, em todos os registos, à coluna `VOLUME_FINANCEIRO_PARETO [20]` (diferença máxima observada: zero). A segunda coluna com o mesmo nome do indicador contém outra série e não foi usada como fonte de volume.

A exportação está ordenada do registo mais recente para o mais antigo. Para reproduzir os offsets NTSL, a janela foi lida nessa ordem: linha mais recente como offset 0, seguida dos 49 candles anteriores. Foi usado ainda o fechamento do registo seguinte para formar os 50 deslocamentos consecutivos.

## 2. Cálculo independente reproduzido

### Plot 1 — concentração do volume financeiro

- Quantidade de observações: 50
- Quantidade selecionada: 10 maiores valores
- Soma dos 50 valores: 372.549.856.095
- Soma dos 10 maiores valores: 79.907.416.536

```text
79.907.416.536 / 372.549.856.095 * 100
= 21,4487847005%
= 21,45% (arredondado a duas casas)
```

### Plot 2 — concentração do deslocamento absoluto

Foi calculado `Abs(Fechamento atual - Fechamento anterior)` para cada um dos 50 candles.

- Quantidade de observações: 50
- Quantidade selecionada: 10 maiores deslocamentos
- Soma dos 50 deslocamentos: 11.360 pontos
- Soma dos 10 maiores deslocamentos: 4.885 pontos

```text
4.885 / 11.360 * 100
= 43,0017605634%
= 43,00% (arredondado a duas casas)
```

## 3. Comparação com a evidência do Profit

A captura de tela do utilizador mostra, no cabeçalho do PARETO_FLOW [50 20], os valores `21,45` e `43,00`.

| Métrica | Cálculo independente | Valor visível na captura | Diferença após arredondamento |
|---|---:|---:|---:|
| Concentração do volume | 21,4487847% | 21,45% | 0,00 p.p. |
| Concentração do deslocamento | 43,0017606% | 43,00% | 0,00 p.p. |

**Resultado:** os dois valores calculados independentemente coincidem com os dois valores apresentados na captura do Profit, após arredondamento a duas casas decimais. O utilizador confirmou que a captura corresponde ao candle de 27/11/2026 às 18:05. Assim, a identidade temporal da amostra está confirmada pelo utilizador, além da coincidência numérica.

## 4. Identidade temporal da barra

O utilizador confirmou explicitamente que os valores `21,45` e `43,00` na captura do Profit correspondem ao candle de 27/11/2026 às 18:05, que encerra a janela usada na planilha.

Portanto, a primeira amostra tem **reconciliação numérica e identidade temporal confirmadas**. Não declarar ainda validação integral do indicador.

## 5. Próximos testes

1. [x] Confirmar com o utilizador que a barra com 21,45 e 43,00 corresponde a 27/11/2026 18:05.
2. Repetir a reconciliação em pelo menos mais duas janelas históricas, incluindo uma com forte concentração de movimento e outra com concentração de volume mais baixa.
3. Repetir o procedimento em WDOFUT com a respetiva exportação.
4. Só depois promover o estado de validação matemática.

## 6. Conclusão

A planilha contém a informação de volume financeiro necessária. Não são necessárias 51 capturas para esta amostra. A primeira reprodução independente produziu exatamente os valores `21,45` e `43,00` apresentados no Profit, após arredondamento. A auditoria continua aberta até confirmar o timestamp e reproduzir outras janelas.


## 7. Duas janelas adicionais pré-calculadas para validação no Profit

As janelas abaixo foram calculadas independentemente a partir da mesma folha, usando 50 registos por janela e os 10 maiores valores. São **valores de referência ainda não comparados com a leitura do Profit**. Os horários identificam o candle mais recente de cada janela.

### Amostra B — 11/06/2026 15:32

| Métrica | Resultado independente |
|---|---:|
| Volume financeiro — concentração dos 10 maiores | 21,23% |
| Deslocamento — concentração dos 10 maiores | 47,50% |
| Soma do volume nos 50 candles | 371.584.483.198,72 |
| Soma do volume nos 10 maiores | 78.882.799.536,52 |
| Soma dos 50 deslocamentos | 7.665,71 pontos |
| Soma dos 10 maiores deslocamentos | 3.641,49 pontos |

### Amostra C — 23/09/2026 13:13

| Métrica | Resultado independente |
|---|---:|
| Volume financeiro — concentração dos 10 maiores | 21,84% |
| Deslocamento — concentração dos 10 maiores | 37,95% |
| Soma do volume nos 50 candles | 374.405.204.072,88 |
| Soma do volume nos 10 maiores | 81.771.340.372,84 |
| Soma dos 50 deslocamentos | 12.331,01 pontos |
| Soma dos 10 maiores deslocamentos | 4.679,04 pontos |

**Procedimento no Profit:** localizar cada candle pelo horário indicado, selecionar a barra e comparar os dois valores do PARETO_FLOW com os resultados acima, arredondados a duas casas. Confirmar que o gráfico é o mesmo tipo de série temporal da planilha e que os dados históricos correspondem ao mesmo contrato/sessão.

**Estado das amostras B e C:** os candles-alvo foram identificados nas capturas do Profit; os valores dos plots PARETO_FLOW ainda precisam ser lidos na barra selecionada para concluir a comparação.

### Confirmação visual dos candles-alvo

O utilizador enviou duas capturas corretas do resumo dos candles, ambas com 60.000 negócios:

**Amostra B — 11/06/2026 15:32:47**
| Campo | Valor |
|---|---:|
| Abertura | 181.277 |
| Máxima | 181.500 |
| Mínima | 181.256 |
| Fechamento | 181.447 |
| Volume financeiro | 7,70B |
| Negócios | 60.000 |
| Contratos negociados | 212,25k |
| Variação | 170,11 pts (0,09%) |
| Amplitude | 244 |

**Amostra C — 23/09/2026 13:13:43**
| Campo | Valor |
|---|---:|
| Abertura | 192.168 |
| Máxima | 192.546 |
| Mínima | 192.153 |
| Fechamento | 192.485 |
| Volume financeiro | 7,60B |
| Negócios | 60.000 |
| Contratos negociados | 197,59k |
| Variação | 316,70 pts (0,16%) |
| Amplitude | 393 |

As duas capturas confirmam que os candles selecionados pertencem a gráficos de 60.000 negócios, alinhados com a granularidade de WINFUT usada no protocolo. Os valores de referência independentes continuam sendo B: 21,23% / 47,50%; C: 21,84% / 37,95%. As capturas fornecidas são resumos dos candles e não exibem os dois valores do PARETO_FLOW; portanto, a comparação final ainda depende da leitura do cabeçalho do indicador na mesma barra selecionada.


## 8. Ajuste da amostra B — horário efetivamente localizado no Profit

Em 28/11/2026, o utilizador enviou o resumo do candle mais próximo do horário de referência inicialmente calculado como 11/06/2026 15:32.

Dados visíveis no resumo do Profit:

| Campo | Valor |
|---|---:|
| Timestamp | 11/06/2026 15:31:26 |
| Abertura | 5.315,88 |
| Máxima | 5.320,02 |
| Mínima | 5.314,85 |
| Fechamento | 5.316,92 |
| Volume financeiro exibido | 872,89 milhões |
| Negócios | 5.000 |
| Contratos negociados | 16,42 mil |
| Amplitude | 5,17 pontos |

**Importante:** a captura comprova o resumo do candle, mas não mostra os valores dos plots PARETO_FLOW. O timestamp efetivo é 15:31:26, não 15:32. A comparação de referência B fica suspensa até selecionar a mesma barra na exportação e obter os dois valores do indicador no Profit. Não usar os valores esperados originalmente calculados para 15:32 como se fossem da barra 15:31:26.

Também fica registado que a captura identifica 5.000 negócios; confirmar que o gráfico utilizado para esta amostra corresponde à série de 60.000 negócios prevista no protocolo antes de a aceitar como amostra equivalente.
