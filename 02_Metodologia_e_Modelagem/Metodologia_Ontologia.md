# Metodologia de Construção da Ontologia ASTBITS (Ontology Development 101)

---

## 1. Definição Formal: O Mnemônico CRIA

Na Engenharia de Ontologias (a partir de *Studer et al., 1998* e *Maurício B. Almeida*), uma ontologia computacional é formalmente definida como uma 4-tupla:

$$\mathcal{O} = \langle C, R, I, A \rangle$$

Aplicando o mnemônico **CRIA** à Ontologia **ASTBITS v1.0**:

| Conjunto | Significado Teórico | Aplicação Prática na ASTBITS v1.0 | Equivalente em OWL 2 |
| :---: | :--- | :--- | :--- |
| **C** | **Classes** | Entidades estruturais das quatro camadas: `KnowledgeArea`, `KnowledgeComponent`, `ProgrammingProblem`, `CodeSubmission`, `ASTElement` (e suas 11 subclasses alinhadas ao iVProg), `Evidence` e `Student`. | `owl:Class` |
| **R** | **Relações** | Ligações epistemológicas entre KCs (`hasPrerequisite`, `uses`, `specializes`, `belongsToArea`) e relações entre camadas (`requiresKC`, `makesSubmission`, `solves`, `containsASTElement`, `generatesEvidence`, `providesEvidenceFor`, `derivedFrom`). | `owl:ObjectProperty` / `owl:DatatypeProperty` |
| **I** | **Instâncias** | As 7 `KnowledgeArea`, os 22 `KnowledgeComponent` (modelados como indivíduos, não subclasses) e os indivíduos de Prova de Conceito (exercício, estudante, submissão, nós AST e evidências). | `owl:NamedIndividual` |
| **A** | **Axiomas** | Restrições lógicas formais: disjunção mútua entre classes (`owl:AllDisjointClasses`), transitividade (`hasPrerequisite`, `specializes`), propriedades inversas, restrições existenciais (`owl:Restriction`) e distinção de indivíduos (`owl:AllDifferent`). | Axiomas OWL / DL |

---

## 2. Roteiro Metodológico: *Ontology Development 101*

Baseado no roteiro iterativo de **Natalya F. Noy e Deborah L. McGuinness** (Stanford, 2001), adaptado à evolução do núcleo `ASTBITS_KG_v0_4_revisado.owl` para a versão formal `ASTBITS_KG_v1_0.owl`.

```text
┌─────────────────────────────────────────────────────────────┐
│ 1. Determinar Domínio, Escopo e Questões de Competência     │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Considerar a Reutilização (Base v0.4 e Padrões W3C)      │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Enumerar os Termos Importantes do Domínio                │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Definir as Classes e a Arquitetura em Camadas            │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Definir as Propriedades (Objeto, Inversas e Dados)       │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. Formalizar Restrições e Axiomas em Lógica de Descrição   │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. Instanciar Prova de Conceito e Validar (Reasoner / CQs)  │
└─────────────────────────────────────────────────────────────┘
```

---

### Passo 1: Determinar o Domínio, o Escopo e os Princípios Arquiteturais

* **Domínio coberto:** Fundamentos de algoritmos e programação introdutória (CS1) na camada de domínio (multilinguagem), articulados à observação de Árvores de Sintaxe Abstrata (AST) geradas no ambiente visual **iVProg** (LInE-USP / Moodle iAssign).
* **Finalidade:** Prover uma estrutura semântica formal que conecte Componentes de Conhecimento (KCs), requisitos de problemas (Q-Matrix) e evidências estruturais observadas em submissões de código.
* **Princípios arquiteturais (ASTBITS v1):**
  1. `AST ≠ KC`
  2. `Evidência de KC ≠ Domínio do KC`
  3. `Grafo de Conhecimento ≠ Modelo de Proficiência`
* **Exclusões explícitas de escopo:** Não são modelados *misconceptions* (erros conceituais), regras SWRL de diagnóstico de erros, métricas probabilísticas de proficiência (*Knowledge Tracing*) nem comportamento em tempo de execução.

#### Questões de Competência (Competency Questions — CQs)

1. **CQ01:** Quais são os KCs pré-requisitos (diretos e transitivos) de um determinado Componente de Conhecimento (ex.: `KC_REC_01` *Recursão* ou `KC_CF_04` *Iteração*)?
2. **CQ02:** Quais KCs pertencem a uma determinada `KnowledgeArea` e quais especializam um KC mais geral (ex.: `KC_ED_01` *Sequência*)?
3. **CQ03:** Quais KCs são mobilizados operacionalmente (`uses`) por um determinado KC sem configurar dependência de pré-requisito (`hasPrerequisite`)?
4. **CQ04:** Quais KCs são requeridos (`requiresKC`) por um determinado `ProgrammingProblem` (projeção compatível com Q-Matrix)?
5. **CQ05:** Dada uma `CodeSubmission` oriunda do iVProg, quais `ASTElement` foram extraídos e para quais KCs eles geram `Evidence`?
6. **CQ06:** Para uma submissão associada a um `ProgrammingProblem`, quais KCs requeridos pelo problema apresentam evidência estrutural na submissão e quais não foram evidenciados pela AST?

---

### Passo 2: Considerar a Reutilização de Ontologias e Artefatos Existentes

* **Base interna congelada (`ASTBITS_KG_v0_4_revisado.owl`):** Reutiliza-se integralmente a Camada 1 revisada par a par sobre 22 KCs (231 pares analisados), mantendo o namespace persistente `https://w3id.org/astbits/ontology#`, as 7 áreas temáticas, os 22 indivíduos de `KnowledgeComponent` e suas relações curadas (`belongsToArea`, `hasPrerequisite`, `uses`, `specializes`).
* **Padrões W3C:** RDF, RDFS, OWL 2 e XML Schema (`xsd:string`, `xsd:integer`).
* **Referenciais educacionais:** Alinhamento conceitual a modelagens de currículos CS1 e à literatura de *Knowledge Components* e *Q-Matrix*.

---

### Passo 3: Enumerar os Termos Importantes do Domínio

* **Camada 1 — Domínio (7 Áreas e 22 KCs):**
  * *Algoritmos (`AREA_ALG`):* Conceito de algoritmo (`KC_ALG_01`).
  * *Dados e Expressões (`AREA_DE`):* Variável (`KC_DE_01`), Tipo de dado (`KC_DE_02`), Expressão (`KC_DE_03`), Avaliação de expressão (`KC_DE_04`), Atribuição (`KC_DE_05`).
  * *Controle de Fluxo (`AREA_CF`):* Estado do programa (`KC_CF_01`), Fluxo de controle (`KC_CF_02`), Condicional (`KC_CF_03`), Iteração (`KC_CF_04`).
  * *Entrada e Saída (`AREA_ES`):* Entrada básica (`KC_ES_01`), Saída básica (`KC_ES_02`).
  * *Modularização (`AREA_MOD`):* Função (`KC_MOD_01`), Parâmetro (`KC_MOD_02`), Escopo (`KC_MOD_03`), Abstração (`KC_MOD_04`).
  * *Estruturas de Dados (`AREA_ED`):* Sequência (`KC_ED_01`), Array/Lista (`KC_ED_02`), String (`KC_ED_03`), Pilha (`KC_ED_04`), Fila (`KC_ED_05`).
  * *Recursão (`AREA_REC`):* Recursão (`KC_REC_01`).
* **Camada 2 — Tarefa:** Problema de Programação (`ProgrammingProblem`), Q-Matrix (`requiresKC`).
* **Camada 3 — Observação (AST iVProg e Evidência):** Submissão de Código (`CodeSubmission`), Elemento AST (`ASTElement`: função, declaração de variável, parâmetro, atribuição, expressão, condicional `if`, laço `while`, laço `for`, entrada `read`, saída `write`, chamada de função) e Evidência (`Evidence`, nível de observabilidade direta/indireta/baixa).
* **Camada 4 — Aprendiz:** Estudante (`Student`).

---

### Passo 4: Definir as Classes e a Hierarquia Taxonômica

A hierarquia ontológica separa rigorosamente **classes estruturais** (`rdfs:subClassOf`) de **organização temática** (modelada via indivíduos e `belongsToArea`):

```text
owl:Thing
├── KnowledgeArea                 [Camada 1 - Domínio]
├── KnowledgeComponent            [Camada 1 - Domínio]
├── ProgrammingProblem            [Camada 2 - Tarefa]
├── CodeSubmission                [Camada 3 - Observação]
├── Evidence                      [Camada 3 - Observação]
├── Student                       [Camada 4 - Interface com Aprendiz]
└── ASTElement                    [Camada 3 - Observação (Esquema iVProg)]
    ├── FunctionNode
    ├── VariableDeclarationNode
    ├── ParameterNode
    ├── AttrNode
    ├── ExpressionNode
    ├── IfNode
    ├── WhileNode
    ├── ForNode
    ├── ReadNode
    ├── WriteNode
    └── FunctionCallNode
```

> **Decisão ontológica chave:** Os 22 KCs (`KC_DE_01`, `KC_CF_03`, etc.) e as 7 Áreas (`AREA_DE`, `AREA_CF`, etc.) são modelados como **indivíduos** (`owl:NamedIndividual`), evitando transformar a organização pedagógico-temática em herança de classes (`rdfs:subClassOf`).

---

### Passo 5: Definir as Propriedades (Objeto e Dados)

#### 5.1. Propriedades de Objeto (`owl:ObjectProperty`)

| Propriedade | Domínio | Imagem (Range) | Características OWL | Papel Semântico |
| :--- | :--- | :--- | :--- | :--- |
| `belongsToArea` | `KnowledgeComponent` | `KnowledgeArea` | Inversa: `hasKnowledgeComponent` | Agrupamento temático |
| `hasPrerequisite` | `KnowledgeComponent` | `KnowledgeComponent` | `TransitiveProperty`; Inversa: `isPrerequisiteOf` | Dependência pedagógica antecedente |
| `uses` | `KnowledgeComponent` | `KnowledgeComponent` | Explicitamente **não-transitiva** | Mobilização operacional/conceitual |
| `specializes` | `KnowledgeComponent` | `KnowledgeComponent` | `TransitiveProperty`; Inversa: `isSpecializedBy` | Especialização conceitual entre KCs |
| `requiresKC` | `ProgrammingProblem` | `KnowledgeComponent` | — | Relação problema–KC (Q-Matrix) |
| `makesSubmission` | `Student` | `CodeSubmission` | — | Autoria da submissão |
| `solves` | `CodeSubmission` | `ProgrammingProblem` | — | Problema alvo da submissão |
| `containsASTElement` | `CodeSubmission` | `ASTElement` | — | Composição sintática da submissão |
| `generatesEvidence` | `ASTElement` | `Evidence` | — | Evidência produzida por um nó AST |
| `providesEvidenceFor` | `Evidence` | `KnowledgeComponent` | Inversa: `hasEvidence` | Vínculo mediado entre evidência e KC |
| `derivedFrom` | `Evidence` | `CodeSubmission` | — | Rastreabilidade da evidência à submissão |

*(Relações como `requires` entre KCs e `relatedTo` foram intencionalmente excluídas para evitar redundância e ruído semântico.)*

#### 5.2. Propriedades de Dados (`owl:DatatypeProperty`)

| Propriedade | Domínio | Tipo (`xsd`) | Descrição |
| :--- | :--- | :--- | :--- |
| `kcId` | `KnowledgeComponent` | `xsd:string` | Identificador estável do KC (ex.: `"KC_CF_03"`), ligando a ontologia à Q-Matrix e a módulos externos. |
| `genericHint` | `KnowledgeComponent` | `xsd:string` | Orientação conceitual genérica de apoio associada ao KC. |
| `astObservability` | `KnowledgeComponent` | `xsd:string` | Grau de observabilidade estrutural via AST (`"direta"`, `"indireta"`, `"direta/indireta"` ou `"baixa"`). |
| `astNodeType` | `ASTElement` | `xsd:string` | Chave sintática correspondente no JSON do iVProg (ex.: `"if"`, `"while"`, `"attr"`, `"read"`, `"write"`, `"vars"`, `"exp"`). |
| `evidenceType` | `Evidence` | `xsd:string` | Natureza da evidência gerada (`"direta"` ou `"indireta"`). |
| `occurrenceCount` | `Evidence` | `xsd:integer` | Contagem de ocorrências observadas do elemento na submissão. |

---

### Passo 6: Formalizar Restrições e Axiomas em Lógica de Descrição (DL)

1. **Disjunção de Classes (`owl:AllDisjointClasses`):**
   * As 7 classes de topo (`KnowledgeArea`, `KnowledgeComponent`, `ProgrammingProblem`, `CodeSubmission`, `ASTElement`, `Evidence`, `Student`) são declaradas mutuamente disjuntas — formalizando axiomaticamente o princípio `AST ≠ KC`.
   * As 11 subclasses de `ASTElement` são declaradas mutuamente disjuntas (um nó sintático `IfNode` não pode ser simultaneamente um `WhileNode`).
2. **Distinção de Indivíduos (`owl:AllDifferent`):**
   * Todos os 22 KCs são declarados distintos entre si; o mesmo ocorre para as 7 `KnowledgeArea`, prevenindo colapsos de identidade sob a Hipótese do Mundo Aberto (OWA).
3. **Restrições Existenciais (`owl:Restriction`):**
   * $\text{KnowledgeComponent} \sqsubseteq \exists \text{belongsToArea}.\text{KnowledgeArea}$
   * $\text{Evidence} \sqsubseteq (\exists \text{providesEvidenceFor}.\text{KnowledgeComponent}) \sqcap (\exists \text{derivedFrom}.\text{CodeSubmission})$
   * $\text{CodeSubmission} \sqsubseteq \exists \text{solves}.\text{ProgrammingProblem}$
4. **Transitividade e Inversas:**
   * `hasPrerequisite` e `specializes` são transitivas; `uses` permanece não-transitiva para evitar propagação indevida de dependências operacionais.
   * Propriedades inversas (`isPrerequisiteOf`, `hasKnowledgeComponent`, `isSpecializedBy`, `hasEvidence`) ampliam a expressividade de consultas sem duplicação manual de triplas.

---

### Passo 7: Instanciar Prova de Conceito (PoC) e Validar

* **Cenário de Instanciação (derivado de `ivprog_ast_schema.md`):**
  * Exercício `Problema_MediaNota` (`ProgrammingProblem`) requerendo 7 KCs: `KC_DE_01` (Variável), `KC_DE_02` (Tipo de dado), `KC_DE_03` (Expressão), `KC_DE_05` (Atribuição), `KC_CF_03` (Condicional), `KC_ES_01` (Entrada básica) e `KC_ES_02` (Saída básica).
  * Estudante `Estudante_01` submetendo `Submissao_01` (correspondente exatamente ao JSON de exemplo de `ivprog_ast_schema.md`), contendo 6 nós AST (`FunctionNode`, `VariableDeclarationNode`, `ReadNode`, `IfNode`, `ExpressionNode` e `WriteNode`) e 6 instâncias de `Evidence`.
* **Validação Tripla (Resultados Obtidos):**
  1. **Consistência e Satisfatibilidade (HermiT 1.4.3.456):** Após depuração e correção de conflito de datatypes OWL 2 herdado da `v0.4` (`rdf:langString` vs. `xsd:string` em `astbits:genericHint`), a ontologia foi validada como **100% consistente e satisfatível** (455 axiomas totais, 225 axiomas lógicos, 18 classes, 15 *object properties*, 6 *data properties* e 44 indivíduos).
  2. **Integridade Estrutural:** Auditoria automatizada confirmou preservação de 100% das 48 arestas da Camada 1 da `v0.4`, aciclicidade (DAG) de `hasPrerequisite` (10 arestas) e `specializes` (4 arestas), e 83/83 URIs formalmente declarados sem UUIDs ou referências órfãs.
  3. **Atendimento às CQs (CQ01–CQ06):** Inferências transitivas (ex.: `KC_REC_01` inferindo `KC_CF_02` e `KC_ALG_01`), propriedades inversas (`hasKnowledgeComponent`, `isPrerequisiteOf`, `hasEvidence`) e consultas **DL Query** / **SPARQL** validadas conforme registrado em [Validacao_e_Consultas_CQs.md](Validacao_e_Consultas_CQs.md).
