# Código NTSL

| Campo | Valor |
|---|---|
| Projeto | PRINCÍPIO DE PARETO |
| Componente | Código-fonte NTSL |
| Estado | EM_VALIDACAO |
| Plataforma-alvo | Profit One / NTSL 4.4 |
| Branch | main |

## Objetivo

Diretório exclusivo para fontes escritos em NTSL. Códigos de outras linguagens, documentação geral e artefactos compilados não devem ser armazenados aqui.

## Organização

- `INDICADORES/`: indicadores visuais e ferramentas de análise.
- `ESTRATEGIAS/`: estratégias e regras operacionais NTSL.
- `FUNCOES/`: componentes reutilizáveis NTSL.
- `TESTES/`: roteiros, casos de teste e evidências de validação específicas dos fontes NTSL.

## Regra obrigatória de cabeçalho

Todo indicador NTSL deve iniciar com o cabeçalho técnico padronizado definido em [PADRAO_CABECALHO_INDICADORES_NTSL.md](../docs/PADRAO_CABECALHO_INDICADORES_NTSL.md). O cabeçalho deve identificar, no mínimo: projeto, nome, ID, tipo, versão, linguagem, plataforma, mercado/gráfico, estado, finalidade, parâmetros, saídas, dados/dependências, método, limitações, validação e histórico de versões.

Não considerar um indicador conforme se faltar qualquer secção obrigatória. Quando um campo não se aplicar, declarar explicitamente "NÃO SE APLICA" — não omitir nem inventar informação. Atualizar a versão e o histórico sempre que o fonte for alterado. Mudança apenas documental não autoriza declarar compilação ou validação funcional.

## Regras de desenvolvimento

1. Cada fonte deve declarar versão, plataforma, finalidade, estado e limitações no cabeçalho.
2. Não declarar compilação ou backtest aprovado sem evidência obtida no Profit.
3. Manter versões sequenciais e preservar histórico Git.
4. Não converter indicador em estratégia operacional sem requisito e aprovação explícitos.
5. Distinguir dados nativos, estimativas e proxies.
6. Código experimental deve permanecer identificado como experimental.
7. O desenvolvimento deve seguir o Manual NTSL fornecido ao projeto e as regras de governança aplicáveis.
8. Cabeçalho obrigatório em todos os indicadores novos e existentes.

## Inventário

| Fonte | Tipo | Estado |
|---|---|---|
| [PARETO_FLOW_V1_PROTOTIPO.ntsl](INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl) | Indicador temporal | COMPILADO; três janelas WINFUT reconciliadas; validação WDOFUT e testes funcionais pendentes |
| [PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl](INDICADORES/PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl) | Indicador temporal: volume financeiro, contratos e deslocamento | FONTE EXPERIMENTAL; auditoria independente de Volume e deslocamento documentada; Quantity e compilação pendentes |
| [VOLUME_FINANCEIRO_V1.ntsl](INDICADORES/VOLUME_FINANCEIRO_V1.ntsl) | Volume financeiro + média móvel | FONTE PUBLICADO — compilação pendente |
| [MM_DIARIA_V1.ntsl](INDICADORES/MM_DIARIA_V1.ntsl) | SMA de período fixo, reiniciada por abertura configurada do pregão | FONTE EXPERIMENTAL — compilação e validação pendentes |
| [MEF_DIARIA_V1.ntsl](INDICADORES/MEF_DIARIA_V1.ntsl) | OHLC4 ponderado naturalmente por Quantity; janela intrapregão | FONTE EXPERIMENTAL — compilação e validação pendentes |

## Validação V2

- [Especificação técnica V2](../docs/PARETO_FLOW_ESPECIFICACAO_TECNICA_V2.md)
- [Roteiro de validação V2](TESTES/ROTEIRO_VALIDACAO_PARETO_FLOW_V2.md)
- [Auditoria matemática V2 — WINFUT e WDOFUT](TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V2.md)

## Auditorias V1

- [Auditoria matemática PARETO FLOW V1 — WINFUT](TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WINFUT.md)
- [Auditoria matemática PARETO FLOW V1 — WDOFUT](TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WDOFUT.md)

## Média Móvel Diária V1

- [Especificação técnica](../docs/MM_DIARIA_ESPECIFICACAO_V1.md)
- [Roteiro de validação](TESTES/ROTEIRO_VALIDACAO_MM_DIARIA_V1.md)

## Média de Equilíbrio de Fluxo Diária V1

- [Especificação técnica](../docs/MEF_DIARIA_ESPECIFICACAO_V1.md)
- [Roteiro de validação](TESTES/ROTEIRO_VALIDACAO_MEF_DIARIA_V1.md)

## Critério de aceitação

Um fonte só passa a `VALIDADO_NO_PROFIT` depois de:
- compilar sem erros na versão declarada;
- produzir valores coerentes em casos controlados;
- ser testado em replay/histórico nos mercados previstos;
- ter limitações e evidências registadas.

A compilação isolada não equivale à validação funcional ou operacional.
