# Anotações de Fundamentação Teórica - Ontologias

---

## 1. XML (Extensible Markup Language)

* **O que é:** Uma linguagem de marcação padronizada pelo W3C projetada para armazenar e transportar dados estruturados, sendo legível tanto por seres humanos quanto por máquinas.
* **Como funciona:**
  * Baseia-se em uma hierarquia de elementos delimitados por tags configuráveis (`<tag>conteúdo</tag>`), organizados em uma estrutura de árvore.
  * Possui suporte a esquemas de validação sintática (DTD, XML Schema/XSD).
* **Papel nas Ontologias:** Fornece a camada sintática de transporte para linguagens semânticas (ex.: sintaxe `RDF/XML`). Não expressa semântica diretamente (a máquina lê as tags, mas não infere o significado intrínseco dos conceitos).

---

## 2. Grafos RDF (Resource Description Framework)

* **O que são:** O modelo de dados padrão do W3C para representar informações e recursos na Web Semântica na forma de **grafos direcionados e rotulados**.
* **Como funcionam:**
  * Baseiam-se em declarações na forma de **Triplas Semânticas**: `(Sujeito, Predicado, Objeto)`:
    * **Sujeito:** O recurso a ser descrito (identificado por uma URI/IRI).
    * **Predicado:** A propriedade, relação ou característica (identificada por uma URI/IRI).
    * **Objeto:** O valor associado (pode ser outro recurso/URI ou um dado literal como texto, número ou data).
  * A conexão entre múltiplas triplas forma o grafo de conhecimento.
  * **Formatos de Serialização Comuns:** Turtle (`.ttl`), N-Triples (`.nt`), JSON-LD (`.jsonld`) e RDF/XML (`.rdf`).

---

## 3. OWL (Web Ontology Language)

* **O que é:** A linguagem formal padrão do W3C para modelar e publicar ontologias computacionais. É construída sobre RDF/RDFS e fundamentada em **Lógicas de Descrição (Description Logics - DL)**.
* **Como funciona:**
  * Expande a expressividade do RDF/RDFS, permitindo descrever o domínio com rigor lógico e semântica rica:
    * **Hierarquias de Classes:** Classes e subclasses com axiomas formais.
    * **Propriedades de Objeto (Object Properties):** Relações formais entre instâncias (transitivas, simétricas, reflexivas, funcionais, inversas).
    * **Propriedades de Dados (Data Properties):** Atributos associados a tipos de dados literais.
    * **Axiomas Lógicos e Restrições:** Disjunção entre classes (`owl:disjointWith`), equivalência (`owl:equivalentClass`), restrições de cardinalidade (mínimo, máximo, exatamente).
  * **Raciocínio Automático (Inference / Reasoning):** Permite o uso de motores de inferência (*Reasoners*) para deduzir novos fatos não explícitos e verificar a consistência lógica do modelo.

---

## 4. Protégé

* **O que é:** O ambiente integrado de desenvolvimento (IDE) e editor de ontologias open-source mais consolidado na academia e na indústria, mantido pelo *Stanford Center for Biomedical Informatics Research* (BMIR).
* **Como funciona:**
  * Oferece interface gráfica intuitiva para modelagem completa de ontologias em OWL e RDF sem necessidade de manipular arquivos de código manualmente.
  * Gerencia classes, hierarquias taxonômicas, propriedades de objeto/dados, restrições e indivíduos.
  * Integração nativa com raciocinadores lógicos (*HermiT*, *Pellet*, *FaCT++*) para validação de consistência e classificação automática da ontologia.
  * Suporte a extensões e plugins (ex.: visualização com *OntoGraf*, regras em *SWRLTab*).
* **Alternativas:**
  * **WebProtégé:** Versão web colaborativa em nuvem do próprio Protégé, facilitando o trabalho em equipe pelo navegador.
  * **TopBraid Composer:** Ambiente profissional baseado na plataforma Eclipse com forte foco em padrões corporativos e SHACL.
  * **VocBench:** Ferramenta web colaborativa (mantida pela União Europeia) voltada à gestão de vocabulários, tesauros (SKOS) e ontologias.
  * **Bibliotecas Programáticas:**
    * **Python:** `Owlready2` (ideal para manipular ontologias e reasoners em código Python) e `RDFlib`.
    * **Java:** `Apache Jena` e `OWL API` (padrão de mercado para integração em nível de backend).

---

## 5. Próximos Passos / Tarefas

* [ ] Fazer/Encontrar uma revisão sistemática: **"Ontologias para o Ensino de Programação"** (últimos 3 anos) — IEEE, ACM, Scopus.
    * Não foi identificada uma RSL recente (últimos 3 anos) focada exclusivamente na interseção direta entre "Ontologias" e "Ensino de Programação Básica / AST". No entanto, foram localizados artigos que abordam temas complementares.
    * Possível Lacuna: A literatura recente divide-se em duas frentes: (1) RSLs sobre Grafos de Conhecimento na Educação em geral (ex.: Heliyon, 2024) e (2) RSLs e Surveys sobre Feedback Automatizado em Programação (ex.: ACM, 2024/2025).


## 6. Mapeamento Bibliográfico e Artigos Encontrados

---

### 6.1. Revisões Sistemáticas da Literatura (RSL) e Surveys Recentes

#### 1. A Systematic Literature Review of Knowledge Graph Construction and Application in Education
* **Tipo:** Revisão Sistemática da Literatura (RSL)
* **Ano:** Fevereiro de 2024 (ScienceDirect / Heliyon)
* **Conteúdo:** Mapeia a construção e aplicação de Grafos de Conhecimento no contexto educacional recente, servindo de fundamentação contemporânea para o uso de representações semânticas na educação.
* **Link:** https://www.sciencedirect.com/science/article/pii/S2405844024014142

#### 2. A Systematic Review of Ontology Use in E-Learning Recommender System
* **Tipo:** Revisão Sistemática da Literatura (RSL)
* **Ano:** 2022 (ScienceDirect / Computers and Education: Artificial Intelligence)
* **Conteúdo:** Analisa a estruturação de ontologias em ambientes inteligentes de aprendizagem (E-Learning) e subsidia o modelo pedagógico de recomendação e personalização do ensino.
* **Link:** https://www.sciencedirect.com/science/article/pii/S2666920X22000029

#### 3. A Survey on Feedback Types in Automated Programming Assessment Systems
* **Tipo:** Survey / Revisão de Literatura
* **Ano:** Dezembro de 2024 / 2025 (ACM Computing Surveys)
* **Conteúdo:** Apresenta uma taxonomia moderna dos tipos de feedback em sistemas de avaliação automática de programação.
* **Link:** https://dl.acm.org/doi/10.1145/3773911

---

### 6.2. Referência Seminal Obrigatória (Base Conceitual de Feedback e Código)

#### 4. A Systematic Literature Review of Automated Feedback Generation for Programming Exercises
* **Autores:** Hieke Keuning, Bastiaan Heeren, Johan Jeuring
* **Tipo:** Revisão Sistemática da Literatura (RSL Seminal)
* **Ano:** Setembro de 2018 (ACM Transactions on Computing Education - TOCE)
* **Conteúdo:** Categoriza a análise de código de estudantes e a extração de árvores sintáticas (AST) para feedback pedagógico, integrando a fundamentação teórica já adotada na pesquisa.
* **Link:** https://dl.acm.org/doi/10.1145/3231711

---

### 6.3. Trabalhos Correlatos (Domínio de Programação e Avaliação Automática)

#### 5. Ontologias Educacionais para Computação: Modelagem de Conceitos de Pensamento Computacional e Programação Paralela Alinhada à BNCC-COMP
* **Tipo:** Artigo de Pesquisa / Modelagem Ontológica
* **Ano:** Outubro de 2025 (Revista Aracé)
* **Conteúdo:** Fornece um referencial nacional sobre a modelagem ontológica formal de conceitos de computação e algoritmos para a educação básica.
* **Link:** https://periodicos.newsciencepubl.com/arace/article/view/9013

#### 6. Automated Assessment System for Programming Courses: A Case Study for Teaching Data Structures and Algorithms
* **Tipo:** Estudo de Caso
* **Ano:** Agosto de 2023 (ResearchGate)
* **Conteúdo:** Apresenta um estudo de caso empírico sobre automação de testes, avaliação de código e correção em disciplinas de programação introdutória.
* **Link:** https://www.researchgate.net/publication/373153167_Automated_assessment_system_for_programming_courses_a_case_study_for_teaching_data_structures_and_algorithms

---

### 6.4. Documentos e Referências Internas do Projeto

* **Artigo em desenvolvimento:** Manuscrito do Prof. Rodrigo Otavio Ribeiro Hagstrom.
* **Tese Prof. Hagstrom:** [pg21a29TeseProfHagstrom.pdf](file:///c:/Users/jezie/Documents/TCC_Ontologia/TCC_Ontologia/Artigos/pg21a29TeseProfHagstrom.pdf) (Capítulo 1: Fundamentação teórica de Ontologias, Grafos de Conhecimento e vinculação semântica com Árvores de Sintaxe Abstrata - AST).
* **Referência Metodológica:** Livro *"Ontologia na prática – projeto, metodologia e construção – Vol. 01"* (Maurício Barcellos Almeida).

---

### 6.5. Recursos Didáticos e Cursos de Apoio (Capacitação Prática)

* **Curso:** Introdução a Ontologias e à Web Semântica (LIG948D)
  * **Instituição:** Faculdade de Letras da Universidade Federal de Minas Gerais (FALE/UFMG)
  * **Instrutor:** [Prof. Dr. Thiago Castro Ferreira](https://www.youtube.com/@Thicasfer)
  * **Formato:** Playlist no YouTube (29 aulas em vídeo)
  * **Foco:** Fundamentação teórica da Web Semântica, lógica para representação do conhecimento, ontologias formais e modelagem prática no Protégé.
  * **Link:** https://www.youtube.com/playlist?list=PLLrlHSmC0Mw6lEj060psXrt3BSATBFVzV

> [!tip] **Definição**
> Uma ontologia é um "mapa mental formal" que ensina ao computador os conceitos, os relacionamentos e as regras lógicas de um domínio do conhecimento, em uma linguagem padronizada (OWL) que tanto humanos quanto algoritmos entendem.

> [!success] **Ex.: No Google**
> Sabe quando você pesquisa uma pessoa ou filme no Google e aparece aquele quadro lateral com foto, cônjuge, idade e filmes relacionados? Aquilo é o Google Knowledge Graph (um grafo ontológico gigantesco).

> [!todo] **Objetivo**
> Criar a base de inteligência semântica que permite ao computador entender o que o aluno está tentando fazer no código e diagnosticar com precisão onde está a dúvida dele.