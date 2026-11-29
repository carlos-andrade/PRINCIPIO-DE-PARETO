# Padrão obrigatório de cabeçalho — Indicadores NTSL

| Campo | Valor |
|---|---|
| Projeto | PRINCÍPIO DE PARETO |
| Aplicação | Indicadores para Profit One |
| Linguagem de referência | NTSL 4.4 |
| Estado | OBRIGATÓRIO |

## Regra

Todo arquivo-fonte de indicador deve começar com um cabeçalho técnico completo antes de `input`, `var` ou `begin`. O cabeçalho é parte do contrato de manutenção, auditoria e rastreabilidade do indicador.

## Campos obrigatórios

1. Identificação: projeto, nome, ID único, tipo, versão, linguagem, plataforma, mercados, configuração/tipo de gráfico e estado.
2. Finalidade: problema observado e o que o indicador efetivamente mede.
3. Entradas/parâmetros: nome, significado, unidade, domínio válido e valor padrão.
4. Saídas/plots: número, conteúdo, unidade e interpretação.
5. Dados e dependências: séries nativas, funções, indicadores auxiliares e dependências externas.
6. Método e premissas: fórmulas, janelas, critérios, tratamento de dados e hipóteses.
7. Limitações e segurança: o que não mede, riscos de interpretação e se envia ou não ordens.
8. Validação: estado de compilação, plataforma/build, mercados testados, reconciliação, replay/backtest e pendências.
9. Histórico: versão, data, alteração e impacto na lógica.

Se um campo não se aplicar, escrever explicitamente "NÃO SE APLICA". Não preencher lacunas com suposições. Não confundir compilação com validação funcional ou operacional.

## Modelo para copiar

```
// ============================================================================
// IDENTIFICACAO
// PROJETO       : <nome do projeto>
// NOME          : <nome completo do indicador>
// ID            : <identificador unico>
// TIPO          : INDICADOR
// VERSAO        : <major.minor.patch>
// LINGUAGEM     : NTSL <versao>
// PLATAFORMA    : <Profit One/Pro/Ultra e build, se conhecido>
// MERCADOS      : <ativos/mercados>
// GRAFICO       : <temporal/atemp./ticks/negocios e configuracao>
// ESTADO        : <EXPERIMENTAL/COMPILACAO PENDENTE/COMPILADO/VALIDADO>
// 
// FINALIDADE
// <o que mede e para que serve>
//
// ENTRADAS / PARAMETROS
// <nome, unidade, faixa valida e padrao>
//
// SAIDAS / PLOTS
// <plot, descricao, unidade e leitura>
//
// DADOS E DEPENDENCIAS
// <series nativas, funcoes e dependencias>
//
// METODO E PREMISSAS
// <formulas, janela, regras e hipoteses>
//
// LIMITACOES / SEGURANCA
// <o que nao mede; nao alegar capacidades inexistentes>
//
// VALIDACAO
// <compilacao, ambiente, testes, evidencias e pendencias>
//
// HISTORICO
// <versao — data — alteracoes>
// ============================================================================ 
```

## Regras de versionamento

- Alteração apenas no cabeçalho/documentação: incrementar PATCH e registrar o impacto como "lógica preservada".
- Correção ou alteração interna sem mudança de interface: incrementar PATCH.
- Mudança de parâmetros, plots ou comportamento compatível: incrementar MINOR.
- Mudança incompatível de interface ou semântica: incrementar MAJOR.
- Nunca apagar o histórico anterior.
- Nunca marcar como compilado, validado ou aprovado sem evidência no Profit.

## Checklist de revisão

- [ ] Cabeçalho é a primeira secção do arquivo.
- [ ] ID é único no repositório.
- [ ] Versão coincide com o inventário e histórico.
- [ ] Parâmetros e plots correspondem ao código real.
- [ ] Séries e funções citadas existem no código.
- [ ] Limitações não escondem hipóteses relevantes.
- [ ] Estado de validação é comprovável.
- [ ] Alteração está registada no histórico.
