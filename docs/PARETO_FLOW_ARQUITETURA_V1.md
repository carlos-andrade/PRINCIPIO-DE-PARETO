# PARETO FLOW — Arquitetura V1

## 1. Princípio arquitetural

Separar coleta, agregação, cálculo estatístico, interpretação e apresentação. Cada dimensão deve manter seu próprio denominador e trilha de auditoria.

## 2. Componentes

| Componente | Responsabilidade | Estado |
|---|---|---|
| Adaptador NTSL | Ler séries do gráfico no Profit One | Parcial |
| Motor temporal | Agregar candles numa janela móvel | Protótipo experimental em `NTSL/INDICADORES/` |
| Motor por preço | Agregar dados em níveis/faixas de preço | Bloqueado por disponibilidade de dados no Profit One |
| Motor Pareto | Ordenar contribuições e calcular acumulados | Especificado; protótipo temporal |
| Métricas de eficiência | Relacionar atividade e deslocamento | Especificado; não implementado |
| Classificador de contexto | Gerar hipóteses de regime | Futuro, após validação |
| Camada visual | Plotar séries independentes | Protótipo temporal |
| Validação | Testes manuais, replay, amostra fora do treino | Pendente; roteiro em `NTSL/TESTES/` |

## 3. Fluxo de dados

`Séries do gráfico -> validação -> janela/unidade -> métricas separadas -> ordenação -> concentração acumulada -> plots -> auditoria`

## 4. Separação dos mercados

WINFUT e WDOFUT executam a mesma lógica em instâncias independentes. A comparação entre ativos é um módulo posterior e deve tratar diferenças de escala, multiplicador, liquidez e sincronização.

## 5. Limites de dados

O Profit One documenta séries de candle como `Volume` e `Quantity`. A função `VolumeAtPrice()` aparece no manual 4.4 como exclusiva do Profit Ultra e modalidades de automação específicas. Portanto, a arquitetura não pode depender dessa função para a entrega Profit One.

Agressão compradora/vendedora e volume por preço real não devem ser inferidos a partir de OHLCV. Sua utilização depende de função efetivamente disponível na licença, feed e contexto de execução.

## 6. Segurança metodológica

- Não impor 80/20.
- Não fundir métricas incompatíveis.
- Não classificar concentração como absorção sem evidência adicional.
- Não usar dados futuros.
- Identificar proxies e estimativas.
- Não transformar visualização em ordem automática na V1.

## 7. Organização do código

Todos os fontes NTSL ficam no diretório exclusivo [`NTSL/`](../NTSL/README.md). O código do indicador Pareto Flow e seu roteiro de validação estão no inventário desse diretório. A pasta antiga `ferramentas/` não deve receber novos fontes NTSL.
