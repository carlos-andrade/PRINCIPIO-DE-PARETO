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

**Resultado:** os dois valores calculados independentemente coincidem com os dois valores apresentados na captura do Profit, após arredondamento a duas casas decimais. É uma evidência forte de que as fórmulas e a fonte de volume exportada estão alinhadas para esta janela.

## 4. Limitação importante — identidade da barra

A coincidência numérica foi obtida na janela mais recente da planilha, terminada em 27/11/2026 às 18:05. A captura do gráfico que exibe `21,45` e `43,00` não permite ler com segurança o timestamp exato da barra selecionada nem confirmar inequivocamente que corresponde à mesma janela.

Portanto, esta auditoria regista uma **reconciliação numérica coincidente**, mas a ligação inequívoca entre o timestamp da janela da planilha e a barra da captura permanece pendente. Não declarar ainda validação integral do indicador.

## 5. Próximos testes

1. Confirmar no Profit a data/hora da barra que apresenta 21,45 e 43,00.
2. Confirmar se essa barra corresponde à janela terminada em 27/11/2026 18:05.
3. Repetir a reconciliação em pelo menos mais duas janelas históricas, incluindo uma com forte concentração de movimento e outra com concentração de volume mais baixa.
4. Repetir o procedimento em WDOFUT com a respetiva exportação.
5. Só depois promover o estado de validação matemática.

## 6. Conclusão

A planilha contém a informação de volume financeiro necessária. Não são necessárias 51 capturas para esta amostra. A primeira reprodução independente produziu exatamente os valores `21,45` e `43,00` apresentados no Profit, após arredondamento. A auditoria continua aberta até confirmar o timestamp e reproduzir outras janelas.
