# PRINCÍPIO DE PARETO

Repositório central de estudo, aplicação prática e documentação do Princípio de Pareto (regra 80/20), incluindo fundamentos, limites metodológicos, estudos de caso, ferramentas de priorização e aplicações em produtividade, gestão, tecnologia, finanças e desenvolvimento pessoal.

## Objetivo

Transformar o princípio numa metodologia de análise e decisão, distinguindo evidência quantitativa de heurísticas simplificadoras. A proporção 80/20 é uma observação recorrente em determinados sistemas, não uma lei universal nem uma constante que deva ser imposta aos dados.

## Estrutura

- `docs/`: fundamentos, método, critérios de validação e governança editorial.
- `estudos-de-caso/`: aplicações documentadas com dados, contexto e limitações.
- `ferramentas/`: matrizes, checklists, modelos e instrumentos de priorização.
- `aplicacoes/`: aplicação por domínio.
- `referencias/`: bibliografia e fontes verificáveis.
- `NTSL/`: diretório exclusivo para fontes NTSL, organizados por tipo e acompanhados de roteiros de validação.

## Regra de evidência

Toda afirmação quantitativa deve indicar fonte, período, população/amostra, método de cálculo e limitações, quando aplicável. Não presumir que 20% dos fatores produzem exatamente 80% dos resultados.

## Idioma e padrão

Documentação principal em português brasileiro. Manter termos técnicos em inglês quando isso melhorar a precisão, definindo-os na primeira ocorrência.

## Governança

Consultar [GOVERNANCA](https://github.com/carlos-andrade/GOVERNANCA) quando aplicável. Preservar histórico, evitar sobrescritas desnecessárias e manter as alterações na branch principal (`main`), conforme orientação do projeto.

## Aplicação financeira — Pareto Flow

- [Manual técnico HTML/CSS — PARETO FLOW V1](docs/MANUAL_PARETO_FLOW_V1.html)

Aplicação exploratória do Princípio de Pareto ao fluxo de mercado, com foco em WINFUT e WDOFUT:

- [Especificação técnica V1](docs/PARETO_FLOW_ESPECIFICACAO_TECNICA_V1.md)
- [Especificação técnica V2 — concentração tripla](docs/PARETO_FLOW_ESPECIFICACAO_TECNICA_V2.md)
- [Arquitetura V1](docs/PARETO_FLOW_ARQUITETURA_V1.md)
- [Estudo aplicado ao mercado futuro](aplicacoes/PARETO_FLOW_MERCADO_FUTURO.md)
- [Diretório exclusivo de código NTSL](NTSL/README.md)
- [Padrão obrigatório de cabeçalho dos indicadores NTSL](docs/PADRAO_CABECALHO_INDICADORES_NTSL.md)
- [Protótipo temporal NTSL V1](NTSL/INDICADORES/PARETO_FLOW_V1_PROTOTIPO.ntsl)
- [Indicador NTSL V2 — concentração tripla](NTSL/INDICADORES/PARETO_FLOW_V2_CONCENTRACAO_TRIPLA.ntsl)
- [Roteiro de validação V2](NTSL/TESTES/ROTEIRO_VALIDACAO_PARETO_FLOW_V2.md)
- [Auditoria matemática V2 — WINFUT e WDOFUT](NTSL/TESTES/AUDITORIA_MATEMATICA_PARETO_FLOW_V2.md)
- [Indicador de Volume Financeiro V1](NTSL/INDICADORES/VOLUME_FINANCEIRO_V1.ntsl)
- [Indicador Média Móvel Diária V1](NTSL/INDICADORES/MM_DIARIA_V1.ntsl)
- [Indicador MEF Diária V1 — OHLC4 ponderado por contratos](NTSL/INDICADORES/MEF_DIARIA_V1.ntsl)
- [Especificação técnica MEF Diária V1](docs/MEF_DIARIA_ESPECIFICACAO_V1.md)
- [Roteiro de validação MEF Diária V1](NTSL/TESTES/ROTEIRO_VALIDACAO_MEF_DIARIA_V1.md)
- [Especificação da Média Móvel Diária V1](docs/MM_DIARIA_ESPECIFICACAO_V1.md)
- [Roteiro de validação da Média Móvel Diária V1](NTSL/TESTES/ROTEIRO_VALIDACAO_MM_DIARIA_V1.md)
- [Especificação do Volume Financeiro V1](docs/VOLUME_FINANCEIRO_ESPECIFICACAO_V1.md)
- [Roteiro de validação do Volume Financeiro V1](NTSL/TESTES/ROTEIRO_VALIDACAO_VOLUME_FINANCEIRO_V1.md)
- [Roteiro de validação Pareto Flow V1](NTSL/TESTES/ROTEIRO_VALIDACAO_PARETO_FLOW_V1.md)

O indicador de volume financeiro utiliza a série nativa `Volume` do NTSL e compara cada candle com uma média aritmética móvel. A compilação e a validação funcional no Profit One permanecem pendentes. O Pareto Flow continua experimental; a análise por preço real depende de fonte de dados compatível. Não presumir aderência à proporção 80/20.
