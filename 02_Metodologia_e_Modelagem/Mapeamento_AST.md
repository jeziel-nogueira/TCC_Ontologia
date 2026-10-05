# Mapeamento Semântico: Knowledge Components (KCs)  AST Nodes

Este documento mapeia os **22 Componentes de Conhecimento (KCs)** definidos na ontologia (v0.4) para os equivalentes estruturais esperados na **Árvore de Sintaxe Abstrata (AST)** gerada pelo iVProg (ou ambiente similar).

A propriedade ontológica que ligará esses dois mundos será a `isEvidencedBy` (ou `correspondsToASTNode`).

> **Nota:** Alguns KCs são altamente abstratos (ex: "Estado do programa") e podem não ter um nó AST exclusivo, sendo evidenciados pela composição de outros nós.

## Tabela de Mapeamento

| Área | ID do KC | Rótulo (Conceito) | Nó AST Esperado (Esquema iVProg) | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Algoritmos** | `KC_ALG_01` | Conceito de algoritmo | Objeto JSON Raiz (`programName`) | Nó raiz da submissão. A existência do objeto principal evidencia a base conceitual. |
| **Controle de Fluxo** | `KC_CF_01` | Estado do programa | *Abstrato* (`nodes`) | Representado pela sequência de comandos (array `nodes`) dentro das funções. |
| | `KC_CF_02` | Fluxo de controle | *Abstrato* | Habilidade geral de controle, mapeada nos conceitos filhos (`if`, `while`, `for`). |
| | `KC_CF_03` | Condicional | `type: "if"` | Estrutura condicional, contendo array `exp` e ramos `nodes1` (verdadeiro) e `nodes2` (falso). |
| | `KC_CF_04` | Iteração | `type: "while"`, `type: "for"` | Laços de repetição. O `while` usa `exp` e `nodes`. O `for` usa controles como `initial`, `limit`, `step` e `using`. |
| **Dados e Expressões** | `KC_DE_01` | Variável | Dicionário `vars`, `t: "var"` | Declaração no objeto `vars` (ex: `id: "var0"`) e uso nas expressões com tipo `"var"`. |
| | `KC_DE_02` | Tipo de dado | `type` (`int`, `float`, `string`, `boolean`) | Propriedade `type` dentro da declaração da variável no dicionário `vars`. |
| | `KC_DE_03` | Expressão | Array `exp` | Array aninhado usado em condicionais e atribuições (contém subtipos `val`, `var`, `op`, `opB`, `exp`). |
| | `KC_DE_04` | Avaliação de expressão | `t: "op"`, `t: "opB"` | Uso de operadores matemáticos (`op`) ou relacionais/lógicos (`opB`) dentro do array `exp`. |
| | `KC_DE_05` | Atribuição | `type: "attr"` | Nó de atribuição, liga uma `variable` a uma avaliação em `exp`. |
| **Modularização** | `KC_MOD_01` | Função | Objeto em `functions` | Estrutura contendo `isMain`, `name`, `type`, `vars` e `nodes`. |
| | `KC_MOD_02` | Parâmetro | Array `params` | Vetor de parâmetros esperado dentro do objeto de função. |
| | `KC_MOD_03` | Escopo | Isolamento do `vars` | O fato do dicionário `vars` existir localmente dentro de cada bloco do array `functions`. |
| | `KC_MOD_04` | Abstração | `functions` com `isMain: false` | Criação de funções auxiliares (além da `Principal`) para modularizar o código. |
| **Entrada e Saída** | `KC_ES_01` | Entrada básica | `type: "read"` | Nó contendo a `variable` de destino e a `message`. |
| | `KC_ES_02` | Saída básica | `type: "write"` | Nó contendo a `variable` cujo valor será impresso. |
| **Estruturas de Dados** | `KC_ED_01` a `05` | Sequência, Array, String, Pilha, Fila | *Dependente da implementação do tipo vetor* | A documentação atual mostra tipos primitivos. Estruturas como listas dependerão de sintaxe específica (ex: acesso a índice). |
| **Recursão** | `KC_REC_01` | Recursão | Chamada de Função auto-referenciada | Nó de comando que invoque o `name` da mesma função onde o nó está contido. |

---

## Próximos Passos
1. **Revisão:** Validar se os nomes dos nós (ex: `AssignmentNode`) condizem com a nomenclatura gerada pelo parser do iVProg.
2. **Implementação OWL:** Criar a taxonomia de classes `ASTNode` na ontologia e ligar as classes aos KCs acima através da propriedade `isEvidencedBy`.
