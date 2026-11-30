# Validação Formal e Consultas às Questões de Competência (CQs)

Este documento reúne o protocolo de avaliação da Ontologia **`ASTBITS_KG_v1_0.owl`** (Capítulo 5 da monografia), cobrindo:
1. Validação de consistência e satisfatibilidade no Protégé Desktop com o raciocinador **HermiT**;
2. Verificações estruturais do grafo pedagógico (aciclicidade, cobertura e não-redundância);
3. Consultas **DL Query** e **SPARQL** respondendo formalmente às **CQ01–CQ06** sobre a Prova de Conceito (PoC).

---

## 1. Protocolo e Resultados da Validação no Protégé Desktop (HermiT 1.4.3.456)

1. Abrir `04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl` no **Protégé Desktop**.
2. Selecionar `Reasoner → HermiT` e executar `Reasoner → Start reasoner` (`Ctrl+R`).
3. **Achado de depuração OWL 2 (registrado no ciclo de validação):** Na primeira execução do HermiT, o raciocinador acusou inconsistência herdada da versão preliminar `v0.4` devido ao conflito de datatypes entre `astbits:genericHint` (`rdfs:range xsd:string`) e os literais anotados com `xml:lang="pt"` (tipados em OWL 2 como `rdf:langString`, disjunto de `xsd:string`). Após a remoção da tag `xml:lang="pt"` nos 22 literais de `genericHint` (mantendo-a apenas em propriedades de anotação `rdfs:label` e `rdfs:comment`), a ontologia tornou-se **100% consistente e satisfatível**.

### Métricas Oficiais Verificadas no Protégé 5.6.9 (`Ontology metrics` — HermiT 1.4.3.456 em 543 ms)

| Métrica OWL | Assertado | Com Inferências (`Show Inferences`) |
| :--- | :---: | :---: |
| Total de Axiomas (*Axiom*) | **455** | **495** |
| Axiomas Lógicos (*Logical axiom count*) | **225** | **278** |
| Axiomas de Declaração (*Declaration axioms*) | **83** | **83** |
| Classes (*Class count*) | **18** | **18** |
| Propriedades de Objeto (*Object property count*) | **15** | **15** |
| Propriedades de Dados (*Data property count*) | **6** | **6** |
| Indivíduos (*Individual count*) | **44** | **44** |
| Propriedades de Anotação (*Annotation property count*) | **3** | **3** |
| Axiomas `SubClassOf` / `DisjointClasses` | **15** / **2** | **15** / **2** |
| Propriedades Inversas / Transitivas | **4** / **4** | **4** / **4** |
| `ClassAssertion` / `ObjectPropertyAssertion` / `DataPropertyAssertion` | **44** / **81** / **84** | **44** / **81** / **84** |
| `DifferentIndividuals` / `AnnotationAssertion` | **2** / **134** | **2** / **134** |

> **Nota sobre SPARQL no Protégé 5.6.9:** O plugin *SPARQL Query Plugin 3.0.0* empacotado com o Protégé 5.6.9 apresenta bug conhecido (`NoClassDefFoundError: com/google/common/base/Optional`). As consultas **DL Query** foram executadas diretamente no Protégé com HermiT ativo (`fig_5_3_dl_query_cq01.png`), e as consultas **SPARQL 1.1** abaixo foram validadas programaticamente sobre a serialização RDF/XML (alternativa no Protégé: plugin *Snap SPARQL*).

4. **Inferências automáticas verificadas (em destaque amarelo na aba *Individuals by class*):**
   * Em `astbits:KC_REC_01` (*Recursão*), `hasPrerequisite` infere transitivamente `KC_CF_02` e `KC_ALG_01` além dos diretos (`KC_CF_03`, `KC_MOD_01`).
   * Em `astbits:KC_ALG_01` (*Conceito de algoritmo*), a propriedade inversa `isPrerequisiteOf` é inferida automaticamente para `KC_CF_02`, `KC_CF_03`, `KC_CF_04`, `KC_MOD_01`, `KC_MOD_02` e `KC_REC_01`.
   * Em `astbits:AREA_ALG` e demais áreas, `hasKnowledgeComponent` é inferida automaticamente (ex.: `AREA_ALG hasKnowledgeComponent KC_ALG_01`).
   * Em `astbits:KC_CF_03`, `hasEvidence` é inferida apontando para `Evid_Sub01_Condicional`.

---

## 2. Auditoria Estrutural Automatizada

Além do raciocínio lógico no Protégé, a verificação programática sobre o RDF/XML de `ASTBITS_KG_v1_0.owl` em confronto com `ASTBITS_KG_v0_4_revisado.owl` confirmou:
* **Fidelidade integral à base v0.4:** 22 KCs, 7 Áreas e todas as **48 arestas** da Camada 1 (`belongsToArea`, `hasPrerequisite`, `uses`, `specializes`) preservadas sem alterações.
* **Aciclicidade (DAG):** `hasPrerequisite` (**10 arestas**) e `specializes` (**4 arestas**) livres de ciclos.
* **Integridade de URIs e metadados:** **83/83 URIs** do namespace `https://w3id.org/astbits/ontology#` formalmente declarados (zero UUIDs ou URIs órfãos); todos os 22 KCs com definição operacional (`rdfs:comment`), `astObservability` e `genericHint` revisado; restrições existenciais satisfeitas em todos os indivíduos.

---

## 3. Consultas às Questões de Competência (DL Query & SPARQL)

> **Dica de visualização no Protégé (`DL Query`):** No painel direito (*Query for*), marque apenas **`Instances`** (desmarcando `Subclasses`) para evitar a exibição padrão de `owl:Nothing` (subclasse trivial de qualquer expressão sem subclasses nomeadas) e obter capturas limpas para a monografia.
>
> **Prefixo comum para todas as consultas SPARQL:**
> ```sparql
> PREFIX astbits: <https://w3id.org/astbits/ontology#>
> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
> ```

---

### CQ01 — Pré-requisitos Pedagógicos (Diretos e Transitivos)
*Pergunta:* Quais são todos os pré-requisitos de `KC_REC_01` (*Recursão*)?

* **DL Query (Protégé, com HermiT ativo e *Instances* marcado):**
  ```text
  astbits:isPrerequisiteOf value astbits:KC_REC_01
  ```
* **SPARQL (fechamento transitivo via property path `+`):**
  ```sparql
  PREFIX astbits: <https://w3id.org/astbits/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT DISTINCT ?prereq ?label
  WHERE {
    astbits:KC_REC_01 astbits:hasPrerequisite+ ?prereq .
    ?prereq rdfs:label ?label .
  }
  ORDER BY ?prereq
  ```
* **Resultado esperado (verificado):** `KC_ALG_01` (*Conceito de algoritmo*), `KC_CF_02` (*Fluxo de controle*), `KC_CF_03` (*Condicional*) e `KC_MOD_01` (*Função*).

---

### CQ02 — Organização Temática e Especialização
*Pergunta:* Quais KCs pertencem à área `AREA_ED` (*Estruturas de Dados*) e quais especializam `KC_ED_01` (*Sequência*)?

* **DL Query (Área):**
  ```text
  astbits:belongsToArea value astbits:AREA_ED
  ```
* **DL Query (Especializações de Sequência):**
  ```text
  astbits:specializes value astbits:KC_ED_01
  ```
* **SPARQL:**
  ```sparql
  PREFIX astbits: <https://w3id.org/astbits/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT ?kc ?label ?especializaSequencia
  WHERE {
    ?kc astbits:belongsToArea astbits:AREA_ED ;
        rdfs:label ?label .
    BIND(EXISTS { ?kc astbits:specializes+ astbits:KC_ED_01 } AS ?especializaSequencia)
  }
  ORDER BY ?kc
  ```
* **Resultado esperado (verificado):** Os 5 KCs de `AREA_ED`, sendo que `KC_ED_02` (*Array/Lista*), `KC_ED_03` (*String*), `KC_ED_04` (*Pilha*) e `KC_ED_05` (*Fila*) especializam `KC_ED_01` (*Sequência*).

---

### CQ03 — Dependência Operacional (`uses`) vs. Pedagógica (`hasPrerequisite`)
*Pergunta:* Quais KCs são mobilizados operacionalmente (`uses`) por `KC_CF_04` (*Iteração*) sem que sejam pré-requisitos pedagógicos diretos?

* **DL Query (Protégé — pré-requisitos vs. usos):**
  * Pré-requisitos de Iteração: `astbits:isPrerequisiteOf value astbits:KC_CF_04` → `KC_CF_02`, `KC_ALG_01`.
* **SPARQL:**
  ```sparql
  PREFIX astbits: <https://w3id.org/astbits/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT ?usado ?label
  WHERE {
    astbits:KC_CF_04 astbits:uses ?usado .
    ?usado rdfs:label ?label .
    FILTER NOT EXISTS { astbits:KC_CF_04 astbits:hasPrerequisite+ ?usado }
  }
  ```
* **Resultado esperado (verificado):** `KC_DE_03` (*Expressão*) — demonstrando na prática a distinção semântica entre `uses` (não-transitiva) e `hasPrerequisite` (transitiva).

---

### CQ04 — Requisitos de Tarefa (Projeção Q-Matrix)
*Pergunta:* Quais KCs são requeridos por `Problema_MediaNota`?

* **DL Query (Protégé):**
  ```text
  astbits:KnowledgeComponent and (inverse(astbits:requiresKC) value astbits:Problema_MediaNota)
  ```
* **SPARQL:**
  ```sparql
  PREFIX astbits: <https://w3id.org/astbits/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT ?kcId ?label ?obs
  WHERE {
    astbits:Problema_MediaNota astbits:requiresKC ?kc .
    ?kc astbits:kcId ?kcId ;
        rdfs:label ?label ;
        astbits:astObservability ?obs .
  }
  ORDER BY ?kcId
  ```
* **Resultado esperado (verificado):** 7 KCs (`KC_CF_03`, `KC_DE_01`, `KC_DE_02`, `KC_DE_03`, `KC_DE_05`, `KC_ES_01`, `KC_ES_02`), correspondendo à linha binária $Q_{\text{Problema\_MediaNota}, k} = 1$ da Q-Matrix.

---

### CQ05 — Rastreabilidade de Evidências AST (`Submissão → AST → Evidência → KC`)
*Pergunta:* Dada a submissão `Submissao_01` (baseada no JSON de `ivprog_ast_schema.md`), quais elementos AST foram extraídos e quais evidências de KC eles geraram?

* **SPARQL:**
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
* **Resultado esperado (verificado):** 6 evidências rastreáveis cobrindo `KC_CF_03` (`AST_If_2`), `KC_DE_01` (`AST_Var_nota`), `KC_DE_02` (`AST_Var_nota`, indireta), `KC_DE_03` (`AST_Exp_nota_gt_7`), `KC_ES_01` (`AST_Read_1`) e `KC_ES_02` (`AST_Write_3`).

---

### CQ06 — Cobertura Estrutural da Submissão frente à Q-Matrix do Problema
*Pergunta:* Comparando os KCs requeridos por `Problema_MediaNota` com as evidências estruturais de `Submissao_01`, quais KCs esperados apresentaram evidência e quais não foram evidenciados pela AST?

* **SPARQL (KCs requeridos SEM evidência observada na submissão):**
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
* **Resultado esperado (verificado):** Retorna `KC_DE_05` (*Atribuição*) — indicando objetivamente a ausência de evidência estrutural (sem afirmar *misconception* nem incapacidade do estudante, deixando a interpretação pedagógica para o componente externo de *Student Modeling*).

---

## 4. Tabela-Resumo Consolidada das Questões de Competência

| CQ | Foco da Consulta | Mecanismo | Resultado Verificado sobre `ASTBITS_KG_v1_0.owl` | Status |
| :---: | :--- | :--- | :--- | :---: |
| **CQ01** | Pré-requisitos diretos e transitivos de `KC_REC_01` | HermiT + DL Query / SPARQL | `KC_ALG_01`, `KC_CF_02`, `KC_CF_03`, `KC_MOD_01` (4/4 instâncias) | Validada |
| **CQ02** | KCs de `AREA_ED` e especializações de `KC_ED_01` | HermiT + DL Query / SPARQL | 5 KCs em `AREA_ED`; 4 especializam `KC_ED_01` (`KC_ED_02`–`05`) | Validada |
| **CQ03** | Mobilização `uses` distinta de `hasPrerequisite` em `KC_CF_04` | SPARQL | `KC_DE_03` (*Expressão*) | Validada |
| **CQ04** | Projeção Q-Matrix de `Problema_MediaNota` | HermiT + DL Query / SPARQL | 7 KCs requeridos (`KC_CF_03`, `KC_DE_01`–`03`, `KC_DE_05`, `KC_ES_01`–`02`) | Validada |
| **CQ05** | Rastreabilidade `Submissao_01 → AST → Evidence → KC` | SPARQL + Inversa `hasEvidence` | 6 evidências estruturais mapeadas para 6 KCs distintos | Validada |
| **CQ06** | Cobertura estrutural (`requiresKC` vs. evidências observadas) | SPARQL (`FILTER NOT EXISTS`) | `KC_DE_05` (*Atribuição*) identificado sem evidência estrutural | Validada |
