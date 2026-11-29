# ROADMAP

## Painel de estado

| Campo | Estado |
|---|---|
| Repositório | PRINCIPIO-DE-PARETO |
| Branch de trabalho | main |
| Fase atual | Fase 4 — Ferramentas e validação |
| Estado geral | EM_CURSO |
| Bloqueio principal | Compilar e validar PARETO FLOW V2 no Profit; reconciliar Quantity e conferir as amostras WDOFUT |
| Próximo marco | Compilar V2, confirmar os três plots e concluir reconciliação nativa de Quantity |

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
- [x] Compilar o protótipo V1 no Profit One e confirmar os dois plots no gráfico WINFUT
- [x] Reproduzir independentemente três janelas WINFUT V1 com coincidência dos dois plots após arredondamento
- [x] Confirmar timestamps e reconciliar três amostras WINFUT V1
- [x] Inspecionar planilhas WINFUT e WDOFUT e confirmar a coluna 68 como volume financeiro
- [x] Confirmar duplicidade integral entre as colunas 66 e 68 nos dois ficheiros
- [x] Confirmar que a coluna 67 corresponde à média móvel de 20 observações da coluna 68, não a Quantity
- [x] Recalcular independentemente três janelas WINFUT para Volume e deslocamento
- [x] Recalcular independentemente três janelas WDOFUT para Volume e deslocamento
- [x] Testar a fórmula independente de concentração em casos matemáticos controlados
- [x] Documentar auditoria matemática V2 com seis janelas e limitações de fonte
- [ ] Conferir as três janelas WDOFUT no Profit: 27/11/2026 18:02; 23/09/2026 13:10; 11/06/2026 15:31
- [ ] Obter série nativa Quantity e reconciliar Plot 2
- [ ] Compilar PARETO FLOW V2 no Profit One e confirmar os três plots em WINFUT e WDOFUT
- [ ] Executar casos funcionais V2-T01 a V2-T09
- [ ] Testar sensibilidade em janelas 20, 50 e 100 e cortes 10%, 20%, 30% e 50%
- [ ] Validar em replay/histórico e em amostra fora da amostra
- [ ] Implementar concentração por preço com fonte de dados compatível

## Evidências e referências

- Código NTSL V1: [PARETO_FLOW_V1_PROTOTIPO.ntsl](../NTSL/INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl)
- Código NTSL V2: [PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl](../NTSL/INDICADORES/PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl)
- Especificação V2: [PARETO_FLOW_ESPECIFICACAO_TECNICA_V2.md](PARETO_FLOW_ESPECIFICACAO_TECNICA_V2.md)
- Roteiro de validação V2: [ROTEIRO_VALIDACAO_PARETO_FLOW_V2.md](../NTSL/TESTES/ROTEIRO_VALIDACAO_PARETO_FLOW_V2.md)
- Auditoria matemática V2: [AUDITORIA_MATEMATICA_PARETO_FLOW_V2.md](../NTSL/TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V2.md)
- Auditoria matemática WINFUT V1: [AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WINFUT.md](../NTSL/TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WINFUT.md)
- Auditoria matemática WDOFUT V1: [AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WDOFUT.md](../NTSL/TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V1_WDOFUT.md)

## Regra de avanço

Não marcar uma tarefa como concluída sem artefacto verificável no repositório e revisão do conteúdo correspondente. A compilação confirmada não equivale a teste funcional, backtest ou validação operacional. Código ainda não validado deve permanecer identificado como experimental.
