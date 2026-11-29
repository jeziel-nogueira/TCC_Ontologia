# Escopo e Objetivo do TCC (A Estrela-Guia Anti-TDAH)

> *"Socorro, o TCC tá ficando gigante e eu quero modelar tudo!"*
> Calma. Respire. Este documento é o seu freio de mão. Sempre que bater a vontade de abraçar o mundo, modelar erros mentais, programar o Moodle inteiro ou construir o motor de proficiência, volte aqui e leia isso.

---

## 1. O Grande Objetivo (O que eu *realmente* entrego no final?)

O seu foco central neste TCC é **projetar, formalizar e validar a Ontologia / Grafo de Conhecimento ASTBITS (v1.0)** aplicada ao domínio de programação introdutória (CS1), partindo da base revisada `ASTBITS_KG_v0_4_revisado.owl` e evoluindo-a conforme a especificação formal ASTBITS v1 para integrar a camada de domínio pedagógico à camada de evidências estruturais extraídas de ASTs (com estudo aplicado ao esquema do **iVProg**).

**O Produto Final:**
1. O arquivo **`.owl`** (`ASTBITS_KG_v1_0.owl`) limpo, formalmente axiomatizado e logicamente consistente (validado por *Reasoner* HermiT/Pellet e por consultas respondendo às Questões de Competência).
2. A **Monografia** documentando o processo de Engenharia de Ontologias (metodologia *Ontology Development 101*, princípios arquiteturais, taxonomia em camadas, dicionário operacional dos 22 KCs, mapeamento `AST ↔ Evidence ↔ KC` e validação formal).

---

## 2. Princípios Arquiteturais Inegociáveis (ASTBITS v1)

A modelagem da ontologia obedece estritamente a três separações conceituais formais:

1. **`AST ≠ KC`:** Um nó da Árvore de Sintaxe Abstrata representa uma estrutura sintática do código, não o Componente de Conhecimento pedagógico em si.
2. **`Evidência de KC ≠ Domínio do KC`:** A presença de uma estrutura na AST gera uma *evidência* observável associada a um KC, mas não prova domínio conceitual nem correção lógica.
3. **`Grafo de Conhecimento ≠ Modelo de Proficiência`:** A ontologia fornece a espinha dorsal semântica (conceitos, relações epistemológicas, requisitos de problemas e evidências). A estimação probabilística de proficiência (*Student Modeling / Knowledge Tracing*) acontece fora da ontologia.

---

## 3. O Seu Papel no Ecossistema (O Bloco Verde)

O projeto maior possui várias engrenagens (iVProg, Moodle/iAssign, Parser, Student Model e Orientação Adaptativa). **Você cuida exclusivamente da Ontologia / Grafo de Conhecimento (Bloco Verde).**

### 3.1. O que **ESTÁ** no seu escopo (Foca aqui!):
1. **Arquitetura Ontológica em Camadas:** Organizar formalmente as classes das camadas de Domínio (`KnowledgeArea`, `KnowledgeComponent`), Tarefa (`ProgrammingProblem`), Observação (`CodeSubmission`, `ASTElement`, `Evidence`) e interface com Aprendiz (`Student`).
2. **Formalização OWL / Lógica de Descrição (DL):** Consolidar as relações epistemológicas revisadas (`hasPrerequisite`, `uses`, `specializes`, `belongsToArea`), adicionar as relações entre camadas (`requiresKC`, `containsASTElement`, `generatesEvidence`, `providesEvidenceFor`, `derivedFrom`), disjunções entre classes, propriedades inversas e restrições axiomaticamente válidas.
3. **Dicionário Operacional dos 22 KCs e Mapeamento AST (iVProg):** Definir operacionalmente cada KC, classificar seu nível de observabilidade estrutural (`direta`, `indireta`, `baixa`), mapear os nós correspondentes no schema JSON do iVProg e explicitar o que a AST *não* consegue provar sozinha.
4. **Validação Formal e Prova de Conceito (PoC):** Validar consistência e satisfatibilidade no *Reasoner* (HermiT/Pellet), verificar aciclicidade do grafo pedagógico e demonstrar o atendimento às **Questões de Competência (CQs)** via DL Query e SPARQL usando uma instanciação de teste baseada no iVProg.

### 3.2. O que **NÃO ESTÁ** no seu escopo (Não é problema seu!):
1. **Detecção de *Misconceptions* e Regras SWRL de Diagnóstico de Erros:** Explicitamente excluídos pela especificação formal ASTBITS v1 (pág. 13). Não criamos classes de erros mentais, nem regras SWRL de diagnóstico, nem gambiarras de negação sob OWA.
2. **Modelo de Proficiência (*Student Modeling / Knowledge Tracing*):** A ontologia não calcula nem armazena notas ou probabilidades `Mastery(s, k, t)`.
3. **O Parser de Extração (Projeto Rubio):** Você não escreve o software que lê o banco do Moodle e gera triplas automaticamente. Você define o esquema ontológico (o molde); o parser externo irá consumi-lo em trabalhos futuros.
4. **Frontend do Moodle / Alterações no iVProg:** O ambiente de blocos já existe; você analisa seu schema JSON apenas como referência concreta de mapeamento da camada `ASTElement`.
5. **Execução Dinâmica / Testes de Unidade:** A ontologia não substitui compilador nem avalia saída de código em *runtime*.

---

## 4. Resumo da Ópera

*"Seu papel não é diagnosticar erros mentais, nem calcular proficiência, nem programar a esteira do Moodle. Seu papel é projetar, formalizar e validar o **Grafo de Conhecimento ASTBITS** — a representação semântica rigorosa que conecta conceitos de programação introdutória, requisitos de exercícios e evidências estruturais de ASTs."*
