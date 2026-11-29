# Mapeamento Semântico: AST (iVProg) ↔ Evidence ↔ Knowledge Components (KCs)

Este documento mapeia os **22 Componentes de Conhecimento (KCs)** do núcleo consolidado (`ASTBITS_KG_v0_4_revisado.owl` / `ASTBITS_KG_v1_0.owl`) para as estruturas esperadas na **Árvore de Sintaxe Abstrata (AST)** em JSON gerada pelo ambiente visual **iVProg** (ver [ivprog_ast_schema.md](ivprog_ast_schema.md)).

---

## 1. Cadeia Semântica de Observação (Princípio `AST ≠ KC`)

Em aderência à especificação formal **ASTBITS v1**, a ontologia **não** liga diretamente um nó sintático ao domínio de um conceito (`IfNode ↛ provesMastery → KC_CF_03`). Em vez disso, utiliza uma camada mediadora de **Evidência**:

```text
CodeSubmission ──containsASTElement──▶ ASTElement ──generatesEvidence──▶ Evidence ──providesEvidenceFor──▶ KnowledgeComponent
```

Cada KC também possui uma classificação explícita de **observabilidade estrutural pela AST** (`astObservability`):
* **`direta`:** Existe uma assinatura estrutural clara e localizada no JSON do iVProg (ex.: `type: "if"` para `KC_CF_03`).
* **`direta/indireta`:** A assinatura existe, mas depende da forma de uso ou de API/bloco específico (ex.: `read`, `write`, manipulação textual).
* **`indireta`:** O conceito não corresponde a um único nó isolado, manifestando-se pela composição de múltiplos elementos ou propriedades contextuais (ex.: `Estado do programa`, `Escopo`, `Abstração`).
* **`baixa`:** Conceito de alto nível abstrato cuja evidência estrutural isolada na AST é fraca e demanda contexto do problema e histórico externo (ex.: `Conceito de algoritmo`).

> **Lembrete Arquitetural:** Mesmo quando a observabilidade é **`direta`**, a presença do nó na AST constitui apenas **evidência de uso estrutural**, jamais prova de compreensão ou correção algorítmica.

---

## 2. Tabela Mestre de Mapeamento (22 KCs × Esquema iVProg)

| Área | ID do KC | Rótulo (Conceito) | Observabilidade AST | Subclasse `ASTElement` (OWL) | Assinatura no JSON do iVProg | Observações e Limitações Estruturais |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **Algoritmos** (`AREA_ALG`) | `KC_ALG_01` | Conceito de algoritmo | `baixa` | `FunctionNode` (raiz) | Objeto raiz (`programName`, `functions`) | A existência de um programa estruturado é sinal mínimo; compreensão algorítmica depende do problema e de testes externos. |
| **Controle de Fluxo** (`AREA_CF`) | `KC_CF_01` | Estado do programa | `indireta` | `AttrNode`, `VariableDeclarationNode` | Sequência ordenada em `nodes` combinada a `vars` e `attr` | Evidenciado indiretamente pela mutação sequencial de variáveis ao longo do array `nodes`. |
| | `KC_CF_02` | Fluxo de controle | `indireta` | `IfNode`, `WhileNode`, `ForNode` | Encadeamento em `nodes` + presença de desvios/laços | Conceito guarda-chuva observado indiretamente pela organização sequencial e por estruturas de desvio/repetição. |
| | `KC_CF_03` | Condicional | `direta` | `IfNode` | `type: "if"` (`exp`, `nodes1`, `nodes2`) | Forte evidência estrutural; não garante que a condição lógica atenda ao enunciado. |
| | `KC_CF_04` | Iteração | `direta` | `WhileNode`, `ForNode` | `type: "while"` (`exp`, `nodes`) ou `type: "for"` (`initial`, `limit`, `step`, `using`, `nodes`) | Forte evidência estrutural; não comprova terminação ou adequação da condição de parada. |
| **Dados e Expressões** (`AREA_DE`) | `KC_DE_01` | Variável | `direta` | `VariableDeclarationNode` | Entradas no dicionário `vars` (`id`, `name`) e referências `t: "var"` | Declaração explícita em `vars` e referência por ID (`var0`, `var1`, ...). |
| | `KC_DE_02` | Tipo de dado | `indireta` | `VariableDeclarationNode`, `ExpressionNode` | Campo `type` em `vars` (`int`, `float`, `string`, `boolean`) e literais `t: "val"` | Presente como metadado de declaração/literal; não prova escolha adequada do tipo para o domínio do problema. |
| | `KC_DE_03` | Expressão | `direta` | `ExpressionNode` | Array `exp` contendo tokens `val`, `var`, `op`, `opB`, `exp` | Observável em atribuições, condicionais e laços; pode ser trivial (ex.: literal único). |
| | `KC_DE_04` | Avaliação de expressão | `indireta` | `ExpressionNode` | Presença de `t: "op"`, `t: "opB"` e subexpressões `t: "exp"` / `"expB"` | Processo conceitual inferido apenas indiretamente pela composição de operadores e precedência (parênteses). |
| | `KC_DE_05` | Atribuição | `direta` | `AttrNode` | `type: "attr"` (`variable`, `exp`) | Forte assinatura sintática ligando variável de destino à expressão avaliada. |
| **Entrada e Saída** (`AREA_ES`) | `KC_ES_01` | Entrada básica | `direta/indireta` | `ReadNode` | `type: "read"` (`variable`, `message`) | No iVProg possui bloco dedicado (`read`), embora seja dependente da API/ambiente em nível multilinguagem. |
| | `KC_ES_02` | Saída básica | `direta/indireta` | `WriteNode` | `type: "write"` (`variable`) | No iVProg possui bloco dedicado (`write`), dependente da API/ambiente em nível multilinguagem. |
| **Modularização** (`AREA_MOD`) | `KC_MOD_01` | Função | `direta` | `FunctionNode`, `FunctionCallNode` | Objetos no array `functions` (`isMain`, `name`, `type`, `vars`, `nodes`) e chamadas | Forte evidência estrutural quando há declaração/invocação além da função `Principal`. |
| | `KC_MOD_02` | Parâmetro | `direta` | `ParameterNode` | Elementos no array `params` de um objeto em `functions` | Evidência direta de parametrização; não atesta uso coerente do parâmetro no corpo. |
| | `KC_MOD_03` | Escopo | `indireta` | `FunctionNode`, `VariableDeclarationNode` | Isolamento do dicionário `vars` por objeto em `functions` | Evidência indireta estrutural; exige múltiplas funções/variáveis locais para sinalizar separação de escopo. |
| | `KC_MOD_04` | Abstração | `indireta` | `FunctionNode` | Múltiplos objetos em `functions` com `isMain: false` | Conceito de alto nível; decomposição em funções auxiliares dá indício, mas não mede qualidade da abstração. |
| **Estruturas de Dados** (`AREA_ED`) | `KC_ED_01` | Sequência | `indireta` | `VariableDeclarationNode` | Coleções ordenadas (quando suportadas por tipo estruturado/vetor) | Conceito estrutural amplo; no esquema básico atual do iVProg (tipos primitivos) tem observabilidade indireta/condicional à extensão de vetores. |
| | `KC_ED_02` | Array/Lista | `direta` | `VariableDeclarationNode`, `ExpressionNode` | Declaração de vetor/matriz e acesso indexado (extensão vetorial do iVProg) | Direta quando a linguagem/versão do iVProg expõe tipo vetor e indexação na AST. |
| | `KC_ED_03` | String | `direta/indireta` | `VariableDeclarationNode`, `ExpressionNode` | `type: "string"` em `vars` e literais/operações textuais em `exp` | Observável pela tipagem textual, mas manipulação como sequência de caracteres depende dos operadores suportados. |
| | `KC_ED_04` | Pilha | `indireta` | `FunctionNode`, `VariableDeclarationNode` | Padrão de acesso LIFO sobre vetor/funções (não há bloco nativo) | Abstração de estrutura de dados; não possui nó sintático dedicado no iVProg. |
| | `KC_ED_05` | Fila | `indireta` | `FunctionNode`, `VariableDeclarationNode` | Padrão de acesso FIFO sobre vetor/funções (não há bloco nativo) | Abstração de estrutura de dados; não possui nó sintático dedicado no iVProg. |
| **Recursão** (`AREA_REC`) | `KC_REC_01` | Recursão | `direta` | `FunctionCallNode` | Invocação dentro de `nodes` referenciando o próprio `name` da função em `functions` | Assinatura estrutural forte (auto-chamada); não comprova existência correta de caso-base nem convergência. |

---

## 3. Síntese de Cobertura na Ontologia OWL

* Todos os **22 KCs** estão instanciados em `04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl` com `astbits:astObservability` preenchido conforme esta tabela.
* As **11 subclasses disjuntas de `ASTElement`** refletem os construtos concretos do esquema JSON do iVProg (`FunctionNode`, `VariableDeclarationNode`, `ParameterNode`, `AttrNode`, `ExpressionNode`, `IfNode`, `WhileNode`, `ForNode`, `ReadNode`, `WriteNode`, `FunctionCallNode`), mantendo a camada de domínio (`KnowledgeComponent`) independente de linguagem.
