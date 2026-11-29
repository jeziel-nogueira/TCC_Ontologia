# Proposta de Estrutura do Documento do TCC (Foco em Engenharia de Ontologias)

Este documento apresenta o sumário oficial e o texto-base estruturado da monografia, com foco integral em **Engenharia de Ontologias** aplicada à construção, formalização e validação do Grafo de Conhecimento **ASTBITS** (alinhado à especificação ASTBITS v1 e à base semântica v0.4).

---

## 1. Introdução

O ensino introdutório de programação (CS1) apresenta historicamente elevados índices de dificuldade e evasão, frequentemente associados à lacuna entre o raciocínio algorítmico esperado e a expressão sintática exigida pelas linguagens de programação. Embora ambientes visuais baseados em blocos, como o **iVProg** (integrado ao Moodle via módulo iAssign), reduzam barreiras sintáticas iniciais, o suporte pedagógico automatizado ainda enfrenta um desafio estrutural central: o ***gap* semântico**.

Esse *gap* semântico decorre do fato de que o código-fonte submetido — bem como sua representação em Árvore de Sintaxe Abstrata (AST) — registra apenas estruturas computacionais sintáticas, sem explicitar formalmente quais **Componentes de Conhecimento (KCs)** estão mobilizados, como esses conceitos se relacionam pedagogicamente entre si ou de que maneira eles se vinculam aos requisitos de um problema de programação. Sem uma representação semântica formal intermediária, sistemas tutores tendem a acoplar regras pedagógicas diretamente ao código do analisador ou a cometer equívocos conceituais, como equiparar a mera presença de um bloco sintático ao domínio efetivo de um conceito.

Para endereçar essa lacuna, o objetivo principal deste trabalho é **projetar, formalizar e validar a Ontologia ASTBITS**, um Grafo de Conhecimento em OWL fundamentado em Web Semântica para o domínio de programação introdutória. Como objetivos específicos, o trabalho propõe:
1. Estabelecer a arquitetura ontológica em camadas que separa formalmente domínio pedagógico, tarefa (Q-Matrix) e observação estrutural (`ASTElement → Evidence → KC`);
2. Formalizar em OWL a taxonomia de classes, os axiomas lógicos e a rede de relações epistemológicas (`hasPrerequisite`, `uses`, `specializes`, `belongsToArea`) sobre o núcleo de 22 Componentes de Conhecimento;
3. Elaborar o Dicionário Operacional dos 22 KCs e seu mapeamento concreto de observabilidade estrutural em relação ao esquema JSON da AST gerada pelo ambiente iVProg;
4. Validar formalmente a consistência lógica, a integridade estrutural e a aderência funcional da ontologia por meio de raciocinador lógico (*Reasoner*) e de uma Prova de Conceito (PoC) respondendo às Questões de Competência via *DL Query* e *SPARQL*.

Delimitando explicitamente o escopo da pesquisa conforme a especificação ASTBITS v1, este trabalho **não** aborda a modelagem ou detecção de *misconceptions* (erros conceituais), a estimação probabilística de proficiência (*Student Modeling / Knowledge Tracing*) ou o desenvolvimento do extrator sintático externo.

O trabalho está estruturado da seguinte forma: o Capítulo 2 apresenta a Fundamentação Teórica em Representação do Conhecimento e Modelagem Pedagógica Computacional; o Capítulo 3 detalha a Metodologia de Construção da Ontologia; o Capítulo 4 apresenta a Engenharia da Ontologia ASTBITS; o Capítulo 5 expõe os procedimentos e resultados de Avaliação e Validação; e o Capítulo 6 traz as Considerações Finais.

---

## 2. Fundamentação Teórica

### 2.1. Web Semântica e Grafos de Conhecimento
A Web Semântica propõe a formalização explícita do significado das informações para viabilizar o processamento automatizado e a interoperabilidade entre sistemas. Diferentemente de bancos de dados relacionais orientados a tabelas rígidas, os Grafos de Conhecimento representam entidades e relacionamentos por meio de triplas semânticas (sujeito–predicado–objeto) sobre o modelo RDF (*Resource Description Framework*), permitindo consultas estruturadas, extensibilidade e raciocínio lógico sobre o domínio modelado.

### 2.2. Ontologias, OWL e Lógica de Descrição (DL)
Na Engenharia de Ontologias, uma ontologia computacional é definida formalmente como uma especificação explícita de uma conceitualização compartilhada, frequentemente expressa pela quádrupla $\mathcal{O} = \langle C, R, I, A \rangle$ (Classes, Relações, Instâncias e Axiomas). A linguagem padrão W3C para sua codificação é a *Web Ontology Language* (OWL 2), fundamentada em Lógicas de Descrição (*Description Logics* – DL). A base matemática da DL garante decidibilidade para que motores de inferência (*Reasoners*) verifiquem consistência, satisfatibilidade de classes e inferências taxonômicas ou relacionais (como transitividade e propriedades inversas) sob a Hipótese do Mundo Aberto (OWA).

### 2.3. Engenharia de Ontologias na Educação e Computação
No domínio educacional, ontologias são empregadas para estruturar currículos, pré-requisitos, objetos de aprendizagem e recomendações pedagógicas. Em Computação, essa abordagem permite explicitar a organização epistemológica de conceitos fundamentais de algoritmos e programação (CS1), desacoplando o modelo de domínio da implementação específica de ferramentas de ensino ou linguagens de programação.

### 2.4. Componentes de Conhecimento (KCs), Q-Matrix e AST como Fonte de Evidências
Na modelagem pedagógica computacional, o conhecimento de um domínio é decomposto em **Componentes de Conhecimento (KCs)** — unidades atômicas de habilidade ou conceito mobilizadas na resolução de tarefas. A associação entre exercícios e KCs requeridos é classicamente formalizada pela **Q-Matrix** ($Q_{p,k} \in \{0,1\}$), indicando quais KCs um problema $p$ demanda. Por outro lado, a **Árvore de Sintaxe Abstrata (AST)** produzida a partir do código do estudante fornece representações estruturais observáveis das construções utilizadas. Na arquitetura ASTBITS, a AST atua exclusivamente como fonte de **evidências estruturais** (diretas ou indiretas) vinculadas aos KCs, preservando a distinção rigorosa entre ocorrência sintática e domínio cognitivo.

---

## 3. Metodologia de Construção

### 3.1. O Método *Ontology Development 101* e o Formalismo CRIA
A construção da Ontologia ASTBITS seguiu o processo iterativo proposto por Noy e McGuinness (*Ontology Development 101*), articulado ao formalismo CRIA (Classes, Relações, Instâncias e Axiomas). O processo percorreu sete etapas: (1) delimitação de domínio, escopo e Questões de Competência; (2) análise de reuso de vocabulários e da base preliminar `ASTBITS_KG_v0_4_revisado.owl`; (3) enumeração sistemática de termos; (4) definição da hierarquia de classes em camadas; (5) especificação de propriedades de objeto, propriedades de dados e restrições de domínio/imagem; (6) formalização de axiomas DL (disjunções, transitividade, propriedades inversas, restrições existenciais e distinção de indivíduos); e (7) instanciação de prova de conceito e validação.

### 3.2. Questões de Competência (CQs)
As Questões de Competência (CQs) foram definidas como requisitos funcionais verificáveis da ontologia, orientadas exclusivamente à estrutura semântica do domínio, aos requisitos de tarefas e às evidências estruturais de AST:
* **CQ01 (Pré-requisitos Pedagógicos):** Quais são os KCs pré-requisitos (diretos e transitivos) de um determinado Componente de Conhecimento (por exemplo, `Recursão` ou `Iteração`)?
* **CQ02 (Organização Temática e Especialização):** Quais KCs pertencem a uma dada Área de Conhecimento e quais especializam um conceito mais amplo (como `Sequência`)?
* **CQ03 (Dependência Operacional vs. Pedagógica):** Quais KCs são mobilizados operacionalmente (`uses`) por um conceito sem que isso implique necessariamente precedência pedagógica obrigatória (`hasPrerequisite`)?
* **CQ04 (Requisitos de Tarefa / Q-Matrix):** Quais KCs são requeridos por um determinado `ProgrammingProblem`?
* **CQ05 (Rastreabilidade de Evidências AST):** Dada uma `CodeSubmission` originada no iVProg, quais elementos sintáticos (`ASTElement`) foram observados e para quais KCs eles geram `Evidence`?
* **CQ06 (Cobertura Estrutural da Submissão):** Comparando os KCs requeridos por um `ProgrammingProblem` com os KCs evidenciados em uma `CodeSubmission`, quais KCs esperados apresentaram evidência estrutural e quais não foram evidenciados pela AST?

### 3.3. Ferramental Utilizado
A modelagem e a inspeção da ontologia foram conduzidas no **Protégé Desktop** (serialização padrão W3C RDF/XML), garantindo controle determinístico sobre os identificadores de recursos (URIs limpas sob o namespace `https://w3id.org/astbits/ontology#`, sem poluição por UUIDs gerados automaticamente em editores em nuvem) e integração nativa com o raciocinador lógico **HermiT** (e Pellet) e com a aba de consultas **DL Query** / **SPARQL Query**.

---

## 4. Engenharia da Ontologia ASTBITS (O Núcleo do Trabalho)

### 4.1. Escopo, Domínio e Princípios Arquiteturais
A Ontologia ASTBITS v1.0 cobre o núcleo conceitual de programação introdutória (CS1) de forma multilinguagem na camada de domínio, com especialização da camada de elementos AST aderente ao esquema JSON do ambiente visual **iVProg**. Sua engenharia fundamenta-se em três princípios arquiteturais formais:
* **`AST ≠ KC`:** nós sintáticos não se confundem com componentes de conhecimento;
* **`Evidência de KC ≠ Domínio do KC`:** a camada `Evidence` media a relação entre `ASTElement` e `KnowledgeComponent`, evitando inferências indevidas de proficiência;
* **`Grafo de Conhecimento ≠ Modelo de Proficiência`:** o grafo provê estrutura semântica estável para consumo por modelos externos de *Knowledge Tracing*.

### 4.2. Arquitetura em Camadas e Hierarquia de Classes
Para evitar a confusão entre hierarquia ontológica (`rdfs:subClassOf`) e agrupamento temático, a ontologia organiza suas classes de topo em quatro camadas disjuntas:
* **Camada 1 — Domínio:** `KnowledgeArea` e `KnowledgeComponent`. Uma decisão ontológica central é modelar as 7 áreas temáticas e os 22 KCs como **indivíduos** (`owl:NamedIndividual`), e não como subclasses, viabilizando a vinculação direta entre problemas, evidências e conceitos sem metamodelagem complexa (*punning*).
* **Camada 2 — Tarefa:** `ProgrammingProblem`, compatível com a representação binária de Q-Matrix.
* **Camada 3 — Observação:** `CodeSubmission`, `Evidence` e `ASTElement` (esta última especializada em subclasses disjuntas alinhadas aos blocos estruturais do iVProg: `FunctionNode`, `VariableDeclarationNode`, `AttrNode`, `ExpressionNode`, `IfNode`, `WhileNode`, `ForNode`, `ReadNode`, `WriteNode` e `FunctionCallNode`).
* **Camada 4 — Interface com Aprendiz:** `Student`, provendo ponto de ancoragem mínimo para submissões sem incorporar métricas de proficiência.

### 4.3. Propriedades, Relações Epistemológicas e Axiomas OWL
O vocabulário relacional preserva integralmente a curadoria par a par dos 22 KCs (231 pares revisados) herdada da versão `v0.4`, mantendo apenas relações semanticamente distintas e eliminando relações redundantes ou fracas (`requires`, `relatedTo`):
* **Relações intra-domínio:** `belongsToArea`, `hasPrerequisite` (transitiva, com inversa `isPrerequisiteOf`), `uses` (explicitamente não-transitiva, distinguindo mobilização operacional de dependência pedagógica) e `specializes` (transitiva, com inversa `isSpecializedBy`).
* **Relações inter-camadas:** `requiresKC` (`ProgrammingProblem → KC`), `makesSubmission` (`Student → CodeSubmission`), `solves` (`CodeSubmission → ProgrammingProblem`), `containsASTElement` (`CodeSubmission → ASTElement`), `generatesEvidence` (`ASTElement → Evidence`), `providesEvidenceFor` (`Evidence → KC`, com inversa `hasEvidence`) e `derivedFrom` (`Evidence → CodeSubmission`).
* **Axiomatização Formal:** declaração de disjunção mútua (`owl:AllDisjointClasses`) entre as classes de topo e entre as subclasses de `ASTElement`, declaração de indivíduos distintos (`owl:AllDifferent`) para KCs e áreas, e restrições existenciais (`owl:Restriction`) garantindo a integridade estrutural de `KnowledgeComponent` e `Evidence`.

### 4.4. Dicionário Operacional dos 22 KCs
Consolidando o passo metodológico previsto na especificação ASTBITS v1, cada um dos 22 KCs distribuídos nas 7 áreas de conhecimento (`Algoritmos`, `Controle de Fluxo`, `Dados e Expressões`, `Entrada e Saída`, `Estruturas de Dados`, `Modularização` e `Recursão`) é documentado operacionalmente em cinco dimensões: (1) definição operacional, (2) caracterização de evidência positiva, (3) estruturas AST correspondentes no iVProg, (4) relações epistemológicas (`hasPrerequisite`, `uses`, `specializes`) e (5) limitações do que a AST não é capaz de comprovar isoladamente.

### 4.5. Mapeamento `AST (iVProg) ↔ Evidence ↔ KC` e Observabilidade Estrutural
A ontologia integra o esquema real de serialização JSON do iVProg (dicionário `vars`, array `functions`, blocos `read`, `write`, `attr`, `if`, `while`, `for` e sub-árvores `exp`) à camada `ASTElement → Evidence → KnowledgeComponent`. Além do mapeamento sintático, cada KC recebe classificação explícita de **observabilidade AST** (`direta`, `indireta` ou `baixa`), documentando a assimetria natural entre construtos de forte assinatura sintática (como `Condicional`, `Iteração` e `Atribuição`) e conceitos de alto nível ou dependentes de contexto (como `Conceito de algoritmo`, `Estado do programa` e `Abstração`).

---

## 5. Avaliação e Validação da Ontologia

### 5.1. Validação Formal de Consistência e Satisfatibilidade
A ontologia `ASTBITS_KG_v1_0.owl` foi submetida a verificação lógica formal no **Protégé Desktop** utilizando o raciocinador **HermiT 1.4.3.456**.

Um achado relevante durante o ciclo de validação foi a detecção, pelo próprio HermiT, de uma inconsistência de tipagem OWL 2 herdada da versão preliminar `v0.4`: a propriedade de dados `astbits:genericHint` possuía `rdfs:range xsd:string`, enquanto seus valores nos 22 KCs carregavam a tag de idioma `xml:lang="pt"`. No padrão OWL 2 / RDF 1.1, literais com tag de idioma são tipados como `rdf:langString`, datatype formalmente disjunto de `xsd:string`, o que levava o raciocinador a inferir inconsistência (`owl:Thing ⊑ owl:Nothing`). A correção — removendo `xml:lang="pt"` dos 22 literais de `genericHint` e preservando-o exclusivamente em propriedades de anotação (`rdfs:label` e `rdfs:comment`) — restabeleceu a **consistência global do modelo** e a **satisfatibilidade de todas as 18 classes** sob os axiomas de disjunção mútua (`owl:AllDisjointClasses`) e distinção de indivíduos (`owl:AllDifferent`).

As métricas finais da ontologia validada no Protégé (*Ontology metrics*) encontram-se consolidadas abaixo:

| Métrica OWL (`ASTBITS_KG_v1_0.owl`) | Valor Verificado |
| :--- | :---: |
| Total de Axiomas (*Axiom*) | **455** |
| Axiomas Lógicos (*Logical axiom count*) | **225** |
| Axiomas de Declaração (*Declaration axioms*) | **83** |
| Classes (*Class count*) | **18** (7 de topo + 11 subclasses `ASTElement`) |
| Propriedades de Objeto (*Object property count*) | **15** (11 diretas + 4 inversas) |
| Propriedades de Dados (*Data property count*) | **6** |
| Indivíduos (*Individual count*) | **44** (7 Áreas + 22 KCs + 15 indivíduos da PoC) |
| Axiomas `SubClassOf` / `DisjointClasses` | **15** / **2** |
| Propriedades Inversas / Transitivas | **4** / **4** |

### 5.2. Validação Estrutural do Grafo Pedagógico
Complementarmente ao raciocinador, realizou-se auditoria estrutural automatizada sobre o artefato RDF/XML `ASTBITS_KG_v1_0.owl` em comparação direta com a base congelada `ASTBITS_KG_v0_4_revisado.owl`:
* **Preservação integral da Camada 1:** confirmou-se equivalência de 100% para os 22 KCs, as 7 `KnowledgeArea` e todas as **48 arestas** curadas na v0.4 (`belongsToArea`, `hasPrerequisite`, `uses` e `specializes`).
* **Aciclicidade (DAG):** comprovou-se que tanto `hasPrerequisite` (**10 arestas**) quanto `specializes` (**4 arestas**) formam grafos dirigidos acíclicos (DAGs), assegurando ordenação pedagógica livre de circularidade.
* **Integridade de URIs e metadados:** todos os **83 URIs** referenciados sob o namespace `https://w3id.org/astbits/ontology#` estão formalmente declarados (zero URIs órfãos ou UUIDs residuais), todos os 22 KCs possuem `kcId`, `rdfs:comment` (definição operacional), `astObservability` e `genericHint` revisado (sem placeholders), e todas as restrições existenciais em `KnowledgeComponent`, `Evidence` e `CodeSubmission` estão satisfeitas.
* **Compatibilidade com Q-Matrix:** a propriedade `requiresKC` projeta diretamente uma matriz binária $Q_{p,k} \in \{0,1\}$ consumível por modelos externos.

### 5.3. Prova de Conceito (PoC) e Resposta às Questões de Competência
Para validar a aderência funcional do modelo, instanciou-se um cenário completo baseado no esquema JSON real do iVProg ([ivprog_ast_schema.md](02_Metodologia_e_Modelagem/ivprog_ast_schema.md)): o exercício `Problema_MediaNota` requerendo 7 KCs (`KC_CF_03`, `KC_DE_01`, `KC_DE_02`, `KC_DE_03`, `KC_DE_05`, `KC_ES_01`, `KC_ES_02`), e a submissão `Submissao_01` (de `Estudante_01`) contendo 6 nós AST (`FunctionNode`, `VariableDeclarationNode`, `ReadNode`, `IfNode`, `ExpressionNode`, `WriteNode`) e 6 instâncias de `Evidence`.

As inferências do HermiT e as consultas **DL Query** / **SPARQL** responderam integralmente às seis Questões de Competência:
* **Inferências automáticas verificadas no HermiT:** em `astbits:KC_REC_01` (*Recursão*), além dos pré-requisitos assertados (`KC_CF_03`, `KC_MOD_01`), o raciocinador deduziu automaticamente os pré-requisitos transitivos **`KC_CF_02`** (*Fluxo de controle*) e **`KC_ALG_01`** (*Conceito de algoritmo*); em `astbits:AREA_ALG`, inferiu automaticamente a propriedade inversa `astbits:hasKnowledgeComponent astbits:KC_ALG_01`.
* **CQ01 (Pré-requisitos transitivos via DL Query):** `astbits:isPrerequisiteOf value astbits:KC_REC_01` retornou exatamente as 4 instâncias esperadas (`KC_ALG_01`, `KC_CF_02`, `KC_CF_03`, `KC_MOD_01`).
* **CQ02 (Área temática e especialização):** recuperou os 5 KCs de `AREA_ED`, distinguindo os 4 que especializam `KC_ED_01` (`KC_ED_02`, `KC_ED_03`, `KC_ED_04`, `KC_ED_05`).
* **CQ03 (`uses` vs. `hasPrerequisite`):** evidenciou que `KC_CF_04` (*Iteração*) mobiliza operacionalmente `KC_DE_03` (*Expressão*) via `uses` sem torná-lo pré-requisito transitivo.
* **CQ04 (Projeção Q-Matrix):** recuperou os 7 KCs requeridos por `Problema_MediaNota` com seus respectivos níveis de `astObservability`.
* **CQ05 (Rastreabilidade `Submissão → AST → Evidência → KC`):** rastreou as 6 evidências estruturais de `Submissao_01` vinculadas aos seus respectivos nós AST e KCs (`KC_CF_03`, `KC_DE_01`, `KC_DE_02`, `KC_DE_03`, `KC_ES_01`, `KC_ES_02`).
* **CQ06 (Cobertura estrutural frente à Q-Matrix):** identificou objetivamente `KC_DE_05` (*Atribuição*) como o único KC requerido por `Problema_MediaNota` sem evidência estrutural observada em `Submissao_01` — sem atribuir *misconception* ou ausência de domínio ao aprendiz.

---

## 6. Considerações Finais

### 6.1. Contribuições do Modelo ASTBITS v1.0
Este trabalho entrega um artefato ontológico formal (`ASTBITS_KG_v1_0.owl`), consistente sob o raciocinador HermiT (455 axiomas, 225 lógicos, 18 classes e 44 indivíduos) e aderente aos padrões W3C para o domínio de programação introdutória. Ao evoluir o núcleo preliminar v0.4 — preservando integralmente suas 48 relações curadas e corrigindo a inconsistência de datatypes OWL 2 detectada em `genericHint` — para uma arquitetura em camadas axiomatizada e conectada ao esquema real da AST do iVProg, o trabalho fornece uma fundação semântica rigorosa que preserva a separação entre estrutura sintática, evidência observacional e proficiência do aprendiz.

### 6.2. Limitações Explícitas
Em coerência com a especificação ASTBITS v1, o artefato não realiza detecção ou classificação de *misconceptions*, não infere proficiência ou domínio conceitual apenas a partir da AST, não substitui testes funcionais em tempo de execução e não modela a evolução temporal de aprendizagem de forma autônoma. Além disso, KCs de observabilidade indireta ou baixa dependem de sinais complementares (histórico de submissões e resultados de casos de teste) externos à ontologia.

### 6.3. Trabalhos Futuros
Como desdobramentos diretos desta base ontológica, destacam-se: (1) o desenvolvimento do extrator/parser externo responsável por converter automaticamente submissões JSON do Moodle/iAssign em instâncias `CodeSubmission`, `ASTElement` e `Evidence` na ontologia (ex.: via `Owlready2` ou `Apache Jena`); (2) a integração da saída estruturada de evidências por KC com algoritmos de *Student Modeling / Knowledge Tracing* (como BKT ou DKT); (3) a validação empírica da transitividade pedagógica de `hasPrerequisite` com dados reais de turmas CS1; e (4) a eventual extensão modular do grafo com novos KCs (como *Busca* e *Ordenação*) ou módulos futuros de diagnóstico pedagógico.

---

## Referências
*(Noy & McGuinness, 2001; Studer et al., 1998; Maurício B. Almeida; Tese do Prof. Rodrigo O. R. Hagstrom; W3C OWL 2 / RDF / SPARQL; Keuning et al., 2018; RSLs em `01_Fundamentacao_Teorica/Artigos/`).*
