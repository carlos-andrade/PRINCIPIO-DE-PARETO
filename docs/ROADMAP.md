# ROADMAP

## Painel de estado

| Campo | Estado |
|---|---|
| Repositório | PRINCIPIO-DE-PARETO |
| Branch de trabalho | main |
| Fase atual | Fase 4 — Ferramentas e validação |
| Estado geral | EM_CURSO |
| Bloqueio principal | Compilar e reconciliar PARETO FLOW V2; concluir validação WDOFUT V1 e testes funcionais |
| Próximo marco | Compilar V2, confirmar os três plots e reconciliar Volume, Quantity e deslocamento |

## Fase 0 — Fundação
- [x] Reconhecer o repositório e confirmar permissões
- [x] Estabelecer governança e fluxo de gravação
- [x] Criar estrutura documental inicial

## Fase 1 — Base teórica
- [ ] Consolidar história e fontes primárias
- [ ] Diferenciar Pareto, distribuição de potência, lei de Zipf e princípio de 80/20
- [ ] Criar glossário técnico

## Fase 2 — Método quantitativo
- [ ] Especificar cálculo e tratamento de dados
- [ ] Definir critérios para diagramas de Pareto
- [ ] Criar exemplos reproduzíveis e conjuntos de teste

## Fase 3 — Aplicações
- [ ] Produtividade e gestão do tempo
- [ ] Gestão empresarial e qualidade
- [ ] Tecnologia e operações
- [ ] Finanças e investimentos
- [ ] Desenvolvimento pessoal
- [x] Especificar aplicação exploratória do Pareto Flow para WINFUT/WDOFUT

## Fase 4 — Ferramentas e validação
- [ ] Matrizes de priorização e checklists
- [ ] Modelos de análise
- [ ] Auditoria das referências, cálculos e conclusões
- [x] Criar protótipo NTSL temporal experimental do Pareto Flow
- [x] Especificar evolução V2 com concentração independente de volume financeiro, contratos e deslocamento
- [x] Criar fonte experimental NTSL V2 com três plots e roteiro de validação
- [x] Elaborar manual técnico HTML/CSS do PARETO FLOW V1 e indexá-lo no README
- [x] Criar diretório exclusivo `NTSL/` e organizar o fonte em `NTSL/INDICADORES/`
- [x] Corrigir inconsistências estáticas identificadas no protótipo
- [x] Criar roteiro de validação e casos de teste
- [x] Compilar o protótipo no Profit One e confirmar os dois plots no gráfico WINFUT
- [x] Reproduzir independentemente duas janelas WINFUT com coincidência dos dois plots após arredondamento
- [x] Confirmar timestamp e reconciliar a amostra C WINFUT (23/09/2026 13:13)
- [x] Reconciliar a amostra B WINFUT (11/06/2026 15:32): 21,23% / 46,41% coincidentes com Profit
- [x] Reconciliar três janelas WINFUT com cálculo independente e comparação no Profit
- [x] Inspecionar planilha WDOFUT e calcular três janelas de referência
- [ ] Conferir as três janelas WDOFUT no Profit: 27/11/2026 18:02; 23/09/2026 13:10; 11/06/2026 15:31
- [ ] Executar casos funcionais T1–T7
- [ ] Reconciliar os casos funcionais T1–T7
- [ ] Validar em WINFUT e WDOFUT com dados históricos e replay
- [ ] Compilar e validar PARETO FLOW V2 no Profit One
- [ ] Reconciliar Plot 2 (Quantity) com a série nativa de contratos negociados
- [ ] Implementar concentração por preço com fonte de dados compatível

## Evidências e referências

- Código NTSL: [PARETO_FLOW_V1_PROTOTIPO.ntsl](../NTSL/INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl)
- Roteiro de validação: [ROTEIRO_VALIDACAO_PARETO_FLOW_V1.md](../NTSL/TESTES/ROTEIRO_VALIDACAO_PARETO_FLOW_V1.md)
- Auditoria matemática WINFUT: [AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WINFUT.md](../NTSL/TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WINFUT.md)
- Auditoria matemática WDOFUT: [AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WDOFUT.md](../NTSL/TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WDOFUT.md)
- Inventário NTSL: [NTSL/README.md](../NTSL/README.md)

## Regra de avanço

Não marcar uma tarefa como concluída sem artefacto verificável no repositório e revisão do conteúdo correspondente. A compilação confirmada não equivale a teste funcional, backtest ou validação operacional. Código ainda não validado deve permanecer identificado como experimental.
