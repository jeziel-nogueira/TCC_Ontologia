#  TCC: Ontologias no Ensino de Programação (iVProg)

Bem-vindo ao repositório de conhecimento do Trabalho de Conclusão de Curso! 

Este projeto investiga a aplicação de **Ontologias e Grafos de Conhecimento** para fornecer feedbacks pedagógicos automatizados no ensino introdutório de programação. O sistema analisa Árvores de Sintaxe Abstrata (ASTs) extraídas dos códigos dos estudantes no ambiente visual **iVProg** (integrado ao Moodle via módulo iAssign), com o intuito de diagnosticar erros conceituais (*misconceptions*) e identificar defasagens.

---

##  Documentos de Gestão do TCC
Arquivos principais que norteiam o projeto e a escrita da monografia.
* **[Escopo e Objetivo (Estrela-Guia/Anti TDAH)](Escopo_e_Objetivo_TCC.md):** O principal objetivo, o que está e o que (eu acho que) não está no escopo do trabalho.
* **[Estrutura do TCC (Rascunho Oficial)](Estrutura_do_TCC.md):** O sumário oficial da monografia e os rascunhos casuais em desenvolvimento de cada capítulo.

---

##  Índice e Navegação

### [1. Fundamentação Teórica](01_Fundamentacao_Teorica/)
Base conceitual, estado da arte e revisões bibliográficas.
*  **[Anotações de Fundamentação](01_Fundamentacao_Teorica/Anotacoes_Fundamentacao.md):** Resumos sobre Web Semântica (XML, RDF, OWL), Protégé e mapeamento da literatura recente.
*  **[Diretório de Artigos](01_Fundamentacao_Teorica/Artigos/):** PDFs dos trabalhos e pesquisas seminais da área.

###  [2. Metodologia e Modelagem](02_Metodologia_e_Modelagem/)
O núcleo de pesquisa: concepção e construção do modelo semântico.
*  **[Metodologia da Ontologia (CRIA)](02_Metodologia_e_Modelagem/Metodologia_Ontologia.md):** Aplicação do método *Ontology Development 101*.
*  **[Esquema AST do iVProg](02_Metodologia_e_Modelagem/ivprog_ast_schema.md):** Estrutura e serialização do código visual gerado pelo aluno (JSON/AST).
*  **[Dicionário de KCs (ASTBITS)](02_Metodologia_e_Modelagem/Dicionario_KCs.md):** Definição operacional.
*  **[Mapeamento AST (KCs ➔ AST)](02_Metodologia_e_Modelagem/Mapeamento_AST.md):** Tabela técnica que amarra cada componente pedagógico ao seu nó sintático.
*  **[Modelagem de Erros (Misconceptions)](02_Metodologia_e_Modelagem/Modelagem_Erros.md):** O catálogo padronizado de erros e a taxonomia de diagnósticos de lógica e sintaxe.
*  **[Regras de Inferência SWRL](02_Metodologia_e_Modelagem/Regras_Inferencia_SWRL.md):** Lógica formal para deduzir relações e erros automaticamente usando um *Reasoner* (Drools).
*  **[Especificação da Ontologia (PDF)](02_Metodologia_e_Modelagem/ASTBITS_v1_Especificacao_Ontologia_Grafo_Conhecimento.pdf):** Documento formal de especificação do grafo de conhecimento.

###  [3. Ambiente e Infraestrutura](03_Ambiente_e_Infraestrutura/)
Documentação técnica para rodar a aplicação e realizar testes.
*  **[Visão Geral da Arquitetura (O Pipeline)](03_Ambiente_e_Infraestrutura/Visao_Geral_Arquitetura.md):** Documento formal que explica de ponta a ponta o fluxo de dados entre Moodle, Parser, Ontologia e SPARQL.
*  **[Guia de Preparação do Ambiente Moodle](03_Ambiente_e_Infraestrutura/Preparando%20Ambiente%20Moodle.md):** Tutorial completo de instalação e configuração do WSL 2, MariaDB, PHP 8.2, Moodle 4.x e os módulos do LInE-USP (iTarefa e iVProg).

###  [4. Código-Fonte OWL e Anexos](04_Imagens_e_Anexos/)
Arquivos executáveis da ontologia e recursos visuais complementares.
*  **[Código-Fonte OWL (Protégé)](04_Imagens_e_Anexos/ontology_tcc.owl):** O arquivo oficial e final do Grafo de Conhecimento (contendo as instâncias de teste e regras SWRL).
*  [Captura de Tela - 27/09/2026](04_Imagens_e_Anexos/Captura%20de%20tela%202026-09-27%20160723.png)
*  [Imagem de Referência (WhatsApp)](04_Imagens_e_Anexos/WhatsApp%20Image%202026-09-25%20at%2022.30.29.jpeg)

---

>  **Dica de Uso:** E   ste arquivo serve como a página principal (Home / Dashboard) do Obsidian para navegar facilmente entre as diferentes frentes do TCC.
