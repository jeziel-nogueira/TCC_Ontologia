# Engenharia da Ontologia ASTBITS: Um Grafo de Conhecimento para Representação de Domínio e Evidências Estruturais de AST no Ensino Introdutório de Programação

> **Status do Manuscrito:** Primeira versão integral concluída e ilustrada (elementos pré-textuais, Capítulos 1 a 6 com Figuras 4.1, 4.2, 5.1, 5.2 e 5.3 vinculadas, Referências ABNT e Glossário).

---

## Resumo

O ensino introdutório de programação (CS1) enfrenta desafios persistentes relacionados à construção de modelos mentais algorítmicos, frequentemente agravados pelo *gap* semântico entre as Árvores de Sintaxe Abstrata (ASTs) extraídas dos códigos submetidos pelos estudantes e os conceitos pedagógicos mobilizados na resolução de exercícios. Este trabalho tem como objetivo projetar, formalizar e validar a **Ontologia ASTBITS v1.0**, um Grafo de Conhecimento em *Web Ontology Language* (OWL 2 DL) voltado à representação semântica do domínio de programação introdutória e de evidências estruturais alinhadas ao esquema JSON da AST do ambiente visual **iVProg** (integrado ao Moodle via iAssign). Adotou-se o roteiro metodológico *Ontology Development 101* articulado ao formalismo CRIA, partindo do núcleo semântico preliminar `v0.4` (22 Componentes de Conhecimento, 7 Áreas de Conhecimento e 48 relações epistemológicas revisadas par a par) e evoluindo-o para uma arquitetura em quatro camadas — Domínio, Tarefa (*Q-Matrix*), Observação (`CodeSubmission`, `ASTElement`, `Evidence`) e Interface com Aprendiz (`Student`) — ancorada nos princípios arquiteturais $\text{AST} \neq \text{KC}$, $\text{Evidência} \neq \text{Domínio}$ e $\text{Grafo} \neq \text{Proficiência}$, excluindo explicitamente a modelagem de *misconceptions* e de proficiência discente. Como resultados, elaborou-se o Dicionário Operacional completo dos 22 KCs, mapeados a 11 subclasses disjuntas de `ASTElement` e classificados quanto à observabilidade estrutural (40,9% direta, 13,6% direta/indireta, 40,9% indireta e 4,5% baixa), e formalizou-se o artefato `ASTBITS_KG_v1_0.owl` (455 axiomas assertados — 495 com inferências —, 225 axiomas lógicos assertados, 18 classes, 15 propriedades de objeto, 6 propriedades de dados e 44 indivíduos). A validação no Protégé Desktop 5.6.9 com o raciocinador HermiT 1.4.3.456 (executada em 543 ms) — após saneamento de um conflito de datatypes OWL 2 herdado da `v0.4` (`rdf:langString` *versus* `xsd:string` em `genericHint`) — comprovou consistência global e satisfatibilidade plena; a auditoria estrutural confirmou aciclicidade (DAG) e integridade de 83/83 IRIs; e a Prova de Conceito atendeu integralmente às seis Questões de Competência (CQ01–CQ06) via *DL Query* e *SPARQL*. Conclui-se que a ontologia fornece uma base semântica formal, consistente e desacoplada para sustentar futuros extratores automatizados e modelos de *Student Modeling*.

**Palavras-chave:** Engenharia de Ontologias. Grafos de Conhecimento. Web Semântica. OWL 2. Ensino Introdutório de Programação. Árvore de Sintaxe Abstrata. iVProg.

---

## Abstract

Introductory programming education (CS1) faces persistent challenges related to building algorithmic mental models, often compounded by the semantic gap between Abstract Syntax Trees (ASTs) extracted from student code submissions and the pedagogical concepts mobilized during problem solving. This thesis aims to design, formalize, and validate the **ASTBITS v1.0 Ontology**, a Web Ontology Language (OWL 2 DL) Knowledge Graph for the semantic representation of the introductory programming domain and structural evidence aligned with the JSON AST schema of the **iVProg** visual programming environment (integrated with Moodle via iAssign). The study follows the *Ontology Development 101* methodology combined with the CRIA formalism, building upon the preliminary `v0.4` semantic core (22 Knowledge Components, 7 Knowledge Areas, and 48 pairwise-reviewed epistemological relations) and extending it into a four-layer architecture — Domain, Task (*Q-Matrix*), Observation (`CodeSubmission`, `ASTElement`, `Evidence`), and Learner Interface (`Student`) — grounded in the architectural principles $\text{AST} \neq \text{KC}$, $\text{Evidence} \neq \text{Mastery}$, and $\text{Knowledge Graph} \neq \text{Proficiency Model}$, explicitly excluding misconception modeling and student proficiency estimation. As outcomes, a complete Operational Dictionary of the 22 KCs was developed, mapped onto 11 disjoint `ASTElement` subclasses and classified by structural observability (40.9% direct, 13.6% direct/indirect, 40.9% indirect, and 4.5% low), culminating in the `ASTBITS_KG_v1_0.owl` artifact (455 asserted axioms — 495 with inferences —, 225 asserted logical axioms, 18 classes, 15 object properties, 6 data properties, and 44 individuals). Validation in Protégé Desktop 5.6.9 using the HermiT 1.4.3.456 reasoner (completed in 543 ms) — after resolving an OWL 2 datatype conflict inherited from `v0.4` (`rdf:langString` versus `xsd:string` on `genericHint`) — confirmed global consistency and full class satisfiability; automated structural auditing verified acyclicity (DAG) and integrity across all 83/83 IRIs; and a Proof of Concept satisfied all six Competency Questions (CQ01–CQ06) through DL Query and SPARQL. The results demonstrate that the ontology provides a formal, consistent, and decoupled semantic foundation to support future automated AST extractors and Student Modeling components.

**Keywords:** Ontology Engineering. Knowledge Graphs. Semantic Web. OWL 2. Introductory Programming Education. Abstract Syntax Tree. iVProg.

---

## Lista de Abreviaturas e Siglas

| Sigla | Forma por Extenso |
| :--- | :--- |
| **ABNT** | Associação Brasileira de Normas Técnicas |
| **ABox** | *Assertional Box* (Caixa de Asserções sobre Indivíduos) |
| **AST** | *Abstract Syntax Tree* (Árvore de Sintaxe Abstrata) |
| **ASTBITS** | *AST-Based Intelligent Tutoring System* (Grafo de Conhecimento ASTBITS) |
| **BKT** | *Bayesian Knowledge Tracing* |
| **BNCC** | Base Nacional Comum Curricular |
| **CQ** | *Competency Question* (Questão de Competência) |
| **CRIA** | Classes, Relações, Instâncias e Axiomas |
| **CS1** | *Computer Science 1* (Disciplina Introdutória de Programação) |
| **CWA** | *Closed World Assumption* (Hipótese do Mundo Fechado) |
| **DAG** | *Directed Acyclic Graph* (Grafo Dirigido Acíclico) |
| **DKT** | *Deep Knowledge Tracing* |
| **DL** | *Description Logics* (Lógicas de Descrição) |
| **FIFO** | *First-In, First-Out* |
| **IRI** | *Internationalized Resource Identifier* |
| **iVProg** | *Interactive Visual Programming* |
| **JSON** | *JavaScript Object Notation* |
| **KC** | *Knowledge Component* (Componente de Conhecimento) |
| **KG** | *Knowledge Graph* (Grafo de Conhecimento) |
| **KLI** | *Knowledge-Learning-Instruction* |
| **LIFO** | *Last-In, First-Out* |
| **LInE-USP** | Laboratório de Informática na Educação da Universidade de São Paulo |
| **OWA** | *Open World Assumption* (Hipótese do Mundo Aberto) |
| **OWL** | *Web Ontology Language* |
| **PoC** | *Proof of Concept* (Prova de Conceito) |
| **RDF** | *Resource Description Framework* |
| **RDFS** | *Resource Description Framework Schema* |
| **SPARQL** | *SPARQL Protocol and RDF Query Language* |
| **STI** | Sistema Tutor Inteligente |
| **SWRL** | *Semantic Web Rule Language* |
| **TBox** | *Terminological Box* (Caixa Terminológica / Esquema de Classes e Propriedades) |
| **UNA** | *Unique Name Assumption* (Hipótese do Nome Único) |
| **URI** | *Uniform Resource Identifier* |
| **UUID** | *Universally Unique Identifier* |
| **W3C** | *World Wide Web Consortium* |
| **XML** | *Extensible Markup Language* |
| **XSD** | *XML Schema Definition* |

---

## 1. Introdução

### 1.1. Contextualização

O ensino introdutório de programação de computadores — frequentemente denominado na literatura internacional de currículo CS1 (*Computer Science 1*) — constitui historicamente uma das disciplinas com maiores índices de dificuldade, retenção e evasão nos cursos de Computação e áreas correlatas. Conforme demonstram estudos seminais da área, aprender a programar não se reduz à memorização de regras gramaticais de uma linguagem, exigindo a construção gradual de modelos mentais abstratos capazes de articular representação de estado, fluxo de controle, decomposição modular e estratégias sistemáticas de resolução de problemas (DU BOULAY, 1986; ROBINS; ROUNTREE; ROUNTREE, 2003).

Com o intuito de mitigar as barreiras sintáticas iniciais impostas por linguagens textuais tradicionais, diversos ambientes visuais de programação têm sido adotados em disciplinas introdutórias. Dentre essas iniciativas destaca-se o **iVProg** (*Interactive Visual Programming*), desenvolvido no âmbito do Laboratório de Informática na Educação (LInE-USP) e integrado ao ambiente virtual de aprendizagem Moodle por meio do módulo **iAssign** (iTarefa). No iVProg, o estudante constrói algoritmos por meio da composição de blocos visuais estruturados — tais como declaração de variáveis, leitura, escrita, atribuição, condicionais e laços —, cujo programa resultante é serializado em formato JSON como uma **Árvore de Sintaxe Abstrata (AST)** persistida na base de dados do ambiente educacional.

Paralelamente à difusão de ambientes visuais e de sistemas automatizados de avaliação de programação, observa-se uma busca crescente por plataformas educacionais e Sistemas Tutores Inteligentes (STI) capazes de oferecer suporte pedagógico contextualizado e escalável (KEUNING; HEEREN; JEURING, 2018; FRANKFORD et al., 2025). Entretanto, a viabilidade de qualquer arquitetura de suporte adaptativo depende diretamente da qualidade da representação formal do conhecimento de domínio sobre a qual o sistema opera (MIZOGUCHI; BOURDEAU, 2000; SOSNOVSKY; DICHEVA, 2010).

### 1.2. Problema de Pesquisa

Embora a análise automática de programas baseada em casos de teste (entrada e saída esperada) seja eficaz para verificar a conformidade funcional de uma submissão, ela oferece visibilidade limitada sobre a organização conceitual subjacente ao código produzido pelo estudante. Por outro lado, mesmo quando a estrutura sintática do programa é extraída por meio de uma AST — como ocorre no payload JSON gerado pelo iVProg —, persiste um obstáculo fundamental conhecido como ***gap* semântico**.

O *gap* semântico manifesta-se em duas dimensões interdependentes. Em primeiro lugar, uma AST descreve apenas construtos sintáticos concretos (por exemplo, um nó do tipo `if`, `while` ou `attr`), mas não explicita formalmente a quais **Componentes de Conhecimento (KCs)** pedagógicos esses elementos correspondem, nem quais relações de pré-requisito, utilização operacional ou especialização conectam esses conceitos no domínio da programação. Em segundo lugar, quando essa ponte semântica é implementada de maneira *ad hoc* diretamente no código imperativo de analisadores ou extratores, geram-se alto acoplamento à linguagem-alvo, baixa manutenibilidade e riscos conceituais graves — entre eles, o equívoco de interpretar a mera ocorrência sintática de um bloco na AST como prova de domínio conceitual pelo estudante.

Diante desse cenário, emerge a seguinte **questão de pesquisa**: *como projetar, formalizar e validar uma ontologia em OWL que estruture semanticamente o domínio de programação introdutória (CS1) e conecte requisitos de problemas e evidências estruturais extraídas de ASTs do ambiente iVProg, preservando rigorosamente a separação entre estrutura sintática, evidência observacional e proficiência do aprendiz?*

### 1.3. Objetivos

#### 1.3.1. Objetivo Geral

Projetar, formalizar e validar a **Ontologia ASTBITS (v1.0)** — um Grafo de Conhecimento em *Web Ontology Language* (OWL 2) para o domínio de programação introdutória — evoluindo o núcleo semântico preliminar multilinguagem (`v0.4`) para uma arquitetura em camadas que integra domínio pedagógico, requisitos de tarefas (Q-Matrix) e evidências estruturais alinhadas ao esquema AST do ambiente iVProg.

#### 1.3.2. Objetivos Específicos

Para alcançar o objetivo geral, estabelecem-se quatro objetivos específicos:

1. **Estruturar a arquitetura ontológica em camadas**, formalizando em OWL 2 a separação entre Domínio (`KnowledgeArea`, `KnowledgeComponent`), Tarefa (`ProgrammingProblem`), Observação (`CodeSubmission`, `ASTElement`, `Evidence`) e interface com Aprendiz (`Student`), ancorada nos princípios arquiteturais `AST ≠ KC`, `Evidência de KC ≠ Domínio do KC` e `Grafo de Conhecimento ≠ Modelo de Proficiência`;
2. **Consolidar e axiomatizar o núcleo semântico de domínio**, preservando integralmente a revisão par a par dos 22 Componentes de Conhecimento e suas 48 relações epistemológicas (`belongsToArea`, `hasPrerequisite`, `uses` e `specializes`) e enriquecendo o artefato com disjunções de classes, propriedades inversas, restrições existenciais, distinção de indivíduos e metadados formais;
3. **Elaborar o Dicionário Operacional completo dos 22 KCs** e o mapeamento estrutural correspondente ao esquema JSON da AST do iVProg, classificando explicitamente o grau de observabilidade estrutural de cada conceito (`direta`, `direta/indireta`, `indireta` e `baixa`) e as limitações da análise puramente sintática;
4. **Validar formal, estrutural e funcionalmente a ontologia resultante**, comprovando consistência lógica e satisfatibilidade por meio de raciocinador (*Reasoner* HermiT), aciclicidade do grafo pedagógico e atendimento a seis Questões de Competência (CQ01–CQ06) sobre uma Prova de Conceito (PoC) consultada via *DL Query* e *SPARQL*.

### 1.4. Delimitação de Escopo

Em estrita conformidade com a especificação arquitetural **ASTBITS v1**, este trabalho concentra-se exclusivamente na **Engenharia da Ontologia** (camada de representação do conhecimento), estabelecendo fronteiras explícitas quanto ao que **não** compõe o escopo da pesquisa:

* **Exclusão de *misconceptions* (erros conceituais):** A ontologia não modela classes, propriedades ou regras de inferência (como *Semantic Web Rule Language* – SWRL) destinadas ao diagnóstico automático de erros conceituais ou modelos mentais incorretos dos estudantes;
* **Exclusão do modelo de proficiência (*Student Modeling / Knowledge Tracing*):** A ontologia organiza o domínio e registra evidências estruturais observáveis, mas não estima nem armazena probabilidades de domínio ou notas do estudante;
* **Exclusão de componentes de infraestrutura externa:** Não fazem parte dos entregáveis deste trabalho o desenvolvimento do parser/extrator automatizado em Python ou Java para leitura da base do Moodle, alterações no ambiente iVProg ou construção de interfaces de feedback no Moodle;
* **Exclusão de análise dinâmica em tempo de execução:** O modelo opera sobre a representação estrutural estática de submissões e não substitui testes funcionais ou compiladores.

### 1.5. Justificativa

A relevância deste trabalho sustenta-se em três dimensões. Sob a perspectiva **científica**, investigações recentes de revisão sistemática apontam forte crescimento no uso de Grafos de Conhecimento e ontologias em ambientes educacionais (RAHAYU; FERDIANA; KUSUMAWARDANI, 2022; ABU-SALIH; ALOTAIBI, 2024; JAHN; CAVALHEIRO, 2025), mas destacam desafios recorrentes ligados à padronização semântica, ao reuso de modelos e à articulação rigorosa entre evidências de artefatos de código e conceitos curriculares.

Sob a perspectiva **arquitetural e de engenharia de software**, formalizar o modelo de domínio e a camada de evidências em um artefato OWL padronizado pelo W3C promove separação clara de responsabilidades: o conhecimento pedagógico torna-se declarativo, auditável matematicamente por raciocinadores lógicos e independente da linguagem de programação ou da implementação do extrator externo.

Por fim, sob a perspectiva **prática no ecossistema de pesquisa**, a evolução do núcleo preliminar `v0.4` para a versão validada `v1.0` fornece uma base semântica pronta e consistente para sustentar desenvolvimentos subsequentes integrados ao iVProg/Moodle, incluindo extratores automatizados de AST, construção de Q-Matrices e algoritmos de *Knowledge Tracing*.

### 1.6. Organização do Trabalho

Além desta Introdução, a monografia está organizada em cinco capítulos. O **Capítulo 2** apresenta a Fundamentação Teórica, abordando Web Semântica, Grafos de Conhecimento, OWL 2, Lógicas de Descrição, raciocínio automatizado, ontologias educacionais e a relação entre KCs, Q-Matrix e ASTs. O **Capítulo 3** descreve a Metodologia de Construção adotada (*Ontology Development 101* e formalismo CRIA), as Questões de Competência e o ferramental empregado. O **Capítulo 4** detalha a Engenharia da Ontologia ASTBITS v1.0, contemplando arquitetura em camadas, taxonomia, propriedades, axiomas, o Dicionário Operacional dos 22 KCs e o mapeamento para o esquema JSON do iVProg. O **Capítulo 5** apresenta a Avaliação e Validação da ontologia no raciocinador HermiT, a auditoria estrutural e a Prova de Conceito sobre as Questões de Competência. Por fim, o **Capítulo 6** sintetiza as Considerações Finais, limitações explícitas e direções para trabalhos futuros.

---

## 2. Fundamentação Teórica

Este capítulo estabelece a base conceitual e tecnológica que sustenta o desenvolvimento da Ontologia ASTBITS. A exposição segue uma progressão dedutiva: inicia-se pelos fundamentos da Web Semântica e dos Grafos de Conhecimento (Seção 2.1), avança para a formalização de ontologias em OWL 2 e Lógicas de Descrição (Seção 2.2) e para os mecanismos de raciocínio lógico automatizado e consulta semântica (Seção 2.3), contextualiza a aplicação de ontologias na educação e no ensino de programação (Seção 2.4) e, por fim, fundamenta a modelagem pedagógica computacional baseada em Componentes de Conhecimento, Q-Matrix e Árvores de Sintaxe Abstrata como fontes de evidências estruturais (Seção 2.5).

### 2.1. Web Semântica e Grafos de Conhecimento

A Web Semântica foi concebida como uma extensão da Web tradicional orientada a dotar dados e recursos de significado formal bem definido, habilitando agentes de software a processar, integrar e raciocinar sobre informações de maneira interoperável (ANTONIOU; VAN HARMELEN, 2004; HITZLER; KRÖTZSCH; RUDOLPH, 2009). Diferentemente de documentos puramente sintáticos voltados à leitura humana ou de bancos de dados relacionais presos a esquemas tabulares rígidos, a pilha de tecnologias da Web Semântica padronizada pelo *World Wide Web Consortium* (W3C) baseia-se em identificadores globais persistentes — URIs/IRIs (*Internationalized Resource Identifiers*) — e em modelos de dados baseados em grafos.

Na base dessa arquitetura encontra-se o *Resource Description Framework* (RDF), modelo padrão que representa afirmações sobre recursos por meio de unidades atômicas denominadas **triplas semânticas** (W3C, 2014; HITZLER; KRÖTZSCH; RUDOLPH, 2009):

$$\langle \text{Sujeito}, \text{Predicado}, \text{Objeto} \rangle$$

Nessa estrutura, o **Sujeito** identifica o recurso descrito (via IRI ou nó anônimo), o **Predicado** nomeia a propriedade ou relação estabelecida (sempre uma IRI) e o **Objeto** corresponde a outro recurso conectado ou a um valor literal tipado (como uma cadeia de caracteres ou um número inteiro). A composição de um conjunto de triplas RDF dá origem a um grafo direcionado e rotulado, no qual os nós representam entidades ou valores literais e as arestas rotuladas expressam relacionamentos semânticos.

Quando um grafo dessa natureza é estruturado sobre um esquema formal rico em restrições e vocabulário controlado para representar entidades, propriedades e relações de um domínio específico, configura-se um **Grafo de Conhecimento** (*Knowledge Graph* – KG). Conforme destacam Abu-Salih e Alotaibi (2024), Grafos de Conhecimento permitem integrar informações heterogêneas, explicitar dependências conceituais e oferecer suporte computacional a consultas complexas e inferências que seriam difíceis de manter em estruturas imperativas convencionais.

Embora a semântica de um grafo RDF/OWL independa de sua forma textual, sua serialização em arquivos computacionalmente tratáveis pode assumir diferentes sintaxes padronizadas pelo W3C — tais como *Turtle* (`.ttl`), *JSON-LD*, *N-Triples* e *RDF/XML* (`.owl` / `.rdf`). Enquanto formatos como *Turtle* favorecem a concisão e a legibilidade humana, a sintaxe *RDF/XML* apoia-se na estrutura hierárquica do XML para assegurar ampla interoperabilidade com editores ontológicos, *parsers* e ferramentas consolidadas da Web Semântica (HITZLER; KRÖTZSCH; RUDOLPH, 2009).

### 2.2. Ontologias Computacionais, OWL 2 e Lógica de Descrição (DL)

No campo da Inteligência Artificial e da Representação do Conhecimento, Gruber (1993) definiu ontologia como uma "especificação explícita de uma conceitualização". Ampliando essa formulação clássica, Studer, Benjamins e Fensel (1998) caracterizam uma ontologia computacional como uma **especificação formal e explícita de uma conceitualização compartilhada** de um domínio de interesse: *conceitualização* refere-se a um modelo abstrato de fenômenos relevantes do mundo; *explícita* indica que tipos de conceitos e restrições de uso são definidos declarativamente; *formal* exige legibilidade e processabilidade por máquina; e *compartilhada* reflete consenso conceitual em uma comunidade ou sistema.

Na Engenharia de Ontologias, essa estrutura é frequentemente sintetizada de forma matemática por meio da quádrupla conhecida didaticamente pelo mnemônico **CRIA** (STUDER; BENJAMINS; FENSEL, 1998; ALMEIDA, 2020):

$$\mathcal{O} = \langle C, R, I, A \rangle$$

em que $C$ denota o conjunto de **Classes** (conceitos do domínio), $R$ o conjunto de **Relações** (propriedades entre entidades ou atributos literais), $I$ o conjunto de **Instâncias** ou indivíduos concretos, e $A$ o conjunto de **Axiomas** (restrições e regras lógicas que governam interpretações válidas do domínio). Em consonância com Noy e McGuinness (2001), a articulação desses quatro elementos permite separar o nível intensional (esquema conceitual ou **TBox** — *Terminological Box*) do nível extensional (fatos concretos sobre indivíduos ou **ABox** — *Assertional Box*).

Conforme enfatizam Brachman e Levesque (2004) e Antoniou e van Harmelen (2004), diagramas visuais cumprem papel relevante na comunicação humana de modelos conceituais, mas não constituem artefatos executáveis por máquinas. Para viabilizar o processamento lógico automatizado, adota-se a linguagem padrão W3C **OWL 2** (*Web Ontology Language*), construída sobre RDF/RDFS e fundamentada matematicamente em **Lógicas de Descrição** (*Description Logics* – DL) (BAADER et al., 2003; W3C, 2012).

As Lógicas de Descrição formam uma família de linguagens de representação de conhecimento baseadas em fragmentos decidíveis da lógica de primeira ordem, projetadas para equilibrar expressividade semântica e tratabilidade computacional (BAADER et al., 2003). Em OWL 2 DL — perfil correspondente à lógica $\mathcal{SROIQ}^{(D)}$ —, a modelagem de um domínio dispõe de construtos formais rigorosos, entre os quais se destacam:

* **Hierarquia de Classes (Subsunção):** relações de inclusão taxonômica $C \sqsubseteq D$ (`rdfs:subClassOf`), determinando que toda instância da classe $C$ é necessariamente instância de $D$;
* **Disjunção de Classes:** axiomas $C \sqcap D \equiv \bot$ (`owl:disjointWith` / `owl:AllDisjointClasses`), assegurando que nenhum indivíduo pode pertencer simultaneamente a duas classes mutuamente exclusivas;
* **Propriedades de Objeto e de Dados:** distinção estrita entre relacionamentos entre indivíduos (`owl:ObjectProperty`) e atributos literais tipados (`owl:DatatypeProperty`), acompanhada de restrições de domínio (`rdfs:domain`) e imagem (`rdfs:range`);
* **Caracterização Algébrica de Propriedades:** declaração de propriedades transitivas (se $R(a,b)$ e $R(b,c)$, então $R(a,c)$), inversas ($R \equiv S^-$), simétricas, funcionais ou irreflexivas;
* **Restrições Existenciais e Universais:** quantificações sobre papéis, como $\exists R.C$ (`owl:someValuesFrom`) e $\forall R.C$ (`owl:allValuesFrom`), definindo condições necessárias ou suficientes de pertinência a uma classe;
* **Distinção de Indivíduos e Tipagem de Literais:** axiomas `owl:AllDifferent` — essenciais porque a OWL **não** adota a *Unique Name Assumption* (UNA), isto é, dois IRIs distintos podem denotar o mesmo indivíduo salvo declaração explícita em contrário — e aderência rigorosa ao sistema de datatypes do OWL 2 (no qual literais simples `xsd:string` e literais com marcador de idioma `rdf:langString` constituem espaços de valores disjuntos) (W3C, 2012).

Outro pilar teórico fundamental da semântica de OWL 2 DL é a **Hipótese do Mundo Aberto** (*Open World Assumption* – OWA). Sob a OWA, a ausência de uma afirmação na base de conhecimento não implica que ela seja falsa, mas apenas que o fato é desconhecido (BAADER et al., 2003; HITZLER; KRÖTZSCH; RUDOLPH, 2009). Essa característica distingue ontologias OWL de bancos de dados relacionais (que operam sob a Hipótese do Mundo Fechado – CWA) e impacta diretamente tanto a formulação de axiomas quanto a escolha entre inferência lógica nativa e consultas declarativas.

### 2.3. Raciocínio Lógico Automatizado (*Reasoners*) e Consultas Semânticas

A formalização de uma ontologia em OWL 2 DL habilita o emprego de motores de raciocínio lógico automatizado, denominados ***Reasoners*** — tais como **HermiT** (GLIMM et al., 2014), **Pellet** (SIRIN et al., 2007) e **FaCT++** (TSARKOV; HORROCKS, 2006). Um raciocinador computa consequências lógicas implícitas a partir dos axiomas explícitos da ontologia sem que regras de dedução precisem ser codificadas de forma imperativa na aplicação consumidora.

Os raciocinadores modernos para OWL 2 DL evoluíram dos algoritmos estruturais iniciais para métodos baseados em quadros semânticos (*Tableaux*) e, no caso específico do **HermiT**, para o cálculo de **hiperquadros** (*Hypertableau*), que reduz significativamente o não-determinismo e o custo computacional em ontologias ricas em axiomas e indivíduos (BAADER et al., 2003; GLIMM et al., 2014). Formalmente, a verificação de subsunção entre dois conceitos $C \sqsubseteq D$ é reduzida a um teste de insatisfatibilidade:

$$C \sqsubseteq D \iff C \sqcap \neg D \equiv \emptyset$$

isto é, verifica-se se a existência de um indivíduo simultaneamente em $C$ e no complemento de $D$ conduz a uma contradição lógica (BAADER et al., 2003; BRACHMAN; LEVESQUE, 2004).

A partir desse núcleo inferencial, um *Reasoner* executa quatro serviços primários de validação e dedução sobre a TBox e a ABox:

1. **Verificação de Consistência Global:** determina se existe ao menos uma interpretação lógica (modelo) que satisfaça simultaneamente todos os axiomas da TBox e todas as asserções da ABox; uma ontologia inconsistente trivializa o raciocínio ($owl:Thing \sqsubseteq owl:Nothing$);
2. **Verificação de Satisfatibilidade de Classes:** identifica classes que, embora não tornem a ontologia inconsistente enquanto vazias, não podem possuir nenhuma instância válida sem violar axiomas do modelo (classes equivalentes a `owl:Nothing`);
3. **Classificação (*TBox Reasoning*):** computa a hierarquia completa de subsunção inferida entre todas as classes nomeadas;
4. **Realização e Inferência sobre Indivíduos (*ABox Reasoning*):** determina a quais classes cada indivíduo pertence e deriva relações implícitas decorrentes de propriedades transitivas, propriedades inversas, domínios e imagens (GLIMM et al., 2014).

Complementarmente ao raciocínio automático, a recuperação estruturada de conhecimento sobre ontologias apoia-se em dois mecanismos principais: **DL Query** e **SPARQL**. O mecanismo *DL Query* (amplamente utilizado no ambiente Protégé sobre a sintaxe *Manchester OWL*) permite consultar expressões de classes diretamente contra o modelo inferido pelo *Reasoner*, recuperando superclasses, subclasses e instâncias que satisfazem uma descrição lógica (por exemplo, indivíduos ligados transitivamente por uma propriedade inversa). Já o **SPARQL** (*SPARQL Protocol and RDF Query Language*, recomendação W3C) constitui a linguagem padrão de consulta sobre grafos RDF, oferecendo casamento de padrões de triplas, navegação de caminhos transitivos (*property paths*, como `+` e `*`), projeções tabulares e operadores de verificação de ausência de padrões (`FILTER NOT EXISTS`), operando em regime de mundo fechado sobre o grafo consultado (W3C, 2013). A combinação de validação via *Reasoner* (OWA) com consultas *DL Query* e *SPARQL* forma um arcabouço completo para verificação de Questões de Competência em Engenharia de Ontologias.

### 2.4. Ontologias e Grafos de Conhecimento na Educação e no Ensino de Programação

A adoção de ontologias no domínio educacional consolidou-se a partir da constatação de que Sistemas Tutores Inteligentes (STI) e ambientes virtuais de aprendizagem demandam representações explícitas, reutilizáveis e desacopladas do conteúdo curricular (MIZOGUCHI; BOURDEAU, 2000). Em uma arquitetura modular de STI, a ontologia de domínio provê o **Modelo do Domínio** (*Domain Model*), estruturando conceitos, áreas temáticas e dependências pedagógicas de maneira independente do **Modelo do Estudante** (*Student Model*) e das estratégias instrucionais (MIZOGUCHI; BOURDEAU, 2000; SOSNOVSKY; DICHEVA, 2010).

Revisões sistemáticas recentes confirmam a vitalidade e a evolução dessa linha de pesquisa. Rahayu, Ferdiana e Kusumawardani (2022) analisaram o emprego de ontologias em sistemas educacionais de recomendação e destacaram seu papel central na organização de pré-requisitos, personalização de trilhas de aprendizagem e interoperabilidade de metadados pedagógicos. Em perspectiva mais ampla, Abu-Salih e Alotaibi (2024) mapearam a construção e aplicação de Grafos de Conhecimento na educação, ressaltando que abordagens fundamentadas em ontologias formais conferem maior rigor semântico, rastreabilidade e qualidade estrutural do que grafos extraídos de maneira puramente estatística.

No campo específico da Computação, o uso de ontologias educacionais tem se voltado à modelagem formal de conceitos de Pensamento Computacional, algoritmos e programação introdutória. No cenário nacional, por exemplo, Jahn e Cavalheiro (2025) exploraram a modelagem ontológica de conceitos de Computação alinhados à BNCC-Computação, reforçando o potencial de taxonomias formais para organizar competências computacionais de modo estruturado e extensível.

Entretanto, no ensino introdutório de programação, a literatura sobre avaliação automatizada evidencia que boa parte das ferramentas existentes ainda concentra esforços na correção baseada em casos de teste ou em heurísticas acopladas a uma linguagem específica, oferecendo suporte semântico limitado (KEUNING; HEEREN; JEURING, 2018; FRANKFORD et al., 2025). Embora análises sintáticas e estruturais do código submetido sejam amplamente reconhecidas como fontes valiosas de informação sobre a resolução produzida pelo discente (SOLOWAY, 1986; KEUNING; HEEREN; JEURING, 2018), ainda persiste a necessidade de modelos ontológicos formalmente axiomatizados que estabeleçam uma ponte rigorosa, transparente e desacoplada entre a estrutura sintática de programas e os conceitos pedagógicos do currículo CS1.

### 2.5. Componentes de Conhecimento (KCs), Q-Matrix e AST como Fonte de Evidências

Para modelar o conhecimento envolvido na aprendizagem de programação com granularidade adequada, a pesquisa em Ciências Cognitivas e Informática na Educação adota o conceito de **Componente de Conhecimento** (*Knowledge Component* – KC). Segundo o arcabouço *Knowledge-Learning-Instruction* (KLI) proposto por Koedinger, Corbett e Perfetti (2012), um KC corresponde a uma unidade adquirida de função ou estrutura cognitiva — abrangendo conceitos, princípios, procedimentos ou habilidades atômicas — passível de ser inferida a partir do desempenho em tarefas relacionadas. Em programação introdutória, exemplos típicos de KCs incluem *Variável*, *Tipo de dado*, *Expressão*, *Atribuição*, *Condicional*, *Iteração*, *Função*, *Parâmetro* e *Recursão*.

A vinculação formal entre atividades avaliativas (exercícios de programação) e os Componentes de Conhecimento exigidos para sua resolução é classicamente representada por meio de uma **Q-Matrix** (TATSUOKA, 1983; BARNES, 2005). Formalmente, dado um conjunto de problemas $P$ e um conjunto de KCs $K$, define-se uma matriz binária $Q$ cujas entradas satisfazem:

$$Q_{p,k} \in \{0, 1\}, \quad \text{onde } Q_{p,k} = 1 \iff \text{o problema } p \in P \text{ requer o KC } k \in K.$$

No contexto de um Grafo de Conhecimento ontológico, a Q-Matrix encontra correspondência direta na relação binária entre instâncias de problemas de programação e instâncias de KCs (por meio de uma propriedade de objeto como `requiresKC`), permitindo que os requisitos curriculares de cada atividade sejam consultados e cruzados com a rede de pré-requisitos do domínio.

Por outro lado, a observação das soluções produzidas pelos estudantes em ambientes como o iVProg apoia-se na **Árvore de Sintaxe Abstrata (AST)**. Uma AST é uma representação em árvore da estrutura sintática abstrata de um programa, descartando detalhes puramente lexicais (como delimitadores superficiais ou formatação) e preservando nós estruturais semanticamente significativos — declarações, atribuições, expressões, desvios condicionais, laços e chamadas de função (KEUNING; HEEREN; JEURING, 2018).

Contudo, um ponto epistemológico crucial na engenharia de ontologias educacionais para programação — e fundamento direto da arquitetura ASTBITS — reside na distinção entre **estrutura sintática**, **evidência observacional** e **domínio conceitual**. A simples ocorrência de um nó `IfNode` ou `WhileNode` na AST de uma submissão demonstra que o estudante empregou aquele construto sintático da linguagem, mas não garante que a condição lógica esteja correta, que o algoritmo resolva adequadamente o problema ou que o estudante domine o conceito correspondente em novos contextos. Além disso, existe uma assimetria estrutural intrínseca entre diferentes KCs: enquanto construtos como *Atribuição*, *Condicional*, *Iteração* e *Recursão* apresentam assinaturas sintáticas diretas na AST, conceitos mais abstratos — como *Estado do programa*, *Escopo*, *Abstração* e *Conceito de algoritmo* — exibem observabilidade estrutural predominantemente indireta ou baixa.

Por essa razão, uma modelagem ontológica rigorosa deve evitar relacionamentos diretos do tipo $\text{ASTElement} \xrightarrow{\text{provesMastery}} \text{KC}$, adotando em seu lugar uma entidade intermediária explícita de **Evidência Estrutural** (`Evidence`), rastreável tanto ao elemento sintático de origem quanto à submissão correspondente. Desse modo, a ontologia fornece um repositório formal, consistente e auditável das relações do domínio, dos requisitos de problemas e das evidências estruturais extraídas da AST, delegando a estimação probabilística de proficiência — isto é, o cálculo de $P(\text{Mastery}_{s,k} \mid E_1, E_2, \dots, E_n)$ — a modelos externos de *Student Modeling* e *Knowledge Tracing*.

---

## 3. Metodologia de Construção

Este capítulo detalha os procedimentos metodológicos empregados na concepção, formalização e verificação da Ontologia **ASTBITS v1.0**. Por tratar-se de uma pesquisa de natureza tecnológica orientada à construção e avaliação de um artefato computacional formal, adotou-se um roteiro sistemático de Engenharia de Ontologias fundamentado no método *Ontology Development 101* (NOY; MCGUINNESS, 2001) e estruturado segundo o formalismo CRIA (STUDER; BENJAMINS; FENSEL, 1998; ALMEIDA, 2020).

### 3.1. Enquadramento Metodológico: *Ontology Development 101* e Formalismo CRIA

A metodologia *Ontology Development 101* estabelece um processo iterativo em sete etapas voltado à construção controlada de ontologias computacionais, favorecendo a clareza terminológica, o reuso de modelos existentes e o alinhamento contínuo aos requisitos funcionais do domínio (NOY; MCGUINNESS, 2001). Neste trabalho, esse roteiro foi articulado diretamente à formalização da quádrupla $\mathcal{O} = \langle C, R, I, A \rangle$ (Classes, Relações, Instâncias e Axiomas), conforme sistematizado no Quadro 3.1.

| Componente CRIA | Significado Formal | Materialização na Ontologia ASTBITS v1.0 | Construtos OWL 2 |
| :---: | :--- | :--- | :--- |
| **C** | **Classes** | 18 classes distribuídas em quatro camadas: 7 classes de topo (`KnowledgeArea`, `KnowledgeComponent`, `ProgrammingProblem`, `CodeSubmission`, `ASTElement`, `Evidence`, `Student`) e 11 subclasses especializadas de `ASTElement` alinhadas ao esquema JSON do iVProg. | `owl:Class`, `rdfs:subClassOf` |
| **R** | **Relações** | 15 propriedades de objeto (11 diretas e 4 inversas) cobrindo ligações intra-domínio e inter-camadas, acrescidas de 6 propriedades de dados para identificadores, observabilidade, hints e atributos de evidência. | `owl:ObjectProperty`, `owl:DatatypeProperty` |
| **I** | **Instâncias** | 44 indivíduos nomeados: as 7 Áreas de Conhecimento e os 22 KCs da Camada 1, acrescidos de 15 indivíduos de Prova de Conceito (1 problema, 1 estudante, 1 submissão, 6 nós AST e 6 evidências). | `owl:NamedIndividual` |
| **A** | **Axiomas** | Disjunções mútuas entre classes (`AllDisjointClasses`), distinção entre indivíduos (`AllDifferent`), transitividade (`hasPrerequisite`, `specializes`), propriedades inversas (`owl:inverseOf`), restrições de domínio/imagem e restrições existenciais (`owl:someValuesFrom`). | Axiomas OWL 2 DL |

**Quadro 3.1:** Mapeamento do formalismo CRIA para a estrutura da Ontologia ASTBITS v1.0.

As sete etapas do método *Ontology Development 101* foram operacionalizadas da seguinte forma:

1. **Determinação de domínio, escopo e Questões de Competência:** delimitação do domínio ao currículo de programação introdutória (CS1) integrado ao esquema estrutural da AST do iVProg, formalização dos três princípios arquiteturais da especificação ASTBITS v1 (`AST ≠ KC`, `Evidência de KC ≠ Domínio do KC`, `Grafo de Conhecimento ≠ Modelo de Proficiência`), exclusão explícita de *misconceptions* e *Student Modeling*, e formulação de seis Questões de Competência (CQ01–CQ06).
2. **Análise de reuso de artefatos existentes:** adoção da base semântica preliminar `ASTBITS_KG_v0_4_revisado.owl` como núcleo congelado da Camada 1 — preservando o namespace persistente `https://w3id.org/astbits/ontology#`, as 7 áreas temáticas, os 22 KCs e as 48 arestas resultantes de uma revisão semântica par a par sobre os 231 pares possíveis — em conformidade com os vocabulários padronizados W3C (RDF, RDFS, OWL 2 e XSD).
3. **Enumeração sistemática de termos do domínio:** inventário integrado dos termos pedagógicos (7 áreas e 22 KCs), dos termos da camada de tarefa (problemas e Q-Matrix), dos construtos sintáticos concretos do iVProg (extraídos da análise de serialização JSON de `js/controllers.js` e da persistência em `mdl_iassign_submission`) e dos atributos da camada de observação (`Evidence`).
4. **Definição das classes e arquitetura em camadas:** aplicação de uma estratégia *middle-out* para distinguir rigorosamente a hierarquia ontológica de classes (`rdfs:subClassOf`) da organização pedagógico-temática dos KCs (`belongsToArea`), evitando modelar conceitos curriculares como subclasses.
5. **Especificação de propriedades (objeto, inversas e dados):** consolidação das propriedades de domínio com adição de propriedades inversas (`hasKnowledgeComponent`, `isPrerequisiteOf`, `isSpecializedBy`, `hasEvidence`), inclusão das propriedades inter-camadas previstas na especificação ASTBITS v1 (`requiresKC`, `makesSubmission`, `solves`, `containsASTElement`, `generatesEvidence`, `providesEvidenceFor`, `derivedFrom`) e tipagem explícita de todas as propriedades de dados.
6. **Formalização de restrições e axiomas em OWL 2 DL:** introdução de axiomas de disjunção mútua entre as classes de topo e entre as subclasses de `ASTElement`, declaração de indivíduos distintos (`owl:AllDifferent`) sob a ausência de *Unique Name Assumption*, e formulação de restrições existenciais mínimas de integridade estrutural.
7. **Instanciação de Prova de Conceito (PoC) e validação tripla:** povoamento experimental com um problema introdutório (`Problema_MediaNota`) e uma submissão derivada do esquema JSON real do iVProg (`Submissao_01`), seguido de validação formal em raciocinador lógico (HermiT), auditoria estrutural automatizada e execução das consultas correspondentes às CQ01–CQ06.

### 3.2. Questões de Competência (CQs)

Na Engenharia de Ontologias, as **Questões de Competência** (*Competency Questions* – CQs) desempenham o papel de especificação de requisitos funcionais em linguagem natural que a ontologia deve ser capaz de responder formalmente após sua implementação (NOY; MCGUINNESS, 2001). Alinhadas estritamente ao escopo semântico da ASTBITS v1 — sem dependência de diagnósticos de erros conceituais —, formularam-se seis CQs organizadas no Quadro 3.2.

| ID | Dimensão Avaliada | Enunciado da Questão de Competência | Mecanismo de Verificação |
| :---: | :--- | :--- | :--- |
| **CQ01** | Dependência Pedagógica (Transitividade) | Quais são os KCs pré-requisitos (diretos e transitivos) de um determinado Componente de Conhecimento (ex.: `KC_REC_01` *Recursão*)? | HermiT + DL Query / SPARQL (`+`) |
| **CQ02** | Organização Temática e Especialização | Quais KCs pertencem a uma dada `KnowledgeArea` (ex.: `AREA_ED`) e quais especializam um conceito mais amplo (ex.: `KC_ED_01` *Sequência*)? | HermiT + DL Query / SPARQL |
| **CQ03** | Distinção Operacional vs. Pedagógica | Quais KCs são mobilizados operacionalmente (`uses`) por um conceito (ex.: `KC_CF_04` *Iteração*) sem configurar dependência de pré-requisito (`hasPrerequisite`)? | SPARQL (`FILTER NOT EXISTS`) |
| **CQ04** | Requisitos de Tarefa (Q-Matrix) | Quais KCs são requeridos (`requiresKC`) por um determinado `ProgrammingProblem` (projeção binária $Q_{p,k} = 1$)? | HermiT + DL Query / SPARQL |
| **CQ05** | Rastreabilidade de Evidências AST | Dada uma `CodeSubmission` originada no iVProg, quais elementos sintáticos (`ASTElement`) foram observados e para quais KCs eles geram `Evidence`? | SPARQL + Inversa (`hasEvidence`) |
| **CQ06** | Cobertura Estrutural frente à Tarefa | Comparando os KCs requeridos por um `ProgrammingProblem` com os KCs evidenciados em uma `CodeSubmission`, quais KCs esperados apresentaram evidência estrutural e quais não foram evidenciados pela AST? | SPARQL (`FILTER NOT EXISTS`) |

**Quadro 3.2:** Questões de Competência (CQ01–CQ06) da Ontologia ASTBITS v1.0 e respectivos mecanismos de verificação.

Observa-se que a **CQ06** ilustra com precisão a coerência arquitetural do modelo: ao constatar que um KC requerido pelo problema não possui evidência estrutural na AST submetida, a consulta informa objetivamente a ausência de evidência observada sob o grafo fechado do SPARQL, abstendo-se de concluir incapacidade cognitiva ou *misconception* do estudante.

### 3.3. Protocolo de Especificação Operacional e Mapeamento ao iVProg

Atendendo à recomendação metodológica da especificação ASTBITS v1 de consolidar definições conceituais antes do congelamento definitivo do artefato OWL, cada um dos 22 KCs da base `v0.4` foi submetido a um protocolo padronizado de especificação operacional em cinco campos: (1) definição operacional concisa; (2) caracterização de evidência positiva; (3) estruturas sintáticas correspondentes no esquema JSON do iVProg e classificação de observabilidade (`direta`, `direta/indireta`, `indireta` ou `baixa`); (4) relações epistemológicas exatas (`hasPrerequisite`, `uses`, `specializes`) preservadas da v0.4; e (5) limitações explícitas do que a AST isoladamente não é capaz de comprovar.

Em paralelo, a estrutura sintática de referência foi levantada diretamente a partir da serialização produzida pelo módulo iVProg HTML5 (`js/controllers.js`, objeto `$scope.program` serializado via `JSON.stringify` e armazenado na coluna `answer` da tabela `mdl_iassign_submission` do Moodle/iAssign). Essa análise empírica permitiu evitar classes sintáticas genéricas desconectadas da ferramenta real, alinhando cada subclasse de `ASTElement` às chaves efetivamente emitidas pelo ambiente visual.

### 3.4. Ferramental Tecnológico e Procedimento de Verificação

A modelagem, inspeção e validação lógica da ontologia foram conduzidas no **Protégé Desktop** sobre a serialização padrão W3C **RDF/XML** (`.owl`). A escolha do Protégé Desktop em detrimento de editores colaborativos em nuvem (como o WebProtégé) baseou-se em três critérios técnicos de Engenharia de Ontologias:

1. **Controle determinístico de IRIs:** garante a atribuição explícita de identificadores semanticamente legíveis sob o namespace `https://w3id.org/astbits/ontology#` (ex.: `KC_CF_03`, `IfNode`, `providesEvidenceFor`), evitando a geração automática de UUIDs opacos que degradam a legibilidade e a interoperabilidade com sistemas externos;
2. **Integração nativa com raciocinadores OWL 2 DL:** permite a execução local e imediata do raciocinador **HermiT 1.4.3.456** (GLIMM et al., 2014), com diagnóstico explicativo passo a passo (*Explanation facility*) para eventuais conflitos de consistência ou satisfatibilidade;
3. **Inspeção de inferências e consultas DL:** oferece visualização diferenciada entre triplas assertadas e triplas inferidas na ABox/TBox, além da aba nativa **DL Query** e do painel consolidado de métricas ontológicas (*Ontology metrics*).

Complementarmente ao Protégé, utilizou-se um procedimento automatizado de auditoria em **Python 3.10** (biblioteca padrão `xml.etree.ElementTree`) para verificar de forma determinística e reprodutível: (a) bem-formação sintática do arquivo RDF/XML; (b) equivalência exata de 100% entre a Camada 1 de `ASTBITS_KG_v1_0.owl` e a base original `ASTBITS_KG_v0_4_revisado.owl`; (c) ausência de ciclos (propriedade de Grafo Dirigido Acíclico – DAG) nas relações `hasPrerequisite` e `specializes`; (d) ausência de IRIs órfãos ou não declarados; e (e) satisfação das restrições existenciais e dos resultados esperados das CQ01–CQ06.

---

## 4. Engenharia da Ontologia ASTBITS (v1.0)

Este capítulo apresenta o núcleo técnico da monografia: o projeto arquitetural, a taxonomia de classes, o vocabulário de propriedades, a formalização axiomática em OWL 2 DL, a especificação operacional dos 22 Componentes de Conhecimento e o mapeamento semântico ao esquema AST do ambiente iVProg, materializados no artefato `ASTBITS_KG_v1_0.owl`.

### 4.1. Princípios Arquiteturais e Arquitetura em Quatro Camadas

A concepção da Ontologia ASTBITS v1.0 é governada por três princípios arquiteturais formais extraídos da especificação ASTBITS v1, cujo objetivo é impedir equivalências conceitualmente indevidas comuns em sistemas de análise de código:

1. **$\text{AST} \neq \text{KC}$:** elementos sintáticos extraídos do código-fonte pertencem ao plano estrutural da linguagem (`ASTElement`), sendo estritamente disjuntos dos conceitos pedagógicos do currículo (`KnowledgeComponent`);
2. **$\text{Evidência de KC} \neq \text{Domínio do KC}$:** a presença de um elemento sintático produz uma instância de `Evidence` associada a um KC, representando um sinal observacional sujeito a contexto e limitações, jamais comprovação de domínio ou correção algorítmica;
3. **$\text{Grafo de Conhecimento} \neq \text{Modelo de Proficiência}$:** a ontologia provê a representação declarativa do domínio, dos requisitos das tarefas e das evidências estruturais; o cálculo probabilístico de proficiência $P(\text{Mastery}_{s,k} \mid E_1, \dots, E_n)$ pertence a camadas externas de *Student Modeling* e *Knowledge Tracing*.

Para operacionalizar esses princípios sem acoplamento indevido, a ontologia estrutura-se em **quatro camadas conceituais distintas**, ilustradas na Figura 4.1:

![Arquitetura conceitual em quatro camadas da Ontologia ASTBITS v1.0](04_Imagens_e_Anexos/figuras/fig_4_1_arquitetura_camadas.png)

**Figura 4.1:** Arquitetura conceitual em quatro camadas da Ontologia ASTBITS v1.0 e sua fronteira com módulos externos.

Essa separação garante que a **Camada 1 (Domínio)** permaneça inteiramente multilinguagem e independente de ferramenta, enquanto apenas a especialização taxonômica de `ASTElement` na **Camada 3 (Observação)** reflete os construtos concretos do ambiente iVProg — permitindo futuras extensões para linguagens como Python, C ou Java sem qualquer modificação no modelo pedagógico central.

### 4.2. Taxonomia de Classes e Decisões de Modelagem Ontológica

A ontologia `ASTBITS_KG_v1_0.owl` define **18 classes nomeadas**, organizadas em **7 classes de topo mutuamente disjuntas** e **11 subclasses mutuamente disjuntas** especializando `ASTElement`:

```text
owl:Thing
├── KnowledgeArea                 [Camada 1 — Domínio]
├── KnowledgeComponent            [Camada 1 — Domínio]
├── ProgrammingProblem            [Camada 2 — Tarefa]
├── CodeSubmission                [Camada 3 — Observação]
├── Evidence                      [Camada 3 — Observação]
├── Student                       [Camada 4 — Interface com Aprendiz]
└── ASTElement                    [Camada 3 — Observação: esquema AST do iVProg]
    ├── FunctionNode              (objetos em functions)
    ├── VariableDeclarationNode   (entradas no dicionário vars)
    ├── ParameterNode             (entradas no array params)
    ├── AttrNode                  (blocos type: "attr")
    ├── ExpressionNode            (arrays aninhados exp)
    ├── IfNode                    (blocos type: "if")
    ├── WhileNode                 (blocos type: "while")
    ├── ForNode                   (blocos type: "for")
    ├── ReadNode                  (blocos type: "read")
    ├── WriteNode                 (blocos type: "write")
    └── FunctionCallNode          (chamadas de função e auto-chamadas recursivas)
```

Uma decisão de Engenharia de Ontologias particularmente relevante nesta modelagem diz respeito à **separação entre hierarquia ontológica e organização pedagógico-temática**. Embora seja tentador converter tópicos curriculares (como *Dados e Expressões → Variável, Atribuição*) mecanicamente em relações de herança `rdfs:subClassOf`, essa prática introduz distorções conceituais: *Atribuição* não é um "tipo de" *Dados e Expressões* no sentido lógico-taxonômico, mas sim um conceito que *pertence tematicamente* a essa área. Ademais, caso cada KC fosse modelado como classe, relacioná-lo diretamente como objeto de propriedades como `requiresKC` (`ProgrammingProblem → KC`) ou `providesEvidenceFor` (`Evidence → KC`) exigiria metamodelagem (*punning* em OWL 2) ou a proliferação artificial de classes anônimas.

Por essa razão, adotou-se a decisão formal da especificação ASTBITS v1 e da base v0.4 de modelar as **7 Áreas de Conhecimento** (`AREA_ALG`, `AREA_DE`, `AREA_CF`, `AREA_ES`, `AREA_MOD`, `AREA_ED`, `AREA_REC`) e os **22 Componentes de Conhecimento** (`KC_ALG_01` a `KC_REC_01`) como **indivíduos nomeados** (`owl:NamedIndividual`) das classes `KnowledgeArea` e `KnowledgeComponent`, respectivamente, conectando-os pela propriedade de objeto `belongsToArea`. Dessa forma, preserva-se a pureza lógica da hierarquia `rdfs:subClassOf` (reservada às entidades estruturais e à taxonomia de nós AST) ao mesmo tempo em que se viabiliza um grafo relacional limpo e decidível em OWL 2 DL.

### 4.3. Vocabulário de Propriedades e Rede Epistemológica dos 22 KCs

O vocabulário relacional da ASTBITS v1.0 compreende **15 Propriedades de Objeto** (`owl:ObjectProperty`, sendo 11 diretas e 4 inversas) e **6 Propriedades de Dados** (`owl:DatatypeProperty`), consolidadas nos Quadros 4.1 e 4.2.

| Propriedade de Objeto | Domínio | Imagem (Range) | Características OWL 2 | Papel Semântico |
| :--- | :--- | :--- | :--- | :--- |
| `belongsToArea` | `KnowledgeComponent` | `KnowledgeArea` | Inversa de `hasKnowledgeComponent` | Agrupamento temático de um KC em sua área |
| `hasKnowledgeComponent` | `KnowledgeArea` | `KnowledgeComponent` | Inversa de `belongsToArea` | Navegação área → KCs pertencentes |
| `hasPrerequisite` | `KnowledgeComponent` | `KnowledgeComponent` | `TransitiveProperty`; inversa de `isPrerequisiteOf` | Dependência pedagógica antecedente |
| `isPrerequisiteOf` | `KnowledgeComponent` | `KnowledgeComponent` | `TransitiveProperty`; inversa de `hasPrerequisite` | Propagação progressiva de pré-requisitos |
| `uses` | `KnowledgeComponent` | `KnowledgeComponent` | Explicitamente **não-transitiva** | Mobilização operacional sem precedência obrigatória |
| `specializes` | `KnowledgeComponent` | `KnowledgeComponent` | `TransitiveProperty`; inversa de `isSpecializedBy` | Especialização conceitual entre KCs |
| `isSpecializedBy` | `KnowledgeComponent` | `KnowledgeComponent` | `TransitiveProperty`; inversa de `specializes` | Navegação do conceito geral para os específicos |
| `requiresKC` | `ProgrammingProblem` | `KnowledgeComponent` | — | Projeção da Q-Matrix ($Q_{p,k} = 1$) |
| `makesSubmission` | `Student` | `CodeSubmission` | — | Vínculo entre aprendiz e submissão |
| `solves` | `CodeSubmission` | `ProgrammingProblem` | — | Problema alvo endereçado pela submissão |
| `containsASTElement` | `CodeSubmission` | `ASTElement` | — | Composição sintática dos nós da submissão |
| `generatesEvidence` | `ASTElement` | `Evidence` | — | Produção de evidência a partir de um nó AST |
| `providesEvidenceFor` | `Evidence` | `KnowledgeComponent` | Inversa de `hasEvidence` | Vínculo mediado entre evidência e KC |
| `hasEvidence` | `KnowledgeComponent` | `Evidence` | Inversa de `providesEvidenceFor` | Consulta direta das evidências associadas a um KC |
| `derivedFrom` | `Evidence` | `CodeSubmission` | — | Rastreabilidade direta da evidência à submissão |

**Quadro 4.1:** Vocabulário completo de Propriedades de Objeto da Ontologia ASTBITS v1.0.

| Propriedade de Dados | Domínio | Tipo (`xsd`) | Finalidade |
| :--- | :--- | :--- | :--- |
| `kcId` | `KnowledgeComponent` | `xsd:string` | Identificador estável (ex.: `"KC_CF_03"`) para interoperabilidade com Q-Matrix e *Student Modeling* |
| `genericHint` | `KnowledgeComponent` | `xsd:string` | Orientação conceitual concisa associada ao KC (saneada dos placeholders da v0.4) |
| `astObservability` | `KnowledgeComponent` | `xsd:string` | Grau de observabilidade estrutural via AST (`direta`, `direta/indireta`, `indireta`, `baixa`) |
| `astNodeType` | `ASTElement` | `xsd:string` | Chave sintática no JSON do iVProg (`if`, `while`, `for`, `attr`, `read`, `write`, `vars`, `exp`, `functions`) |
| `evidenceType` | `Evidence` | `xsd:string` | Natureza da evidência produzida (`direta` ou `indireta`) |
| `occurrenceCount` | `Evidence` | `xsd:integer` | Quantidade de ocorrências do padrão estrutural na submissão |

**Quadro 4.2:** Vocabulário completo de Propriedades de Dados da Ontologia ASTBITS v1.0.

No plano epistemológico da Camada 1, a evolução da base `v0.4` para a `v1.0` preservou integralmente a revisão semântica par a par realizada sobre os 22 KCs ($\binom{22}{2} = 231$ pares examinados), mantendo um conjunto minimalista e não redundante de **48 arestas** distribuídas em quatro propriedades: **22 arestas** de `belongsToArea`, **10 arestas** de `hasPrerequisite`, **12 arestas** de `uses` e **4 arestas** de `specializes`. Conforme fundamentado na especificação ASTBITS v1, propriedades semanticamente sobrepostas ou excessivamente genéricas (como `requires` entre KCs ou `relatedTo`) foram deliberadamente descartadas para evitar o colapso do grafo em uma rede densa de baixo poder discriminativo. A topologia completa resultante dessa rede epistemológica encontra-se ilustrada na Figura 4.2.

![Grafo semântico da Camada 1 da Ontologia ASTBITS v1.0](04_Imagens_e_Anexos/figuras/fig_4_2_grafo_kcs.png)

**Figura 4.2:** Grafo semântico da Camada 1 da Ontologia ASTBITS v1.0, exibindo os 22 KCs agrupados em suas 7 Áreas (`belongsToArea`) e as relações `hasPrerequisite`, `uses` e `specializes`.

Merece destaque especial a distinção algébrica entre `hasPrerequisite` e `uses`. Enquanto `hasPrerequisite` modela dependência pedagógica antecedente e foi mantida como `owl:TransitiveProperty` (em fidelidade à revisão v0.4, permitindo ao raciocinador derivar cadeias completas de pré-requisitos — como `KC_REC_01 → KC_CF_03 → KC_CF_02 → KC_ALG_01`), a propriedade `uses` foi mantida estritamente **não-transitiva**, pois o fato de um conceito $A$ mobilizar operacionalmente $B$ e $B$ mobilizar $C$ não autoriza inferir acoplamento operacional direto entre $A$ e $C$. Reconhece-se, contudo, a ponderação metodológica da especificação ASTBITS v1 de que a transitividade pedagógica de `hasPrerequisite` deve ser submetida, em trabalhos futuros, à validação empírica com dados reais de desempenho discente.

### 4.4. Axiomatização Formal em OWL 2 DL

Para conferir rigor matemático e capacidade real de detecção de inconsistências pelo raciocinador HermiT, a ontologia `ASTBITS_KG_v1_0.owl` incorpora quatro grupos de axiomas em Lógica de Descrição ($\mathcal{SROIQ}^{(D)}$):

1. **Disjunção Mútua entre Classes (`owl:AllDisjointClasses`):** formaliza axiomaticamente a separação entre camadas (incluindo $\text{ASTElement} \sqcap \text{KnowledgeComponent} \equiv \bot$) e entre tipos de nós sintáticos:
   $$\text{AllDisjoint}(\text{KnowledgeArea}, \text{KnowledgeComponent}, \text{ProgrammingProblem}, \text{CodeSubmission}, \text{ASTElement}, \text{Evidence}, \text{Student})$$
   $$\text{AllDisjoint}(\text{FunctionNode}, \text{VariableDeclarationNode}, \text{ParameterNode}, \text{AttrNode}, \text{ExpressionNode}, \text{IfNode}, \text{WhileNode}, \text{ForNode}, \text{ReadNode}, \text{WriteNode}, \text{FunctionCallNode})$$

2. **Restrições Existenciais de Integridade Estrutural (`owl:someValuesFrom`):** asseguram que nenhuma instância das classes centrais permaneça semanticamente desconectada de suas âncoras estruturais:
   $$\text{KnowledgeComponent} \sqsubseteq \exists \text{belongsToArea}.\text{KnowledgeArea}$$
   $$\text{CodeSubmission} \sqsubseteq \exists \text{solves}.\text{ProgrammingProblem}$$
   $$\text{Evidence} \sqsubseteq (\exists \text{providesEvidenceFor}.\text{KnowledgeComponent}) \sqcap (\exists \text{derivedFrom}.\text{CodeSubmission})$$

3. **Distinção Explícita de Indivíduos (`owl:AllDifferent`):** como OWL 2 não adota a *Unique Name Assumption*, declararam-se dois axiomas `owl:AllDifferent` abrangendo, respectivamente, todas as 7 `KnowledgeArea` e todos os 22 `KnowledgeComponent`, garantindo que o raciocinador reconheça cada KC e cada área como entidades distintas.

4. **Transitividade e Propriedades Inversas:** além da transitividade de `hasPrerequisite` e `specializes`, as quatro declarações `owl:inverseOf` (`belongsToArea ↔ hasKnowledgeComponent`, `hasPrerequisite ↔ isPrerequisiteOf`, `specializes ↔ isSpecializedBy`, `providesEvidenceFor ↔ hasEvidence`) permitem que o *Reasoner* materialize inferências bidirecionais sem duplicação manual de triplas na ABox.

O Trecho 4.1 ilustra a materialização executável desses construtos na serialização RDF/XML oficial de `ASTBITS_KG_v1_0.owl`, exibindo a definição axiomática da classe `Evidence` e a especificação completa do indivíduo `KC_REC_01` (*Recursão*).

```xml
<!-- Definição axiomática de Evidence com restrições existenciais -->
<owl:Class rdf:about="https://w3id.org/astbits/ontology#Evidence">
  <rdfs:label xml:lang="pt">Evidência Estrutural</rdfs:label>
  <rdfs:subClassOf>
    <owl:Restriction>
      <owl:onProperty rdf:resource="https://w3id.org/astbits/ontology#providesEvidenceFor"/>
      <owl:someValuesFrom rdf:resource="https://w3id.org/astbits/ontology#KnowledgeComponent"/>
    </owl:Restriction>
  </rdfs:subClassOf>
  <rdfs:subClassOf>
    <owl:Restriction>
      <owl:onProperty rdf:resource="https://w3id.org/astbits/ontology#derivedFrom"/>
      <owl:someValuesFrom rdf:resource="https://w3id.org/astbits/ontology#CodeSubmission"/>
    </owl:Restriction>
  </rdfs:subClassOf>
</owl:Class>

<!-- Indivíduo KC_REC_01 (Recursão) preservando relações da v0.4 -->
<owl:NamedIndividual rdf:about="https://w3id.org/astbits/ontology#KC_REC_01">
  <rdf:type rdf:resource="https://w3id.org/astbits/ontology#KnowledgeComponent"/>
  <rdfs:label xml:lang="pt">Recursão</rdfs:label>
  <rdfs:comment xml:lang="pt">Capacidade de definir uma solução por auto-chamada de função sobre subproblemas menores com caso-base de parada.</rdfs:comment>
  <astbits:kcId>KC_REC_01</astbits:kcId>
  <astbits:belongsToArea rdf:resource="https://w3id.org/astbits/ontology#AREA_REC"/>
  <astbits:astObservability>direta</astbits:astObservability>
  <astbits:genericHint>Defina um caso-base condicional de parada e uma chamada recursiva que reduza o problema a cada passo.</astbits:genericHint>
  <astbits:hasPrerequisite rdf:resource="https://w3id.org/astbits/ontology#KC_CF_03"/>
  <astbits:hasPrerequisite rdf:resource="https://w3id.org/astbits/ontology#KC_MOD_01"/>
</owl:NamedIndividual>
```

**Trecho 4.1:** Fragmento real da serialização RDF/XML de `ASTBITS_KG_v1_0.owl` evidenciando axiomas existenciais e instanciação de KC.

### 4.5. Especificação Operacional dos 22 KCs e Mapeamento ao Esquema AST do iVProg

No ambiente visual **iVProg** (integrado ao Moodle via iAssign), cada submissão do estudante é persistida na coluna `answer` da tabela `mdl_iassign_submission` como um objeto JSON contendo `programName` e o array `functions`. Cada função encapsula metadados (`isMain`, `name`, `type`), o dicionário local de variáveis `vars` (indexado por IDs internos como `"var0"`), o array de parâmetros `params` e a sequência ordenada de comandos `nodes` (`read`, `write`, `attr`, `if` com ramos `nodes1`/`nodes2`, `while` e `for`). As expressões matemáticas e lógicas são representadas por arrays aninhados `exp` compostos por tokens tipados (`t: "val"`, `t: "var"`, `t: "op"`, `t: "opB"` e subexpressões `t: "exp"` / `"expB"`). O Trecho 4.2 apresenta o recorte JSON de referência utilizado para ancorar o mapeamento e a Prova de Conceito do Capítulo 5.

```json
{
  "programName": "firstProgram",
  "functions": [
    {
      "isMain": true,
      "name": "Principal",
      "type": "main",
      "vars": {
        "var0": { "id": "var0", "name": "nota", "type": "float", "initialValue": 0.0 }
      },
      "params": [],
      "nodes": [
        { "id": "read_1", "type": "read", "message": "Por favor digite um valor:", "variable": "var0" },
        {
          "id": "if_2",
          "type": "if",
          "exp": [
            { "t": "var", "v": "var0" },
            { "t": "opB", "v": ">" },
            { "t": "val", "v": 7 }
          ],
          "nodes1": [ { "id": "write_3", "type": "write", "variable": "var0" } ],
          "nodes2": []
        }
      ]
    }
  ]
}
```

**Trecho 4.2:** Exemplo de serialização JSON da AST produzida pelo ambiente visual iVProg.

A partir dessa estrutura sintática e da curadoria operacional detalhada no Dicionário de KCs, o Quadro 4.3 consolida todos os **22 Componentes de Conhecimento** da ASTBITS v1.0, relacionando suas áreas temáticas, relações epistemológicas da v0.4, assinaturas sintáticas no iVProg, nível de observabilidade AST e principal limitação analítica.

| ID | KC (Área) | Relações Epistemológicas (v0.4) | Subclasse `ASTElement` / Assinatura JSON (iVProg) | Obs. AST | Principal Limitação da AST |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `KC_ALG_01` | Conceito de algoritmo (`AREA_ALG`) | *(base)* | `FunctionNode` / raiz (`programName`, `functions`) | `baixa` | Sequência sintática não prova correção nem finitude |
| `KC_DE_01` | Variável (`AREA_DE`) | `uses`: `KC_DE_02` | `VariableDeclarationNode` / `vars` e refs `t: "var"` | `direta` | Uso de identificador não comprova compreensão de escopo |
| `KC_DE_02` | Tipo de dado (`AREA_DE`) | *(base)* | `VariableDeclarationNode`, `ExpressionNode` / `type` em `vars`, `t: "val"` | `indireta` | Anotação visual não garante escolha adequada do tipo |
| `KC_DE_03` | Expressão (`AREA_DE`) | `uses`: `KC_DE_01`, `KC_DE_02` | `ExpressionNode` / array `exp` | `direta` | Expressão trivial gera o mesmo nó que fórmula complexa |
| `KC_DE_04` | Avaliação de expressão (`AREA_DE`) | `hasPrerequisite`: `KC_DE_03`; `uses`: `KC_DE_02` | `ExpressionNode` / operadores `op`, `opB` e `exp` aninhados | `indireta` | Processo cognitivo de precedência não é provado estaticamente |
| `KC_DE_05` | Atribuição (`AREA_DE`) | `hasPrerequisite`: `KC_DE_01`; `uses`: `KC_DE_03` | `AttrNode` / `type: "attr"` (`variable`, `exp`) | `direta` | Não comprova distinção entre atribuição destrutiva e igualdade |
| `KC_CF_01` | Estado do programa (`AREA_CF`) | `uses`: `KC_DE_01`, `KC_DE_05` | `AttrNode`, `VariableDeclarationNode` / mutações em `nodes` | `indireta` | Evolução de memória só existe em tempo de execução |
| `KC_CF_02` | Fluxo de controle (`AREA_CF`) | `hasPrerequisite`: `KC_ALG_01`; `uses`: `KC_CF_01` | `IfNode`, `WhileNode`, `ForNode` / encadeamento em `nodes` | `indireta` | Aninhamento não prova rastreamento dos caminhos de execução |
| `KC_CF_03` | Condicional (`AREA_CF`) | `hasPrerequisite`: `KC_CF_02`; `uses`: `KC_DE_03` | `IfNode` / `type: "if"` (`exp`, `nodes1`, `nodes2`) | `direta` | Não assegura correção lógica dos limites da condição |
| `KC_CF_04` | Iteração (`AREA_CF`) | `hasPrerequisite`: `KC_CF_02`; `uses`: `KC_DE_03` | `WhileNode`, `ForNode` / `type: "while"` e `type: "for"` | `direta` | Não garante terminação nem ausência de erro *off-by-one* |
| `KC_ES_01` | Entrada básica (`AREA_ES`) | *(base)* | `ReadNode` / `type: "read"` (`variable`, `message`) | `direta/indireta` | Depende da API/ambiente; não garante ordem de leitura esperada |
| `KC_ES_02` | Saída básica (`AREA_ES`) | `uses`: `KC_DE_03` | `WriteNode` / `type: "write"` (`variable`) | `direta/indireta` | Não comprova adequação do valor ou formato exibido |
| `KC_MOD_01` | Função (`AREA_MOD`) | `hasPrerequisite`: `KC_ALG_01` | `FunctionNode`, `FunctionCallNode` / array `functions` | `direta` | `Principal` (`isMain: true`) é gerada automaticamente pelo ambiente |
| `KC_MOD_02` | Parâmetro (`AREA_MOD`) | `hasPrerequisite`: `KC_MOD_01` | `ParameterNode` / array `params` em `functions` | `direta` | Declaração não prova compreensão de passagem de argumentos |
| `KC_MOD_03` | Escopo (`AREA_MOD`) | `hasPrerequisite`: `KC_DE_01` | `FunctionNode`, `VariableDeclarationNode` / isolamento de `vars` | `indireta` | Isolamento estrutural é imposto pelo iVProg, não necessariamente intencional |
| `KC_MOD_04` | Abstração (`AREA_MOD`) | `uses`: `KC_MOD_01` | `FunctionNode`, `FunctionCallNode` / funções com `isMain: false` | `indireta` | Quantidade de funções não mede coesão nem qualidade da decomposição |
| `KC_ED_01` | Sequência (`AREA_ED`) | *(base)* | `VariableDeclarationNode` / coleções ordenadas | `indireta` | Conceito amplo sem nó único no núcleo primitivo do iVProg |
| `KC_ED_02` | Array/Lista (`AREA_ED`) | `specializes`: `KC_ED_01` | `VariableDeclarationNode`, `ExpressionNode` / vetores e indexação | `direta` | Acesso indexado não prova domínio de limites (*bounds*) |
| `KC_ED_03` | String (`AREA_ED`) | `specializes`: `KC_ED_01` | `VariableDeclarationNode`, `ExpressionNode` / `type: "string"` | `direta/indireta` | Armazenar texto não comprova manipulação posicional de caracteres |
| `KC_ED_04` | Pilha (`AREA_ED`) | `specializes`: `KC_ED_01` | `VariableDeclarationNode`, `FunctionNode` / padrão LIFO | `indireta` | Sem bloco nativo; exige contexto semântico além da AST |
| `KC_ED_05` | Fila (`AREA_ED`) | `specializes`: `KC_ED_01` | `VariableDeclarationNode`, `FunctionNode` / padrão FIFO | `indireta` | Sem bloco nativo; exige contexto semântico além da AST |
| `KC_REC_01` | Recursão (`AREA_REC`) | `hasPrerequisite`: `KC_CF_03`, `KC_MOD_01` | `FunctionCallNode` / auto-chamada ao próprio `name` | `direta` | Auto-chamada não comprova caso-base atingível nem convergência |

**Quadro 4.3:** Consolidação dos 22 KCs da Ontologia ASTBITS v1.0, relações epistemológicas, mapeamento AST no iVProg e níveis de observabilidade.

A distribuição resultante dos níveis de observabilidade estrutural evidencia quantitativamente a assimetria prevista na fundamentação teórica: dentre os 22 KCs, **9 possuem observabilidade `direta`** (40,9%), **3 apresentam observabilidade `direta/indireta`** (13,6%), **9 exibem observabilidade `indireta`** (40,9%) e **1 apresenta observabilidade `baixa`** (4,5%). Esse achado reforça empiricamente a necessidade da camada mediadora `Evidence` e da separação arquitetural entre o Grafo de Conhecimento e modelos externos de estimação de proficiência.

## 5. Avaliação e Validação da Ontologia

A avaliação de uma ontologia computacional demanda verificar não apenas sua correção sintática, mas também sua consistência lógica, sua integridade estrutural e sua capacidade efetiva de responder às Questões de Competência definidas nos requisitos do domínio (NOY; MCGUINNESS, 2001). Este capítulo apresenta os resultados obtidos nas três dimensões complementares de validação conduzidas sobre `ASTBITS_KG_v1_0.owl`: validação formal em raciocinador OWL 2 DL (Seção 5.1), auditoria estrutural automatizada (Seção 5.2), Prova de Conceito instanciada a partir do iVProg (Seção 5.3), execução das inferências e consultas das CQ01–CQ06 (Seção 5.4) e discussão crítica dos resultados (Seção 5.5).

### 5.1. Validação Formal de Consistência, Satisfatibilidade e Métricas OWL

A validação lógica da ontologia `ASTBITS_KG_v1_0.owl` foi realizada no ambiente **Protégé Desktop** utilizando o raciocinador **HermiT 1.4.3.456** (GLIMM et al., 2014), baseado no cálculo de hiperquadros (*Hypertableau*).

Um resultado particularmente ilustrativo da importância do raciocínio formal durante a Engenharia de Ontologias ocorreu na primeira execução do HermiT sobre o artefato evoluído. O raciocinador acusou **inconsistência global** ($\text{owl:Thing} \sqsubseteq \text{owl:Nothing}$), cujo diagnóstico por meio do recurso *Explanation facility* do Protégé revelou uma contradição de datatypes herdada da versão preliminar `v0.4`:

1. A propriedade de dados `astbits:genericHint` encontrava-se declarada com `rdfs:range xsd:string`;
2. Em todos os 22 indivíduos de `KnowledgeComponent`, o valor literal de `astbits:genericHint` possuía o marcador de idioma `xml:lang="pt"` (por exemplo, `"..."@pt`).

Segundo a especificação formal do OWL 2 e do RDF 1.1 (W3C, 2012; W3C, 2014), todo literal acompanhado de etiqueta de idioma recebe automaticamente o datatype `rdf:langString`, cujo espaço de valores é logicamente **disjunto** de `xsd:string`. Diante da coexistência dessas duas asserções, o HermiT deduziu corretamente uma contradição. Para sanar o conflito preservando integralmente o esquema de propriedades definido na `v0.4` (`genericHint` como `owl:DatatypeProperty` de imagem `xsd:string`), removeu-se o atributo `xml:lang="pt"` dos 22 literais de `astbits:genericHint`, mantendo-se a marcação de idioma exclusivamente nas propriedades de anotação (`rdfs:label` e `rdfs:comment`), nas quais `rdf:langString` é válido.

Após essa correção e recarregamento no Protégé Desktop (versão 5.6.9, OWL API 4.5.29), a nova execução do HermiT processou toda a ontologia em **543 ms** sem alertas, confirmando **consistência global da base de conhecimento** (TBox + ABox sob `owl:AllDisjointClasses` e `owl:AllDifferent`) e **satisfatibilidade plena de todas as 18 classes** (nenhuma classe nomeada equivalente a `owl:Nothing`). O Quadro 5.1 consolida as métricas oficiais reportadas pelo painel *Ontology metrics* do Protégé, apresentando os totais assertados (sem *Show Inferences*) e os totais expandidos com inferências ativas exibidos na Figura 5.1.

| Métrica OWL (`Ontology metrics` — Protégé 5.6.9 / HermiT 1.4.3.456) | Assertado | Com Inferências (`Show Inferences`) |
| :--- | :---: | :---: |
| Total de Axiomas (*Axiom*) | **455** | **495** |
| Axiomas Lógicos (*Logical axiom count*) | **225** | **278** |
| Axiomas de Declaração (*Declaration axioms count*) | **83** | **83** |
| Classes (*Class count*) | **18** | **18** |
| Propriedades de Objeto (*Object property count*) | **15** | **15** |
| Propriedades de Dados (*Data property count*) | **6** | **6** |
| Indivíduos (*Individual count*) | **44** | **44** |
| Propriedades de Anotação (*Annotation property count*) | **3** | **3** |
| Axiomas `SubClassOf` / `DisjointClasses` | **15** / **2** | **15** / **2** |
| Propriedades Inversas / Transitivas | **4** / **4** | **4** / **4** |
| `ObjectPropertyDomain` / `ObjectPropertyRange` | **15** / **15** | **15** / **15** |
| `ClassAssertion` / `ObjectPropertyAssertion` / `DataPropertyAssertion` | **44** / **81** / **84** | **44** / **81** / **84** |
| `DifferentIndividuals` / `AnnotationAssertion` | **2** / **134** | **2** / **134** |

**Quadro 5.1:** Métricas formais oficiais de `ASTBITS_KG_v1_0.owl` verificadas no Protégé Desktop 5.6.9 com o raciocinador HermiT 1.4.3.456 (tempo de raciocínio: 543 ms).

![Métricas oficiais da Ontologia ASTBITS v1.0 no Protégé com HermiT ativo](04_Imagens_e_Anexos/figuras/fig_5_1_metricas_hermit.png)

**Figura 5.1:** Painel *Active ontology / Ontology metrics* no Protégé Desktop 5.6.9 com o raciocinador HermiT 1.4.3.456 ativo (`Reasoner active` e `Show Inferences` habilitados) em estado consistente.

### 5.2. Auditoria Estrutural do Grafo Pedagógico

De forma complementar à verificação lógica do HermiT, executou-se uma auditoria estrutural automatizada em Python sobre a serialização RDF/XML de `ASTBITS_KG_v1_0.owl` em confronto direto com a base congelada `ASTBITS_KG_v0_4_revisado.owl`. Os quatro critérios estruturais definidos na metodologia foram integralmente satisfeitos:

* **Preservação integral da Camada 1:** verificou-se identidade exata (100%) para o conjunto das 7 `KnowledgeArea`, o conjunto dos 22 `KnowledgeComponent` e todas as **48 arestas** epistemológicas revisadas na `v0.4` (22 `belongsToArea`, 10 `hasPrerequisite`, 12 `uses` e 4 `specializes`), garantindo que a evolução arquitetural não introduziu regressões no núcleo pedagógico curado;
* **Aciclicidade (DAG) das relações transitivas:** a busca em profundidade sobre os subgrafos induzidos por `hasPrerequisite` (**10 arestas**) e `specializes` (**4 arestas**) comprovou ausência total de ciclos diretos ou indiretos, assegurando que a ordenação de pré-requisitos e especializações constitui um Grafo Dirigido Acíclico (DAG) bem formado;
* **Integridade de IRIs e completude de metadados:** confirmou-se que todos os **83 IRIs** referenciados sob o namespace `https://w3id.org/astbits/ontology#` possuem declaração formal correspondente (zero IRIs órfãos e zero UUIDs residuais), que todos os 22 KCs apresentam `kcId`, `rdfs:comment` (definição operacional), `astObservability` e `genericHint` revisado (sem textos *placeholder*), e que todas as instâncias de `KnowledgeComponent`, `Evidence` e `CodeSubmission` satisfazem explicitamente as restrições existenciais da TBox;
* **Compatibilidade direta com Q-Matrix:** constatou-se que cada instância de `ProgrammingProblem` ligada via `requiresKC` aos `kcId` estáveis projeta diretamente uma linha binária $Q_{p,k} \in \{0, 1\}$, pronta para consumo por algoritmos externos de modelagem do aprendiz.

### 5.3. Prova de Conceito (PoC): Cenário Instanciado a partir do iVProg

Para avaliar a operacionalização conjunta das quatro camadas da ontologia, instanciou-se um cenário de Prova de Conceito derivado diretamente do payload JSON real do iVProg apresentado no Trecho 4.2 (Capítulo 4). A ABox da PoC compreende **15 indivíduos nomeados**:

* **Camada 2 — Tarefa:** `Problema_MediaNota` (`ProgrammingProblem`), representando um exercício introdutório que requer **7 KCs** via `requiresKC`: `KC_DE_01` (Variável), `KC_DE_02` (Tipo de dado), `KC_DE_03` (Expressão), `KC_DE_05` (Atribuição), `KC_CF_03` (Condicional), `KC_ES_01` (Entrada básica) e `KC_ES_02` (Saída básica);
* **Camada 4 — Aprendiz:** `Estudante_01` (`Student`), conectado via `makesSubmission` à submissão analisada;
* **Camada 3 — Observação (Submissão e Nós AST):** `Submissao_01` (`CodeSubmission`), vinculada via `solves` a `Problema_MediaNota` e contendo 6 elementos sintáticos extraídos do JSON do iVProg (`containsASTElement`): `AST_Func_Principal` (`FunctionNode`), `AST_Var_nota` (`VariableDeclarationNode`), `AST_Read_1` (`ReadNode`), `AST_If_2` (`IfNode`), `AST_Exp_nota_gt_7` (`ExpressionNode`) e `AST_Write_3` (`WriteNode`);
* **Camada 3 — Observação (Evidências Estruturais):** 6 instâncias de `Evidence` (`Evid_Sub01_Variavel`, `Evid_Sub01_TipoDado`, `Evid_Sub01_Entrada`, `Evid_Sub01_Condicional`, `Evid_Sub01_Expressao` e `Evid_Sub01_Saida`), todas rastreadas via `derivedFrom` a `Submissao_01`, geradas pelos respectivos nós AST (`generatesEvidence`) e vinculadas aos KCs correspondentes (`providesEvidenceFor`).

O Quadro 5.2 sintetiza o cruzamento entre a projeção Q-Matrix de `Problema_MediaNota` e as evidências estruturais extraídas de `Submissao_01`.

| KC Requerido (`Problema_MediaNota`) | $Q_{p,k}$ | Nó AST Observado (`Submissao_01`) | Instância de `Evidence` | Tipo de Evidência | Cobertura Estrutural |
| :--- | :---: | :--- | :--- | :---: | :---: |
| `KC_DE_01` — Variável | 1 | `AST_Var_nota` (`vars`) | `Evid_Sub01_Variavel` | `direta` | Evidenciado |
| `KC_DE_02` — Tipo de dado | 1 | `AST_Var_nota` (`vars`) | `Evid_Sub01_TipoDado` | `indireta` | Evidenciado |
| `KC_DE_03` — Expressão | 1 | `AST_Exp_nota_gt_7` (`exp`) | `Evid_Sub01_Expressao` | `direta` | Evidenciado |
| `KC_DE_05` — Atribuição | 1 | *(nenhum nó `AttrNode`)* | *(ausente)* | — | **Sem evidência AST** |
| `KC_CF_03` — Condicional | 1 | `AST_If_2` (`if`) | `Evid_Sub01_Condicional` | `direta` | Evidenciado |
| `KC_ES_01` — Entrada básica | 1 | `AST_Read_1` (`read`) | `Evid_Sub01_Entrada` | `direta` | Evidenciado |
| `KC_ES_02` — Saída básica | 1 | `AST_Write_3` (`write`) | `Evid_Sub01_Saida` | `direta` | Evidenciado |

**Quadro 5.2:** Projeção Q-Matrix de `Problema_MediaNota` confrontada com as evidências estruturais instanciadas em `Submissao_01`.

### 5.4. Verificação das Inferências e Resposta às Questões de Competência (CQ01–CQ06)

Com o raciocinador HermiT ativo sobre a ontologia povoada pela PoC, verificou-se inicialmente a geração automática de inferências na ABox (exibidas em destaque amarelo no painel *Property assertions* do Protégé Desktop):

* **Transitividade de `hasPrerequisite`:** no indivíduo `astbits:KC_REC_01` (*Recursão*), além dos dois pré-requisitos assertados explicitamente (`KC_CF_03` e `KC_MOD_01`), o HermiT deduziu automaticamente os pré-requisitos indiretos **`astbits:KC_CF_02`** (*Fluxo de controle*) e **`astbits:KC_ALG_01`** (*Conceito de algoritmo*);
* **Propriedades Inversas:** em `astbits:AREA_ALG`, o raciocinador inferiu automaticamente `astbits:hasKnowledgeComponent astbits:KC_ALG_01`; em `astbits:KC_ALG_01`, preencheu automaticamente `astbits:isPrerequisiteOf` apontando para todos os KCs que dependem direta ou transitivamente de algoritmo (`KC_CF_02`, `KC_CF_03`, `KC_CF_04`, `KC_MOD_01`, `KC_MOD_02` e `KC_REC_01`); e nos KCs evidenciados na PoC (como `astbits:KC_CF_03`), materializou automaticamente a inversa `astbits:hasEvidence`.

![Inferências transitivas do HermiT no indivíduo KC_REC_01](04_Imagens_e_Anexos/figuras/fig_5_2_inferencias_kc_rec_01.png)

**Figura 5.2:** Painéis *Description* e *Property assertions* do indivíduo `astbits:KC_REC_01` no Protégé Desktop, destacando em amarelo os pré-requisitos transitivos inferidos automaticamente pelo HermiT (`astbits:KC_ALG_01` e `astbits:KC_CF_02`) e os axiomas `Different Individuals`.

Na etapa seguinte, avaliaram-se formalmente todas as seis Questões de Competência por meio de **DL Query** (executada diretamente no Protégé Desktop 5.6.9 com HermiT ativo) e de consultas **SPARQL 1.1** (especificadas segundo o padrão W3C e verificadas programaticamente sobre a serialização RDF/XML, em virtude de incompatibilidade conhecida do *SPARQL Query Plugin 3.0.0* no Protégé 5.6.9). A seguir ilustram-se as formulações representativas da bateria de testes:

* **CQ01 em DL Query (Protégé, opção *Instances*):**
  ```text
  astbits:isPrerequisiteOf value astbits:KC_REC_01
  ```
  Retornou exatamente `4 of 4` instâncias: `astbits:KC_ALG_01`, `astbits:KC_CF_02`, `astbits:KC_CF_03` e `astbits:KC_MOD_01`, confirmando o fechamento transitivo bidirecional.

![Execução da CQ01 via DL Query no Protégé Desktop](04_Imagens_e_Anexos/figuras/fig_5_3_dl_query_cq01.png)

**Figura 5.3:** Execução da Questão de Competência CQ01 na aba *DL Query* do Protégé Desktop (`astbits:isPrerequisiteOf value astbits:KC_REC_01`, opção *Instances*), retornando exatamente as 4 instâncias esperadas (`KC_ALG_01`, `KC_CF_02`, `KC_CF_03` e `KC_MOD_01`).

* **CQ05 em SPARQL (rastreabilidade `Submissão → AST → Evidência → KC`):**
  ```sparql
  PREFIX astbits: <https://w3id.org/astbits/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT ?astNode ?nodeType ?evid ?evidType ?kcId ?kcLabel
  WHERE {
    astbits:Submissao_01 astbits:containsASTElement ?astNode .
    ?astNode astbits:astNodeType ?nodeType ;
             astbits:generatesEvidence ?evid .
    ?evid astbits:derivedFrom astbits:Submissao_01 ;
          astbits:evidenceType ?evidType ;
          astbits:providesEvidenceFor ?kc .
    ?kc astbits:kcId ?kcId ;
        rdfs:label ?kcLabel .
  }
  ORDER BY ?kcId
  ```

* **CQ06 em SPARQL (cobertura estrutural frente à Q-Matrix do problema):**
  ```sparql
  PREFIX astbits: <https://w3id.org/astbits/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT ?kcId ?label
  WHERE {
    astbits:Submissao_01 astbits:solves ?prob .
    ?prob astbits:requiresKC ?kc .
    ?kc astbits:kcId ?kcId ;
        rdfs:label ?label .
    FILTER NOT EXISTS {
      ?evid astbits:derivedFrom astbits:Submissao_01 ;
            astbits:providesEvidenceFor ?kc .
    }
  }
  ORDER BY ?kcId
  ```

O Quadro 5.3 consolida o resultado verificado para cada uma das seis Questões de Competência da ontologia.

| CQ | Objeto da Verificação | Mecanismo Utilizado | Resultado Obtido sobre `ASTBITS_KG_v1_0.owl` | Situação |
| :---: | :--- | :--- | :--- | :---: |
| **CQ01** | Pré-requisitos diretos e transitivos de `KC_REC_01` | HermiT + DL Query / SPARQL | `KC_ALG_01`, `KC_CF_02`, `KC_CF_03`, `KC_MOD_01` (4/4 instâncias) | **Atendida** |
| **CQ02** | KCs de `AREA_ED` e especializações de `KC_ED_01` | HermiT + DL Query / SPARQL | 5 KCs em `AREA_ED`; 4 especializam `KC_ED_01` (`KC_ED_02`–`05`) | **Atendida** |
| **CQ03** | Mobilização `uses` sem precedência `hasPrerequisite` em `KC_CF_04` | SPARQL | `KC_DE_03` (*Expressão*) | **Atendida** |
| **CQ04** | Projeção Q-Matrix de `Problema_MediaNota` | HermiT + DL Query / SPARQL | 7 KCs requeridos (`KC_CF_03`, `KC_DE_01`–`03`, `KC_DE_05`, `KC_ES_01`–`02`) | **Atendida** |
| **CQ05** | Rastreabilidade `Submissao_01 → AST → Evidence → KC` | SPARQL + Inversa `hasEvidence` | 6 evidências rastreadas para 6 KCs distintos | **Atendida** |
| **CQ06** | Cobertura estrutural (`requiresKC` vs. evidências observadas) | SPARQL (`FILTER NOT EXISTS`) | `KC_DE_05` (*Atribuição*) identificado sem evidência estrutural | **Atendida** |

**Quadro 5.3:** Síntese da validação funcional das Questões de Competência (CQ01–CQ06) sobre a Ontologia ASTBITS v1.0.

### 5.5. Discussão Crítica dos Resultados

Os resultados obtidos demonstram que a Ontologia ASTBITS v1.0 alcança elevado rigor formal e aderência arquitetural, mas também suscitam três reflexões críticas relevantes para a interpretação adequada do artefato:

1. **Valor da validação formal contínua em OWL 2:** o episódio da detecção do conflito `rdf:langString` vs. `xsd:string` em `genericHint` evidencia que arquivos RDF/XML sintaticamente bem formados podem ocultar incompatibilidades lógicas severas, detectáveis apenas mediante verificação em raciocinadores completos para OWL 2 DL como o HermiT. A resolução desse defeito elevou a maturidade técnica do artefato frente à base preliminar `v0.4`;
2. **Complementaridade entre OWA (HermiT/DL Query) e consultas em grafo fechado (SPARQL):** enquanto inferências monotônicas sobre a rede epistemológica (CQ01, CQ02, CQ04 e propriedades inversas) são resolvidas nativamente pelo raciocinador sob a Hipótese do Mundo Aberto, verificações de cobertura por ausência de evidência estrutural (CQ06) ou exclusão relacional (CQ03) encontram sua expressão natural em consultas SPARQL com `FILTER NOT EXISTS`, evitando antipadrões como a inserção artificial de axiomas de fechamento (*Closure Axioms*) na TBox;
3. **Fronteira entre validação formal e validação empírica:** embora a Prova de Conceito opere sobre uma submissão realística do iVProg e todas as 6 CQs tenham sido plenamente atendidas, a validação conduzida neste trabalho possui caráter lógico-estrutural e funcional. A calibração empírica de aspectos pedagógicos — em particular, a pertinência didática da transitividade de `hasPrerequisite` em cadeias longas e a observabilidade indireta/baixa presente em 45,5% dos KCs — dependerá de experimentos futuros com grandes volumes de submissões reais de estudantes de CS1.

---

## 6. Considerações Finais

### 6.1. Síntese das Contribuições e Atendimento aos Objetivos

Este Trabalho de Conclusão de Curso abordou o problema do *gap* semântico entre representações sintáticas de programas (ASTs) e conceitos pedagógicos no ensino introdutório de programação (CS1), respondendo à questão de pesquisa proposta por meio do projeto, formalização e validação da **Ontologia ASTBITS v1.0** (`ASTBITS_KG_v1_0.owl`).

Todos os quatro objetivos específicos estabelecidos no Capítulo 1 foram integralmente atingidos:

1. **Arquitetura ontológica em quatro camadas:** formalizou-se em OWL 2 DL a separação rigorosa entre Domínio (`KnowledgeArea`, `KnowledgeComponent`), Tarefa (`ProgrammingProblem`), Observação (`CodeSubmission`, `ASTElement`, `Evidence`) e Interface com Aprendiz (`Student`), codificando axiomaticamente os princípios $\text{AST} \neq \text{KC}$, $\text{Evidência} \neq \text{Domínio}$ e $\text{Grafo} \neq \text{Proficiência}$;
2. **Consolidação e axiomatização do núcleo de domínio:** preservou-se integralmente a curadoria par a par da versão preliminar `v0.4` (22 KCs, 7 Áreas e 48 arestas epistemológicas), expandindo o artefato para 455 axiomas assertados (495 com inferências; 225 lógicos assertados e 278 inferidos), 18 classes, 15 propriedades de objeto (incluindo 4 inversas), 6 propriedades de dados, axiomas `AllDisjointClasses`, `AllDifferent`, restrições existenciais e correção formal da tipagem OWL 2 em `genericHint`;
3. **Dicionário Operacional dos 22 KCs e mapeamento ao iVProg:** especificou-se operacionalmente cada um dos 22 KCs em cinco dimensões padronizadas, conectando-os às 11 subclasses sintáticas extraídas do esquema JSON real do iVProg e classificando seu grau de observabilidade estrutural;
4. **Validação formal, estrutural e funcional:** comprovou-se consistência global e satisfatibilidade no raciocinador HermiT 1.4.3.456 (em 543 ms), aciclicidade (DAG) de `hasPrerequisite` e `specializes`, integridade de 83/83 IRIs sem UUIDs e atendimento pleno às seis Questões de Competência (CQ01–CQ06) via DL Query e SPARQL sobre a Prova de Conceito.

Como contribuição central, a pesquisa disponibiliza um artefato ontológico limpo, padronizado segundo recomendações W3C, semanticamente auditado e desacoplado de linguagens específicas na camada de domínio, oferecendo base sólida para o ecossistema de pesquisa em Sistemas Tutores Inteligentes voltados ao ensino de programação.

### 6.2. Limitações Explícitas

Em coerência com a delimitação metodológica adotada e com a especificação ASTBITS v1, explicita-se que a Ontologia ASTBITS v1.0:

* Não modela, classifica nem infere *misconceptions* (erros conceituais) de estudantes;
* Não calcula nem armazena estimativas probabilísticas de proficiência ou evolução temporal da aprendizagem;
* Opera exclusivamente sobre a estrutura sintática estática de submissões, não substituindo compiladores nem testes funcionais em tempo de execução;
* Foi avaliada em regime de validação formal e Prova de Conceito controlada, sem validação empírica em larga escala com turmas reais de CS1;
* Reflete a limitação intrínseca da análise estática de ASTs, na qual 10 dos 22 KCs (45,5%) apresentam observabilidade `indireta` ou `baixa` e demandam sinais complementares externos.

### 6.3. Trabalhos Futuros

A fundação ontológica consolidada neste trabalho viabiliza quatro frentes prioritárias de continuidade:

1. **Desenvolvimento do extrator/parser automatizado (integração Moodle/iAssign):** implementação de um componente externo (em Python com `Owlready2`/`RDFlib` ou em Java com `Apache Jena`/`OWL API`) responsável por ler automaticamente os payloads JSON da coluna `mdl_iassign_submission.answer`, instanciar `CodeSubmission`, `ASTElement` e `Evidence` sobre `ASTBITS_KG_v1_0.owl` e executar consultas SPARQL em produção;
2. **Acoplamento a modelos de *Student Modeling / Knowledge Tracing*:** integração das evidências estruturais rastreadas por `kcId` e da Q-Matrix (`requiresKC`) a algoritmos de estimação de proficiência (como *Bayesian Knowledge Tracing* – BKT ou *Deep Knowledge Tracing* – DKT) para subsidiar módulos de Orientação Contextual Adaptativa no Moodle;
3. **Validação empírica da topologia pedagógica:** realização de estudos com dados reais de estudantes de CS1 para avaliar empiricamente a força das arestas de `hasPrerequisite` (incluindo sua propriedade transitiva) e a eventual adoção de pesos contínuos na Q-Matrix ($Q_{p,k} \in [0, 1]$);
4. **Extensão modular de domínio e multilinguagem:** incorporação controlada de novos KCs (como *Busca* e *Ordenação*, previstos como extensão na especificação ASTBITS v1) e criação de módulos especializados de `ASTElement` para outras linguagens introdutórias (como Python e C), preservando intacta a Camada 1 do grafo.

---

## Referências

ABU-SALIH, B.; ALOTAIBI, S. A systematic literature review of knowledge graph construction and application in education. **Heliyon**, v. 10, n. 3, e25383, fev. 2024. DOI: 10.1016/j.heliyon.2024.e25383.

ALMEIDA, M. B. **Ontologia na prática**: projeto, metodologia e construção. Vol. 1. Belo Horizonte: UFMG, 2020.

ANTONIOU, G.; VAN HARMELEN, F. **A Semantic Web Primer**. Cambridge: MIT Press, 2004.

BAADER, F.; CALVANESE, D.; MCGUINNESS, D. L.; NARDI, D.; PATEL-SCHNEIDER, P. F. (ed.). **The Description Logic Handbook**: Theory, Implementation, and Applications. Cambridge: Cambridge University Press, 2003.

BARNES, T. The Q-matrix method: Mining student response data for knowledge. In: **Proceedings of the AAAI-2005 Workshop on Educational Data Mining**. Pittsburgh: AAAI Press, 2005. p. 1–8.

BRACHMAN, R. J.; LEVESQUE, H. J. **Knowledge Representation and Reasoning**. San Francisco: Morgan Kaufmann, 2004.

DU BOULAY, B. Some difficulties of learning to program. **Journal of Educational Computing Research**, v. 2, n. 1, p. 57–73, 1986.

FRANKFORD, E.; ANTENSTEINER, T.; VIERHAUSER, M.; SAUERWEIN, C.; WALLNER, V.; GROHER, I.; PLÖSCH, R.; BREU, R. A Survey on Feedback Types in Automated Programming Assessment Systems. **ACM Transactions on Computing Education (TOCE)**, v. 26, n. 1, art. 14, 2025. DOI: 10.1145/3773911.

GLIMM, B.; HORROCKS, I.; MOTIK, B.; STOILOS, G.; WANG, Z. HermiT: An OWL 2 Reasoner. **Journal of Automated Reasoning**, v. 53, n. 3, p. 245–269, out. 2014.

GRUBER, T. R. A translation approach to portable ontology specifications. **Knowledge Acquisition**, v. 5, n. 2, p. 199–220, jun. 1993.

HITZLER, P.; KRÖTZSCH, M.; RUDOLPH, S. **Foundations of Semantic Web Technologies**. Boca Raton: CRC Press / Chapman & Hall, 2009.

JAHN, G. F.; CAVALHEIRO, G. G. H. Ontologias educacionais para Computação: modelagem de conceitos de pensamento computacional e programação paralela alinhada à BNCC-COMP. **Revista Aracê**, v. 7, n. 10, out. 2025. Disponível em: https://periodicos.newsciencepubl.com/arace/article/view/9013.

KEUNING, H.; HEEREN, B.; JEURING, J. A systematic literature review of automated feedback generation for programming exercises. **ACM Transactions on Computing Education (TOCE)**, v. 19, n. 1, p. 1–43, set. 2018. DOI: 10.1145/3231711.

KOEDINGER, K. R.; CORBETT, A. T.; PERFETTI, C. The Knowledge-Learning-Instruction framework: Bridging the science-practice chasm to enhance robust student learning. **Cognitive Science**, v. 36, n. 5, p. 757–798, jul. 2012.

MIZOGUCHI, R.; BOURDEAU, J. Using ontological engineering to overcome common AI-ED problems. **International Journal of Artificial Intelligence in Education (IJAIED)**, v. 11, n. 2, p. 107–121, 2000.

NOY, N. F.; MCGUINNESS, D. L. **Ontology Development 101**: A Guide to Creating Your First Ontology. Stanford Knowledge Systems Laboratory Technical Report KSL-01-05, Stanford University, mar. 2001.

RAHAYU, N. W.; FERDIANA, R.; KUSUMAWARDANI, S. S. A systematic review of ontology use in E-Learning recommender system. **Computers and Education: Artificial Intelligence**, v. 3, 100047, 2022. DOI: 10.1016/j.caeai.2022.100047.

ROBINS, A.; ROUNTREE, J.; ROUNTREE, N. Learning and teaching programming: A review and discussion. **Computer Science Education**, v. 13, n. 2, p. 137–172, 2003.

SIRIN, E.; PARSIA, B.; GRAU, B. C.; KALYANPUR, A.; KATZ, Y. Pellet: A practical OWL-DL reasoner. **Journal of Web Semantics**, v. 5, n. 2, p. 51–53, jun. 2007.

SOLOWAY, E. Learning to program = learning to construct mechanisms and explanations. **Communications of the ACM**, v. 29, n. 9, p. 850–858, set. 1986.

SOSNOVSKY, S.; DICHEVA, D. Ontological technologies for user modelling. **International Journal of Metadata, Semantics and Ontologies**, v. 5, n. 1, p. 32–71, 2010.

STUDER, R.; BENJAMINS, V. R.; FENSEL, D. Knowledge engineering: Principles and methods. **Data & Knowledge Engineering**, v. 25, n. 1–2, p. 161–197, mar. 1998.

TATSUOKA, K. K. Rule space: An approach for dealing with misconceptions based on item response theory. **Journal of Educational Measurement**, v. 20, n. 4, p. 345–354, 1983.

TSARKOV, D.; HORROCKS, I. FaCT++ Description Logic Reasoner: System Description. In: **Automated Reasoning (IJCAR 2006)**. Lecture Notes in Computer Science, v. 4130. Berlin: Springer, 2006. p. 292–297.

W3C. **OWL 2 Web Ontology Language Document Overview (Second Edition)**. W3C Recommendation, 11 dez. 2012. Disponível em: https://www.w3.org/TR/owl2-overview/.

W3C. **SPARQL 1.1 Query Language**. W3C Recommendation, 21 mar. 2013. Disponível em: https://www.w3.org/TR/sparql11-query/.

W3C. **RDF 1.1 Concepts and Abstract Syntax**. W3C Recommendation, 25 fev. 2014. Disponível em: https://www.w3.org/TR/rdf11-concepts/.

---

## Glossário

* **ABox (*Assertional Box*):** Conjunto de asserções factuais de uma ontologia referentes a indivíduos nomeados, suas pertinências a classes e seus relacionamentos concretos.
* **Árvore de Sintaxe Abstrata (AST):** Representação hierárquica em árvore da estrutura sintática de um programa de computador, preservando comandos, declarações e expressões enquanto omite detalhes lexicais superficiais.
* **Axioma:** Declaração lógica formal em uma ontologia que estabelece regras, restrições ou verdades estruturais sobre classes, propriedades ou indivíduos (como disjunção, transitividade ou restrições existenciais).
* **Componente de Conhecimento (KC):** Unidade atômica de conceito, princípio ou habilidade cognitiva de um domínio instrucional mobilizada na resolução de tarefas.
* **Consistência Lógica:** Propriedade formal de uma ontologia para a qual existe pelo menos uma interpretação (modelo) que satisfaz simultaneamente todos os axiomas da TBox e todas as asserções da ABox, sem contradições.
* **DL Query:** Mecanismo de consulta baseado na sintaxe *Manchester OWL* que avalia expressões de classes diretamente sobre o modelo inferido por um raciocinador lógico no ambiente Protégé.
* **Evidência Estrutural (`Evidence`):** Entidade observacional mediadora extraída de um elemento da AST e vinculada a uma submissão e a um KC, representando indício estrutural de uso sem afirmar domínio conceitual.
* **Grafo de Conhecimento (*Knowledge Graph*):** Representação estruturada de conhecimento na forma de grafo direcionado e rotulado (tipicamente sobre triplas RDF), enriquecida por um esquema semântico formal.
* **Hipótese do Mundo Aberto (OWA):** Premissa semântica adotada pela linguagem OWL segundo a qual a ausência de uma afirmação na base de conhecimento indica desconhecimento, e não falsidade.
* **Hipótese do Nome Único (UNA):** Premissa segundo a qual identificadores distintos denotam obrigatoriamente entidades distintas; não é assumida por padrão em OWL 2, exigindo axiomas explícitos como `owl:AllDifferent`.
* **Lógica de Descrição (DL):** Família de linguagens formais baseadas em fragmentos decidíveis da lógica de primeira ordem que fornece a fundamentação matemática da linguagem OWL 2 DL.
* **Observabilidade AST:** Grau em que um Componente de Conhecimento pode ser evidenciado diretamente a partir da estrutura estática de uma Árvore de Sintaxe Abstrata (`direta`, `direta/indireta`, `indireta` ou `baixa`).
* **Ontologia Computacional:** Especificação formal e explícita de uma conceitualização compartilhada de um domínio, estruturada em classes, relações, instâncias e axiomas legíveis e processáveis por máquina.
* **Q-Matrix:** Matriz binária (ou ponderada) que relaciona cada problema avaliativo aos Componentes de Conhecimento requeridos para sua resolução.
* **Questão de Competência (CQ):** Pergunta em linguagem natural formulada na etapa de especificação de requisitos que a ontologia deve ser capaz de responder formalmente após sua construção.
* **Raciocinador (*Reasoner*):** Motor de inferência lógica (como HermiT, Pellet ou FaCT++) que verifica consistência, satisfatibilidade de classes e deduz novos fatos implícitos a partir dos axiomas de uma ontologia OWL.
* **Satisfatibilidade de Classe:** Condição em que uma classe pode admitir pelo menos um indivíduo sem violar os axiomas da ontologia (isto é, não é equivalente a `owl:Nothing`).
* **SPARQL:** Linguagem padronizada pelo W3C para formulação de consultas sobre grafos RDF por meio de casamento de padrões de triplas, caminhos de propriedades e filtros.
* **Subsunção:** Relação hierárquica formal ($C \sqsubseteq D$) que determina que toda instância da classe $C$ pertence obrigatoriamente à classe $D$.
* **TBox (*Terminological Box*):** Componente intensional de uma ontologia que concentra as definições de classes, hierarquias, propriedades e axiomas estruturais do domínio.
* **Tripla Semântica:** Unidade básica de representação do modelo RDF formada pela terna ordenada $\langle \text{Sujeito}, \text{Predicado}, \text{Objeto} \rangle$.


