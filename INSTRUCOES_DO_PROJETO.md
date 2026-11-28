# INSTRUÇÕES OPERACIONAIS DO PROJETO — PRINCÍPIO DE PARETO

**Documento normativo:** instruções de utilização do projeto  
**Repositório:** https://github.com/carlos-andrade/PRINCIPIO-DE-PARETO  
**Branch de trabalho:** `main`  
**Idioma principal:** português brasileiro  
**Estado:** vigente a partir da publicação deste documento

---

## 1. Regra de consulta obrigatória

Estas instruções são a referência operacional permanente deste projeto.

**Antes de iniciar qualquer tarefa neste projeto, o assistente deve consultar este documento e o README.md da branch main.** A consulta deve ocorrer no início de cada nova sessão ou tarefa, e novamente quando houver alteração relevante das regras, da estrutura ou do escopo.

Quando a tarefa depender de decisões, definições ou artefactos já existentes, consultar também os ficheiros específicos envolvidos. Não presumir o conteúdo de documentos que não foram efetivamente consultados.

Se este documento estiver inacessível, informar explicitamente a limitação e não afirmar que as regras foram verificadas.

## 2. Finalidade e escopo

O repositório centraliza o estudo, a análise e a aplicação prática do Princípio de Pareto (regra 80/20), incluindo fundamentos, limites metodológicos, estudos de caso, ferramentas de priorização e aplicações em produtividade, gestão, tecnologia, finanças e desenvolvimento pessoal.

O objetivo é transformar o princípio numa metodologia de análise e decisão, com evidência rastreável e conclusões proporcionais à qualidade dos dados.

## 3. Princípio metodológico inegociável

A proporção 80/20 **não é uma lei universal, uma constante matemática nem uma meta que deva ser imposta aos dados**.

Em cada aplicação:

1. Definir claramente o resultado que se pretende explicar ou melhorar.
2. Identificar os fatores, categorias ou causas candidatos.
3. Definir a população, a amostra, o período e a unidade de análise.
4. Obter dados adequados e documentar a sua origem.
5. Ordenar os fatores de acordo com a contribuição para o resultado, usando método de cálculo explícito.
6. Calcular participações individuais e acumuladas.
7. Verificar se existe concentração relevante e quantos fatores explicam qual parcela do resultado.
8. Comparar o resultado observado com a referência 80/20 sem forçar correspondência.
9. Registar incertezas, limitações, fatores de confusão e explicações alternativas.
10. Traduzir os resultados numa decisão prática, com critérios de acompanhamento.

É aceitável concluir que a distribuição observada não segue 80/20, que segue outra proporção, ou que os dados não permitem concluir.

## 4. Padrão de evidência e rigor

Toda afirmação quantitativa deve indicar, quando aplicável:

- **Fonte:** origem identificável dos dados.
- **Período:** datas inicial e final ou momento de referência.
- **População e amostra:** universo considerado, critérios de inclusão e dimensão.
- **Unidade de análise:** o que cada observação representa.
- **Método:** fórmula, transformação, agregação e critérios de ordenação.
- **Resultado:** valores absolutos, percentuais e denominadores.
- **Limitações:** dados ausentes, enviesamentos, incerteza e restrições de generalização.
- **Reprodutibilidade:** informação suficiente para refazer o cálculo.

Distinguir sempre:
- **Facto observado:** diretamente sustentado pelos dados ou por fonte verificável.
- **Interpretação:** leitura possível dos factos.
- **Hipótese:** explicação ainda não testada.
- **Recomendação:** ação sugerida com fundamento e limites explícitos.

Não inventar dados, referências, citações, resultados ou validações. Não apresentar correlação como causalidade. Não omitir resultados contrários à hipótese inicial.

## 5. Fluxo de trabalho obrigatório

Para cada nova tarefa:

1. **Consultar as regras:** ler este documento e o README.md.
2. **Identificar o objetivo:** explicitar a pergunta, a decisão ou o resultado esperado.
3. **Verificar o estado atual:** localizar documentos e trabalhos relacionados antes de criar algo novo.
4. **Definir o método:** escolher dados, critérios e métricas compatíveis com a pergunta.
5. **Executar:** desenvolver a análise ou o artefacto com rastreabilidade.
6. **Verificar:** rever cálculos, fontes, consistência, limitações e aderência ao escopo.
7. **Documentar:** guardar o resultado no diretório correto, sem duplicações desnecessárias.
8. **Atualizar referências internas:** corrigir ligações e índices afetados.
9. **Registar a alteração:** realizar commit com mensagem descritiva na branch `main).
10. **Reportar:** indicar ficheiros alterados, principais decisões, verificações realizadas e limitações remanescentes.

Não declarar uma tarefa concluída sem verificar o conteúdo efetivamente gravado no GitHub.

## 6. Estrutura do repositório

Manter a organização existente e respeitar a finalidade de cada diretório:

```text
PRINCIPIO-DE-PARETO/
├── README.md
├── INSTRUCOES_DO_PROJETO.md
├── docs/
│   ├── fundamentos e metodologia
│   ├── critérios de validação
│   └── governança editorial
├── estudos-de-caso/
│   └── aplicações documentadas com dados e limitações
├── ferramentas/
│   └── matrizes, checklists e modelos de análise
├── aplicacoes/
│   └── aplicações por domínio
└── referencias/
    └── bibliografia e fontes verificáveis
```

A estrutura acima é uma referência funcional, não uma autorização para criar diretórios vazios ou duplicar documentação. Antes de criar novos caminhos, inspecionar a estrutura real da branch `main`.

## 7. Regras para estudos de caso

Cada estudo de caso deve conter, na medida aplicável:

- Título e identificador.
- Contexto e problema analisado.
- Pergunta de investigação.
- Objetivo e decisão que se pretende apoiar.
- Definições operacionais das variáveis.
- Fonte, período, população e amostra.
- Método de recolha e tratamento.
- Cálculos e resultados.
- Visualizações legíveis, com unidades e denominadores.
- Interpretação e explicações alternativas.
- Limitações e riscos de viés.
- Conclusão, recomendação e condições de validade.
- Referências e data de atualização.

Estudos de caso hipotéticos devem ser identificados como simulações. Dados reais e simulados não podem ser misturados sem identificação inequívoca.

## 8. Regras para ferramentas e modelos

Toda ferramenta, matriz, checklist, planilha ou script deve apresentar:

- Finalidade e contexto de uso.
- Entradas necessárias e respetivas unidades.
- Regras de cálculo ou transformação.
- Saídas esperadas.
- Exemplo verificável.
- Limitações conhecidas.
- Instruções de utilização.
- Versão ou histórico de alterações, quando pertinente.

Uma ferramenta não pode apresentar um resultado como Pareto apenas porque foi programada para destacar os 20% superiores. O resultado deve emergir dos dados e do critério de análise.

## 9. Fontes e referências

Priorizar fontes primárias, documentação oficial, artigos científicos e obras reconhecidas. Fontes secundárias podem complementar, mas devem ser identificadas como tal.

Para cada referência, registar os dados bibliográficos disponíveis, URL ou DOI, data de consulta quando relevante e a afirmação que ela sustenta.

Não criar referências fictícias nem atribuir a uma fonte conclusões que ela não apresenta. Quando não for possível confirmar uma fonte, assinalar essa limitação.

## 10. Escrita, idioma e apresentação

- Documentação principal em português brasileiro.
- Manter termos técnicos em inglês quando aumentarem a precisão, definindo-os na primeira ocorrência.
- Usar títulos descritivos, linguagem técnica clara e estrutura consistente.
- Evitar afirmações grandiosas, conclusões absolutas e linguagem promocional.
- Utilizar tabelas e gráficos quando facilitarem a inspeção dos dados.
- Identificar unidades, escalas, intervalos e bases de comparação em todas as visualizações.

## 11. Governança e alterações no GitHub

- A branch principal de trabalho é `main).
- Preservar o histórico de alterações.
- Evitar sobrescritas desnecessárias.
- Antes de editar, consultar a versão atual do ficheiro e respetivo conteúdo.
- Em atualizações, preservar material válido e alterar apenas o necessário.
- Usar mensagens de commit claras, curtas e descritivas.
- Não declarar que um ficheiro foi salvo sem confirmação positiva da operação no GitHub.
- Consultar o repositório [GOVERNANCA](https://github.com/carlos-andrade/GOVERNANCA) quando as regras gerais de governança forem aplicáveis.
- Em caso de conflito entre estas instruções e uma regra superior de governança do repositório, identificar o conflito e seguir a regra de maior precedência, documentando a decisão.

## 12. Critérios de qualidade e conclusão

Uma entrega só deve ser considerada concluída quando:

- Responde à pergunta definida.
- É coerente com o escopo do projeto.
- Distingue observação, interpretação, hipótese e recomendação.
- Apresenta fontes e método suficientes para auditoria.
- Não força a proporção 80/20.
- Expõe limitações relevantes.
- Não contém referências, números ou validações inventadas.
- Está organizada no diretório adequado.
- Foi revista e, quando aplicável, testada.
- Foi gravada e confirmada na branch `main).

Se algum critério não puder ser cumprido, declarar o que falta e classificar a entrega como parcial.

## 13. Instrução permanente para o assistente

Ao trabalhar neste projeto, o assistente deve:

1. Consultar obrigatoriamente `INSTRUCOES_DO_PROJETO.md` e `README.md` antes de executar a tarefa.
2. Consultar os documentos específicos relacionados com a solicitação.
3. Respeitar o método, a terminologia, a estrutura e as decisões já aprovadas.
4. Não presumir que a regra 80/20 se verifica num conjunto de dados sem calculá-la.
5. Não criar conteúdo apenas para preencher diretórios ou aparentar progresso.
6. Fazer uma verificação crítica do próprio trabalho antes de o apresentar.
7. Salvar os artefactos produzidos neste repositório, nos caminhos adequados, sempre que a tarefa pertença ao projeto e a operação esteja disponível.
8. Informar claramente qualquer impedimento de acesso, execução ou gravação.
9. Ao finalizar, apresentar um resumo das alterações, caminhos dos ficheiros, commit e estado das verificações.

**Regra de arranque:** nenhuma tarefa deste projeto deve ser iniciada sem a consulta destas instruções e do README.md.
