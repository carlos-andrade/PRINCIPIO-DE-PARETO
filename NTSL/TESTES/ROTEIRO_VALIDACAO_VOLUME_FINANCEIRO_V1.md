# Roteiro de validação — Volume Financeiro NTSL V1

| Campo | Valor |
|---|---|
| Fonte | `NTSL/INDICADORES/VOLUME_FINANCEIRO_V1.ntsl` |
| Versão | 1.0.0 |
| Plataforma-alvo | Profit One / NTSL 4.4 |
| Estado | FONTE PUBLICADO; COMPILAÇÃO PENDENTE |
| Mercados-alvo | WINFUT e WDOFUT |

## 1. Gate de compilação

- [ ] Importar o fonte no Editor de Estratégias do Profit.
- [ ] Compilar sem erros no Profit One.
- [ ] Confirmar o histograma do Plot 1.
- [ ] Confirmar a linha de média do Plot 2.
- [ ] Confirmar a alternância de cores acima/abaixo da média.
- [ ] Registar a versão/build exata do Profit e evidência visual.

## 2. Casos funcionais

| ID | Caso | Resultado esperado | Estado |
|---|---|---|---|
| VF-T01 | Volume do candle conhecido | Plot 1 coincide com a série nativa Volume. | PENDENTE |
| VF-T02 | Média de 20 candles calculada independentemente | Plot 2 coincide com a média aritmética da série Volume. | PENDENTE |
| VF-T03 | Volume atual acima da média | Histograma verde. | PENDENTE |
| VF-T04 | Volume atual igual à média | Histograma verde. | PENDENTE |
| VF-T05 | Volume atual abaixo da média | Histograma vermelho. | PENDENTE |
| VF-T06 | Período de média alterado | Linha de referência recalculada com o novo período. | PENDENTE |
| VF-T07 | Candles iniciais/histórico insuficiente | Comportamento observado e documentado; sem assumir preenchimento válido antes da janela completa. | PENDENTE |

## 3. Validação por mercado e gráfico

- [ ] WINFUT em gráfico temporal.
- [ ] WDOFUT em gráfico temporal.
- [ ] WINFUT em gráfico atemporal utilizado pelo operador.
- [ ] WDOFUT em gráfico atemporal utilizado pelo operador.
- [ ] Comparar valores com a série Volume nativa do Profit.
- [ ] Confirmar que cada gráfico utiliza exclusivamente os dados do ativo carregado.

## 4. Critério de aprovação

O indicador só poderá receber o estado `VALIDADO_NO_PROFIT` depois de:
1. compilar sem erros;
2. reproduzir a série Volume e a média em amostras controladas;
3. confirmar as cores e os dois plots;
4. testar separadamente WINFUT e WDOFUT;
5. anexar evidências e registar eventuais limitações.

Compilação não equivale a validação matemática, funcional ou operacional.

## 5. Interpretação e limites

Volume financeiro acima da média indica atividade financeira superior à referência móvel escolhida. Isoladamente, não informa direção, agressor, intenção, absorção ou identidade do participante.

Para investigar paragem/absorção, cruzar posteriormente com deslocamento de preço, cumulative delta e contexto de mercado. Esses módulos não fazem parte desta V1.
