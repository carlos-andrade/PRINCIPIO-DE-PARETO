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


## 7. Amostras adicionais — recálculo e comparação com Profit

As janelas foram recalculadas diretamente sobre as 50 linhas correspondentes na planilha, mantendo a ordem temporal exportada (mais recente para mais antiga), usando os 10 maiores volumes e os 10 maiores deslocamentos absolutos entre fechamentos consecutivos.

### Amostra B — 11/06/2026 15:32

| Métrica | Resultado independente corrigido |
|---|---:|
| Concentração do volume | 21,2287658% → **21,23%** |
| Concentração do deslocamento | 46,4093953% → **46,41%** |
| Soma do volume nos 50 candles | 371.584.483.198,72 |
| Soma do volume nos 10 maiores | 78.882.799.536,52 |
| Soma dos 50 deslocamentos | 7.846,45 pontos |
| Soma dos 10 maiores deslocamentos | 3.641,49 pontos |

O utilizador enviou a captura do gráfico WINFUT 60.000 negócios com a barra de 11/06/2026 15:32 selecionada. O cabeçalho apresenta `PARETO_FLOW [50 20] 21,23 46,41`. O resumo individual anteriormente enviado para 11/06/2026 15:32:47 identifica o candle com 60.000 negócios, fechamento 181.447, volume financeiro 7,70B e amplitude 244.

**Resultado da amostra B:** cálculo independente 21,2287658% / 46,4093953%; Profit 21,23% / 46,41%. Coincidência nos dois plots após arredondamento a duas casas decimais.

### Amostra C — 23/09/2026 13:13

| Métrica | Resultado independente recalculado |
|---|---:|
| Concentração do volume | 21,8403322% → **21,84%** |
| Concentração do deslocamento | 37,8356174% → **37,84%** |
| Soma do volume nos 50 candles | 374.405.204.072,88 |
| Soma do volume nos 10 maiores | 81.771.340.372,84 |
| Soma dos 50 deslocamentos | 12.366,76 pontos |
| Soma dos 10 maiores deslocamentos | 4.679,04 pontos |

O utilizador enviou o resumo do candle 23/09/2026 13:13:43, com 60.000 negócios, fechamento 192.485, volume financeiro exibido 7,60B e amplitude 393. A captura do gráfico WINFUT 60.000 negócios, com a barra de 23/09/2026 13:13 selecionada, mostra o cabeçalho `PARETO_FLOW [50 20] 21,84 37,84`.

**Resultado da amostra C:** reconciliação numérica coincidente nos dois plots após arredondamento a duas casas decimais. O cálculo independente é 21,8403322% e 37,8356174%; o Profit exibe 21,84 e 37,84.

### Correção de auditoria

Uma versão anterior deste documento registava incorretamente 47,50% para o deslocamento da amostra B e 37,95% para a amostra C, devido a somas totais de deslocamento incorretas. Esses números foram substituídos pelos recálculos acima e não devem ser usados.

As três amostras WINFUT — A (27/11/2026 18:05), B (11/06/2026 15:32) e C (23/09/2026 13:13) — têm reconciliação numérica e temporal confirmada. Em cada amostra, os dois plots coincidem com o cálculo independente após arredondamento a duas casas decimais.

## 8. Próximos passos

1. [x] Reconciliar a amostra A em WINFUT.
2. [x] Reconciliar a amostra C em WINFUT.
3. [x] Reconciliar a amostra B WINFUT (11/06/2026 15:32): 21,23% / 46,41% coincidentes.
4. [ ] Repetir a reconciliação em WDOFUT.
5. [ ] Executar os casos funcionais controlados T1–T7.
6. [ ] Só então considerar a validação matemática multijanela concluída.

**Estado geral:** três janelas WINFUT reconciliadas; reconciliação matemática em WDOFUT e testes funcionais T1–T7 pendentes.
