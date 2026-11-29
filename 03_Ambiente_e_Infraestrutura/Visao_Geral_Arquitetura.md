# Visão Geral da Arquitetura: Integração da Ontologia ASTBITS no Ecossistema

Este documento apresenta a arquitetura conceitual de ponta a ponta do ecossistema **ASTBITS**, destacando o papel exato da **Ontologia / Grafo de Conhecimento ASTBITS (o "Bloco Verde")** — escopo deste TCC — e sua interface com os demais componentes externos do ambiente de ensino (iVProg, Moodle/iAssign, Parser, Q-Matrix e *Student Modeling*).

---

## 1. Arquitetura Conceitual em Quatro Camadas

Em consonância com a especificação formal **ASTBITS v1**, a arquitetura separa estritamente a representação semântica do conhecimento da estimação de proficiência e do feedback adaptativo:

```text
┌───────────────────────────┐            ┌───────────────────────────┐
│   CAMADA 2 — TAREFA       │            │  CAMADA 3 — OBSERVAÇÃO    │
│   ProgrammingProblem      │            │  Student → CodeSubmission │
│          │ requiresKC     │            │     │ containsASTElement  │
│          ▼                │            │     ▼                     │
│       Q-Matrix            │            │  ASTElement (iVProg JSON) │
│   (KCs requeridos)        │            │     │ generatesEvidence   │
│          │                │            │     ▼                     │
│          │                │            │  Evidence                 │
│          │                │            │     │ providesEvidenceFor │
└──────────┼────────────────┘            └─────┼─────────────────────┘
           │                                   │
           └───────────────┬───────────────────┘
                           ▼
        ┌─────────────────────────────────────────┐
        │   CAMADA 1 — DOMÍNIO (FOCO DO TCC)      │
        │   Ontologia / Grafo ASTBITS v1.0        │
        │   KnowledgeArea ↔ KnowledgeComponent    │
        │   (hasPrerequisite / uses / specializes)│
        └──────────────────┬──────────────────────┘
                           │  Evidências estruturadas por KC
                           │  + Grafo de relações pedagógicas
                           ▼
        ┌─────────────────────────────────────────┐
        │   CAMADA 4 — APRENDIZ (EXTERNO AO TCC)  │
        │   Student Modeling / Knowledge Tracing  │
        │   P(Mastery_{s,k} | E_1, ..., E_n)      │
        └──────────────────┬──────────────────────┘
                           ▼
        ┌─────────────────────────────────────────┐
        │   Orientação Contextual Adaptativa      │
        │   (Moodle / iAssign — Futuro)           │
        └─────────────────────────────────────────┘
```

---

## 2. Papel de Cada Componente no Pipeline

1. **Q-Matrix / Definição de Tarefa (`ProgrammingProblem → requiresKC`):**
   * *Pergunta que responde:* **"Quais conhecimentos este problema deveria mobilizar?"**
   * Mapeia cada exercício a um conjunto de KCs esperados ($Q_{p,k} \in \{0,1\}$).

2. **Ambiente Visual e Extração AST (iVProg + Moodle/iAssign + Parser externo):**
   * *Pergunta que responde:* **"Quais estruturas computacionais aparecem na solução produzida?"**
   * O aluno constrói a solução em blocos no iVProg, que serializa a AST em JSON na tabela `mdl_iassign_submission` (`answer`). Um parser externo (fora do escopo deste TCC, previsto em trabalhos futuros) instancia `CodeSubmission` e os respectivos nós `ASTElement` no grafo.

3. **Camada de Evidências (`ASTElement → generatesEvidence → Evidence → providesEvidenceFor → KC`):**
   * *Pergunta que responde:* **"Quais evidências relacionadas aos KCs podem ser extraídas dessa solução?"**
   * Media formalmente a ponte entre sintaxe e conceito pedagógico, registrando o tipo de evidência (`direta` ou `indireta`) e a contagem de ocorrências, sem afirmar domínio conceitual.

4. **Ontologia / Grafo de Conhecimento ASTBITS (Núcleo deste TCC):**
   * *Pergunta que responde:* **"Como esses conhecimentos estão conceitual e pedagogicamente relacionados?"**
   * Centraliza de forma declarativa (OWL 2) os 22 KCs, suas 7 Áreas de Conhecimento, as relações epistemológicas (`hasPrerequisite`, `uses`, `specializes`), os requisitos dos problemas e a rastreabilidade das evidências estruturais, permitindo raciocínio lógico (HermiT/Pellet) e consultas semânticas (DL Query / SPARQL).

5. **Student Modeling / Knowledge Tracing e Orientação Adaptativa (Externos ao TCC):**
   * *Pergunta que respondem:* **"Considerando evidências acumuladas, histórico e resultados de execução, qual é a estimativa atual de proficiência em cada KC e qual orientação oferecer?"**
   * Consomem as evidências estruturadas e a topologia de pré-requisitos fornecidas pela ontologia para estimar proficiência e gerar intervenções pedagógicas no Moodle.

---

## 3. Separação de Responsabilidades e Benefícios de Engenharia

A adoção da Ontologia ASTBITS como camada semântica independente garante três propriedades arquiteturais fundamentais:

* **Desacoplamento entre Domínio e Linguagem:** A Camada 1 (`KnowledgeComponent` e `KnowledgeArea`) é agnóstica de linguagem; apenas a especialização de `ASTElement` é adaptada ao esquema JSON do iVProg, permitindo futura extensão para Python, C ou Java sem reescrever o modelo pedagógico.
* **Rigidez Conceitual (Princípios ASTBITS v1):** Impede equívocos clássicos em sistemas tutores, preservando `AST ≠ KC`, `Evidência de KC ≠ Domínio do KC` e `Grafo de Conhecimento ≠ Modelo de Proficiência`.
* **Manutenibilidade Declarativa:** Em vez de embutir pré-requisitos curriculares e mapeamentos em código imperativo do parser, o conhecimento de domínio fica formalizado, auditável por *Reasoners* e consultável via padrões abertos W3C (OWL/SPARQL).
