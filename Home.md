# TCC: Engenharia da Ontologia ASTBITS para o Ensino de Programação (iVProg)

Bem-vindo ao repositório oficial do Trabalho de Conclusão de Curso!

Este projeto concentra-se na **Engenharia de Ontologias** aplicada ao ensino introdutório de programação (CS1), formalizando e validando o **Grafo de Conhecimento ASTBITS (v1.0)** em OWL 2 DL. A ontologia estrutura o domínio pedagógico de programação (22 Componentes de Conhecimento e 7 Áreas) e define uma camada formal de evidências estruturais conectada ao esquema da Árvore de Sintaxe Abstrata (AST) do ambiente visual **iVProg** (integrado ao Moodle via iAssign), preservando estritamente a separação `AST ≠ KC` e `Evidência ≠ Proficiência`.

---

## Documentos Principais do TCC
* **[Monografia Completa](Monografia_Completa.md):** Texto oficial completo da monografia (Resumo, Abstract, Lista de Abreviaturas e Siglas, Capítulos 1 a 6, Referências ABNT e Glossário).
* **[Escopo e Objetivo (Estrela-Guia)](Escopo_e_Objetivo_TCC.md):** Objetivo central, princípios arquiteturais da ASTBITS v1 e fronteiras explícitas de escopo.

---

## Índice e Navegação

### [1. Fundamentação Teórica](01_Fundamentacao_Teorica/)
Base conceitual, estado da arte e revisões bibliográficas.
* **[Anotações de Fundamentação](01_Fundamentacao_Teorica/Anotacoes_Fundamentacao.md):** Resumos sobre Web Semântica (XML, RDF, OWL), Protégé e mapeamento da literatura.
* **[Diretório de Artigos](01_Fundamentacao_Teorica/Artigos/):** PDFs dos trabalhos de referência e tese-base da área.

### [2. Metodologia e Modelagem](02_Metodologia_e_Modelagem/)
Concepção, especificação operacional, formalização e validação do modelo semântico.
* **[Especificação Formal ASTBITS v1 (PDF)](02_Metodologia_e_Modelagem/ASTBITS_v1_Especificacao_Ontologia_Grafo_Conhecimento.pdf):** Documento de referência arquitetural e restrições de escopo do grafo de conhecimento.
* **[Metodologia da Ontologia (CRIA / 101)](02_Metodologia_e_Modelagem/Metodologia_Ontologia.md):** Aplicação do método *Ontology Development 101*, Questões de Competência (CQ01–CQ06), taxonomia em camadas e axiomatização OWL.
* **[Dicionário Operacional dos 22 KCs](02_Metodologia_e_Modelagem/Dicionario_KCs.md):** Especificação operacional completa das 22 unidades de conhecimento (definição, evidência positiva, AST no iVProg, relações e limitações).
* **[Esquema AST do iVProg](02_Metodologia_e_Modelagem/ivprog_ast_schema.md):** Estrutura e serialização JSON do código visual gerado pelo aluno no iVProg/iAssign.
* **[Mapeamento AST (AST ↔ Evidence ↔ KC)](02_Metodologia_e_Modelagem/Mapeamento_AST.md):** Tabela técnica conectando os 22 KCs aos nós sintáticos do iVProg e classificando a observabilidade estrutural.
* **[Validação e Consultas das CQs](02_Metodologia_e_Modelagem/Validacao_e_Consultas_CQs.md):** Métricas do Protégé/HermiT 1.4.3.456, auditoria estrutural, consultas DL Query e SPARQL (CQ01–CQ06).

### [3. Arquitetura de Integração](03_Ambiente_e_Infraestrutura/)
* **[Visão Geral da Arquitetura (O Pipeline ASTBITS)](03_Ambiente_e_Infraestrutura/Visao_Geral_Arquitetura.md):** Fluxo conceitual entre Problema/Q-Matrix, iVProg/AST, Camada de Evidências, Ontologia ASTBITS e *Student Modeling* externo.

### [4. Ontologias OWL e Anexos](04_Imagens_e_Anexos/)
Artefatos executáveis da ontologia (e pasta destinada às capturas do Protégé para a monografia).
* **[Ontologia ASTBITS v1.0 (Artefato Oficial do TCC)](04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl):** Evolução formal da base v0.4 validada no **HermiT 1.4.3.456** (455 axiomas, 225 lógicos, 18 classes, 15 *object properties*, 6 *data properties* e 44 indivíduos), com arquitetura em camadas, taxonomia AST do iVProg e PoC.
* **[Base Semântica v0.4 (Original Revisado)](04_Imagens_e_Anexos/ASTBITS_KG_v0_4_revisado.owl):** Núcleo original congelado da Camada 1 (22 KCs, 7 áreas e revisão par a par de 231 pares).

---

> **Nota:** Artefatos de iterações anteriores (como rascunhos de *misconceptions* e SWRL) permanecem preservados no histórico do Git (`commit ef001ad`).
