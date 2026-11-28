# Aplicação do Princípio de Pareto ao fluxo de mercado — PARETO FLOW

**Estado:** estudo aplicado em desenvolvimento  
**Mercados-alvo:** WINFUT e WDOFUT  
**Plataforma:** Profit One / NTSL 4.4

## Pergunta de investigação

Em determinada janela, como a atividade negociada e o deslocamento de preço se distribuem entre candles e, quando os dados permitirem, entre níveis de preço?

## Hipóteses testáveis

- H1: a atividade pode apresentar concentração variável entre janelas.
- H2: a concentração de atividade e a concentração de deslocamento podem divergir.
- H3: concentração elevada de atividade sem deslocamento proporcional pode anteceder diferentes resultados (continuação, reversão ou equilíbrio), sem que um deles seja presumido.
- H4: as distribuições podem diferir entre WINFUT e WDOFUT, sessões e regimes de volatilidade.

Nenhuma hipótese afirma previamente uma proporção 80/20 ou causalidade.

## Unidade e população

- Módulo temporal: candle de um ativo e período gráfico definidos.
- Módulo por preço: nível/faixa de preço dentro de sessão ou janela, somente quando houver dados de volume por preço adequados.
- População: candles/negócios válidos do intervalo de estudo, com regras de sessão e exclusão documentadas.

## Variáveis

| Variável | Definição | Unidade |
|---|---|---|
| Volume | Volume financeiro informado pelo gráfico | unidade da plataforma |
| Quantity | Quantidade negociada por candle | contratos |
| Deslocamento | valor absoluto de Close atual menos Close anterior | pontos |
| Concentração | contribuição acumulada das maiores unidades | % |
| Eficiência | deslocamento dividido pela atividade escolhida | pontos por unidade de atividade |

Volume financeiro e quantidade não são intercambiáveis. A eficiência deve indicar qual denominador foi utilizado.

## Plano de experimento

1. Extrair ou observar dados de WINFUT e WDOFUT separadamente.
2. Fixar ativo, vencimento/contínuo, feed, período gráfico, sessão e fuso.
3. Calcular concentração temporal em janelas móveis e também por sessão em ferramenta externa quando possível.
4. Variar janela e fração de corte; não selecionar parâmetros apenas pelo melhor resultado.
5. Para análise por preço, usar dados reais por preço e identificar a fonte; não substituir por proxy sem rotulagem.
6. Comparar métricas com resultados futuros em horizontes previamente definidos.
7. Separar amostra de desenvolvimento, validação e teste final.
8. Incluir custos e slippage antes de qualquer avaliação de desempenho operacional.

## Estado dos dados

Ainda não foram fornecidos datasets de negócios, footprint ou histórico por preço para este estudo. Não existem resultados empíricos, taxas de acerto ou desempenho financeiro demonstrados.

## Riscos de interpretação

- candle agrega vários negócios e oculta sua sequência intrabar;
- volume alto pode coexistir com negociação bilateral;
- baixo deslocamento pode decorrer de equilíbrio, liquidez, spread, horário ou volatilidade;
- janelas e cortes escolhidos podem criar padrões artificiais;
- gráficos atemporais e candles de tempo não são diretamente equivalentes.

## Conclusão provisória

O Princípio de Pareto oferece uma lente de concentração que pode ser aplicada ao fluxo, mas a utilidade preditiva ou operacional do Pareto Flow permanece por demonstrar. A versão atual é um instrumento de mensuração exploratória.
