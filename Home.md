# TCC: Engenharia da Ontologia ASTBITS para o Ensino de Programação (iVProg)

Bem-vindo ao repositório de conhecimento do Trabalho de Conclusão de Curso!

Este projeto concentra-se na **Engenharia de Ontologias** aplicada ao ensino introdutório de programação (CS1), formalizando e validando o **Grafo de Conhecimento ASTBITS (v1.0)** em OWL. A ontologia estrutura o domínio pedagógico de programação (22 Componentes de Conhecimento e 7 Áreas) e define uma camada formal de evidências estruturais conectada ao esquema da Árvore de Sintaxe Abstrata (AST) do ambiente visual **iVProg** (integrado ao Moodle via iAssign), preservando estritamente a separação `AST ≠ KC` e `Evidência ≠ Proficiência`.

---

## Documentos de Gestão do TCC
Arquivos principais que norteiam o projeto e a escrita da monografia.
* **[Monografia Completa (Redação Aprofundada)](Monografia_Completa.md):** Texto corrido oficial completo da monografia (Capítulos 1 a 6 e Referências ABNT concluídos).
* **[Escopo e Objetivo (Estrela-Guia / Anti-TDAH)](Escopo_e_Objetivo_TCC.md):** Objetivo central, princípios arquiteturais da ASTBITS v1 e fronteiras explícitas de escopo (incluindo exclusão de *misconceptions*).
* **[Estrutura do TCC (Sumário Executivo)](Estrutura_do_TCC.md):** Sumário oficial e resumo estruturado dos Capítulos 1 a 6, focado integralmente em Engenharia de Ontologias.

---

## Índice e Navegação

### [1. Fundamentação Teórica](01_Fundamentacao_Teorica/)
Base conceitual, estado da arte e revisões bibliográficas.
* **[Anotações de Fundamentação](01_Fundamentacao_Teorica/Anotacoes_Fundamentacao.md):** Resumos sobre Web Semântica (XML, RDF, OWL), Protégé e mapeamento da literatura recente.
* **[Diretório de Artigos](01_Fundamentacao_Teorica/Artigos/):** PDFs dos trabalhos e pesquisas seminais da área.

### [2. Metodologia e Modelagem](02_Metodologia_e_Modelagem/)
O núcleo da pesquisa: concepção, especificação, formalização e validação do modelo semântico.
* **[Especificação Formal ASTBITS v1 (PDF)](02_Metodologia_e_Modelagem/ASTBITS_v1_Especificacao_Ontologia_Grafo_Conhecimento.pdf):** Documento de referência arquitetural e restrições de escopo do grafo de conhecimento.
* **[Metodologia da Ontologia (CRIA / 101)](02_Metodologia_e_Modelagem/Metodologia_Ontologia.md):** Aplicação do método *Ontology Development 101*, Questões de Competência (CQ01–CQ06), taxonomia em camadas e axiomatização OWL.
* **[Dicionário Operacional dos 22 KCs](02_Metodologia_e_Modelagem/Dicionario_KCs.md):** Especificação operacional completa das 22 unidades de conhecimento (definição, evidência positiva, AST no iVProg, relações e limitações).
* **[Esquema AST do iVProg](02_Metodologia_e_Modelagem/ivprog_ast_schema.md):** Estrutura e serialização JSON do código visual gerado pelo aluno no iVProg/iAssign.
* **[Mapeamento AST (AST ↔ Evidence ↔ KC)](02_Metodologia_e_Modelagem/Mapeamento_AST.md):** Tabela técnica que conecta os 22 KCs aos nós sintáticos do iVProg e classifica o nível de observabilidade estrutural.
* **[Validação e Consultas das CQs](02_Metodologia_e_Modelagem/Validacao_e_Consultas_CQs.md):** Roteiro de validação no Protégé/HermiT, consultas DL Query e SPARQL para CQ01–CQ06 e resultados verificados sobre a PoC.

### [3. Ambiente e Infraestrutura](03_Ambiente_e_Infraestrutura/)
Documentação de contexto arquitetural e ambiente de apoio.
* **[Visão Geral da Arquitetura (O Pipeline ASTBITS)](03_Ambiente_e_Infraestrutura/Visao_Geral_Arquitetura.md):** Fluxo conceitual entre Problema/Q-Matrix, iVProg/AST, Camada de Evidências, Ontologia ASTBITS e Student Modeling externo.
* **[Guia de Preparação do Ambiente Moodle](03_Ambiente_e_Infraestrutura/Preparando%20Ambiente%20Moodle.md):** Tutorial de referência do ecossistema Moodle + iTarefa + iVProg (contexto do projeto maior).

### [4. Ontologias OWL e Anexos](04_Imagens_e_Anexos/)
Artefatos executáveis da ontologia e recursos visuais complementares.
* **[Ontologia ASTBITS v1.0 (Artefato Oficial do TCC)](04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl):** Evolução formal da base v0.4 validada no **HermiT 1.4.3.456** (455 axiomas, 225 lógicos, 18 classes, 15 *object properties*, 6 *data properties* e 44 indivíduos), com arquitetura em camadas, taxonomia AST do iVProg e PoC.
* **[Base Semântica v0.4 (Original Revisado)](04_Imagens_e_Anexos/ASTBITS_KG_v0_4_revisado.owl):** Núcleo original congelado da Camada 1 (22 KCs, 7 áreas e revisão par a par de 231 pares).
* [Captura de Tela - 27/09/2026](04_Imagens_e_Anexos/Captura%20de%20tela%202026-09-27%20160723.png)
* [Imagem de Referência (WhatsApp)](04_Imagens_e_Anexos/WhatsApp%20Image%202026-09-25%20at%2022.30.29.jpeg)

### [99. Arquivo Histórico](99_Arquivo_Historico/)
* **[Registro de Artefatos Descontinuados](99_Arquivo_Historico/README.md):** Documentos de iterações anteriores envolvendo *misconceptions* e regras SWRL, mantidos apenas para histórico e trabalhos futuros.

---

> **Dica de Uso:** Este arquivo serve como a página principal (Home / Dashboard) do Obsidian para navegar entre as frentes do TCC.
