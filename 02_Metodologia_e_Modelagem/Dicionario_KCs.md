# Dicionário Operacional de Componentes de Conhecimento (22 KCs) — ASTBITS v1.0

Este documento apresenta a especificação operacional rigorosa dos **22 Componentes de Conhecimento (KCs)** que compõem o núcleo consolidado da ontologia ASTBITS (`ASTBITS_KG_v0_4_revisado.owl` → `ASTBITS_KG_v1_0.owl`).

Atendendo ao passo metodológico definido na especificação formal ASTBITS v1 (pág. 15), cada KC é documentado segundo cinco dimensões padronizadas:
1. **Definição Operacional**
2. **Caracterização de Evidência Positiva**
3. **Estruturas AST (iVProg) e Nível de Observabilidade**
4. **Relações Epistemológicas (`hasPrerequisite`, `uses`, `specializes` — preservadas da revisão par a par v0.4)**
5. **Limitações (O que a AST isoladamente NÃO prova)**

---

## Área 1: Algoritmos (`AREA_ALG`)

### 1. `KC_ALG_01` — Conceito de algoritmo
* **Definição Operacional:** Compreensão de um algoritmo como sequência finita, ordenada e não ambígua de instruções voltada à resolução de um problema computacional.
* **Evidência Positiva:** Presença de um programa estruturado com organização sequencial coerente de passos (entrada, processamento e saída) em uma função principal.
* **Estruturas AST (iVProg) e Observabilidade:** Objeto raiz (`programName`, `functions` com `isMain: true` e `nodes` não vazio) → classe `FunctionNode`. **Observabilidade:** `baixa`.
* **Relações Epistemológicas (v0.4):** Nenhuma saída direta (conceito fundacional; é pré-requisito de `KC_CF_02` e `KC_MOD_01`).
* **Limitações da AST:** A presença de blocos ordenados em um arquivo JSON não comprova que a sequência resolve o problema proposto, nem garante finitude ou correção lógica.

---

## Área 2: Dados e Expressões (`AREA_DE`)

### 2. `KC_DE_01` — Variável
* **Definição Operacional:** Capacidade de declarar, nomear e referenciar uma posição de memória simbólica para armazenar e recuperar dados ao longo da execução do algoritmo.
* **Evidência Positiva:** Declaração explícita de uma variável em `vars` acompanhada de referências consistentes ao seu identificador (`id`) nos comandos ou expressões.
* **Estruturas AST (iVProg) e Observabilidade:** Entradas no dicionário `vars` (`id`, `name`, `type`, `initialValue`) e referências `t: "var"` em `exp` → classe `VariableDeclarationNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `uses` → `KC_DE_02` (*Tipo de dado*).
* **Limitações da AST:** Usar um identificador válido não prova compreensão de escopo, ciclo de vida em memória nem adequação semântica do nome escolhido.

### 3. `KC_DE_02` — Tipo de dado
* **Definição Operacional:** Compreensão das categorias de valores manipuláveis pelo programa (inteiro, real, booleano, texto) e das operações compatíveis com cada domínio de dados.
* **Evidência Positiva:** Especificação coerente do atributo `type` na declaração de variáveis e uso de literais compatíveis nas expressões.
* **Estruturas AST (iVProg) e Observabilidade:** Propriedade `type` (`int`, `float`, `string`, `boolean`) em `vars` e literais `t: "val"` em `exp` → `VariableDeclarationNode`, `ExpressionNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** Conceito base sem arestas de saída.
* **Limitações da AST:** A presença de uma anotação de tipo gerada pelo ambiente visual não comprova que o aluno escolheu o tipo mais apropriado (ex.: `float` vs. `int` para médias) ou compreende conversões implícitas.

### 4. `KC_DE_03` — Expressão
* **Definição Operacional:** Capacidade de combinar literais, variáveis e operadores (aritméticos, relacionais ou lógicos) para compor fórmulas que produzem um valor resultante.
* **Evidência Positiva:** Construção sintaticamente bem formada de expressões matemáticas, relacionais ou booleanas em atribuições, condicionais ou laços.
* **Estruturas AST (iVProg) e Observabilidade:** Array `exp` contendo elementos `t: "val"`, `t: "var"`, `t: "op"`, `t: "opB"` e sub-árvores `t: "exp"` / `"expB"` → classe `ExpressionNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `uses` → `KC_DE_01` (*Variável*), `KC_DE_02` (*Tipo de dado*).
* **Limitações da AST:** Uma expressão trivial (como um literal isolado ou `1 + 1`) gera o mesmo tipo de nó `ExpressionNode` que uma fórmula complexa; a AST não mede adequação matemática ao enunciado.

### 5. `KC_DE_04` — Avaliação de expressão
* **Definição Operacional:** Compreensão do processo de redução de uma expressão a um valor final respeitando precedência de operadores, associatividade e semântica dos operandos.
* **Evidência Positiva:** Uso de expressões compostas com múltiplos operadores e agrupamentos explícitos (`exp` aninhados) coerentes com a lógica do cálculo esperado.
* **Estruturas AST (iVProg) e Observabilidade:** Presença de operadores `t: "op"` / `t: "opB"` e agrupamentos aninhados `t: "exp"` / `"expB"` dentro de `exp` → classe `ExpressionNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_DE_03` (*Expressão*); `uses` → `KC_DE_02` (*Tipo de dado*).
* **Limitações da AST:** A avaliação é um processo cognitivo/dinâmico; a AST mostra apenas a fórmula escrita, não se o estudante consegue rastrear mentalmente a ordem de avaliação ou o resultado em execução.

### 6. `KC_DE_05` — Atribuição
* **Definição Operacional:** Capacidade de associar ou atualizar o valor armazenado em uma variável com o resultado de uma expressão.
* **Evidência Positiva:** Presença de comando de atribuição vinculando uma variável de destino a uma expressão bem formada.
* **Estruturas AST (iVProg) e Observabilidade:** Nó `type: "attr"` contendo `variable` e `exp` → classe `AttrNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_DE_01` (*Variável*); `uses` → `KC_DE_03` (*Expressão*).
* **Limitações da AST:** A presença de um bloco `attr` não comprova que o aluno distingue atribuição destrutiva de igualdade matemática nem que a atualização ocorre no ponto correto do algoritmo.

---

## Área 3: Controle de Fluxo (`AREA_CF`)

### 7. `KC_CF_01` — Estado do programa
* **Definição Operacional:** Compreensão de que o programa mantém uma configuração de valores em memória que evolui passo a passo conforme instruções sequenciais modificam variáveis.
* **Evidência Positiva:** Sequência coerente de declarações, leituras e atualizações de variáveis ao longo do fluxo de comandos em `nodes`.
* **Estruturas AST (iVProg) e Observabilidade:** Encadeamento de nós `VariableDeclarationNode` e `AttrNode` dentro do array ordenado `nodes` → `AttrNode`, `VariableDeclarationNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `uses` → `KC_DE_01` (*Variável*), `KC_DE_05` (*Atribuição*).
* **Limitações da AST:** O estado real só existe em tempo de execução; a AST captura apenas o potencial estático de mudança de estado, sem provar rastreamento mental (*tracing*) pelo estudante.

### 8. `KC_CF_02` — Fluxo de controle
* **Definição Operacional:** Compreensão da ordem de execução das instruções (sequencial, condicional e iterativa) e de como decisões alteram o caminho percorrido pelo programa.
* **Evidência Positiva:** Organização estruturada de comandos em sequência combinada à introdução de desvios ou repetições.
* **Estruturas AST (iVProg) e Observabilidade:** Array `nodes` e composição de estruturas de controle (`IfNode`, `WhileNode`, `ForNode`). **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_ALG_01` (*Conceito de algoritmo*); `uses` → `KC_CF_01` (*Estado do programa*).
* **Limitações da AST:** Ter blocos aninhados em `nodes` não comprova compreensão dos caminhos alternativos efetivamente percorridos para diferentes entradas.

### 9. `KC_CF_03` — Condicional
* **Definição Operacional:** Capacidade de ramificar o fluxo de execução do programa com base na avaliação booleana de uma condição lógica.
* **Evidência Positiva:** Encapsulamento de blocos consequentes (`nodes1` e opcionalmente `nodes2`) sob uma condição (`exp`) em estrutura de decisão.
* **Estruturas AST (iVProg) e Observabilidade:** Nó `type: "if"` com propriedades `exp`, `nodes1` e `nodes2` → classe `IfNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_CF_02` (*Fluxo de controle*); `uses` → `KC_DE_03` (*Expressão*).
* **Limitações da AST:** Um bloco `IfNode` sintaticamente válido não prova que os limites da condição lógica estão corretos (ex.: `>` vs. `>=`) nem que todos os casos de borda do problema foram tratados.

### 10. `KC_CF_04` — Iteração
* **Definição Operacional:** Capacidade de repetir a execução de um bloco de instruções de forma controlada por condição booleana ou por contador finito.
* **Evidência Positiva:** Uso de estrutura de repetição (`while` ou `for`) contendo condição ou parâmetros de controle e corpo de comandos.
* **Estruturas AST (iVProg) e Observabilidade:** Nós `type: "while"` (`exp`, `nodes`) e `type: "for"` (`forType`, `initial`, `limit`, `step`, `using`, `nodes`) → classes `WhileNode` e `ForNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_CF_02` (*Fluxo de controle*); `uses` → `KC_DE_03` (*Expressão*).
* **Limitações da AST:** A presença de `WhileNode` ou `ForNode` não assegura terminação do laço, ausência de erro *off-by-one* nem escolha adequada entre laço definido e indefinido.

---

## Área 4: Entrada e Saída (`AREA_ES`)

### 11. `KC_ES_01` — Entrada básica
* **Definição Operacional:** Capacidade de obter dados fornecidos externamente pelo usuário ou ambiente e armazená-los em variáveis do programa.
* **Evidência Positiva:** Uso do comando de leitura associado a uma variável declarada de destino.
* **Estruturas AST (iVProg) e Observabilidade:** Nó `type: "read"` com `variable` e `message` → classe `ReadNode`. **Observabilidade:** `direta/indireta` (direta no bloco dedicado do iVProg; dependente de API em nível multilinguagem).
* **Relações Epistemológicas (v0.4):** Sem arestas de saída obrigatórias.
* **Limitações da AST:** A presença de `ReadNode` não garante conformidade com a ordem ou o formato de entrada esperados pelos casos de teste do exercício.

### 12. `KC_ES_02` — Saída básica
* **Definição Operacional:** Capacidade de apresentar resultados computados pelo programa ao usuário ou ambiente externo.
* **Evidência Positiva:** Uso do comando de escrita referenciando uma variável ou expressão resultante do processamento.
* **Estruturas AST (iVProg) e Observabilidade:** Nó `type: "write"` com `variable` → classe `WriteNode`. **Observabilidade:** `direta/indireta` (direta no bloco dedicado do iVProg; dependente de API em nível multilinguagem).
* **Relações Epistemológicas (v0.4):** `uses` → `KC_DE_03` (*Expressão*).
* **Limitações da AST:** A presença de `WriteNode` não garante que o valor exibido corresponda à saída esperada nem que a formatação atenda aos critérios do problema.

---

## Área 5: Modularização (`AREA_MOD`)

### 13. `KC_MOD_01` — Função
* **Definição Operacional:** Capacidade de encapsular um conjunto coeso de instruções em uma sub-rotina nomeada e reutilizável, com tipo de retorno definido.
* **Evidência Positiva:** Definição de funções no array `functions` (especialmente funções auxiliares com `isMain: false`) e sua invocação no fluxo do programa.
* **Estruturas AST (iVProg) e Observabilidade:** Objetos no array `functions` (`isMain`, `name`, `type`, `vars`, `params`, `nodes`) e invocações → classes `FunctionNode` e `FunctionCallNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_ALG_01` (*Conceito de algoritmo*).
* **Limitações da AST:** A função `Principal` (`isMain: true`) é gerada automaticamente pelo iVProg; logo, sua mera existência não evidencia domínio de modularização sem funções auxiliares e chamadas coerentes.

### 14. `KC_MOD_02` — Parâmetro
* **Definição Operacional:** Capacidade de parametrizar uma função definindo entradas formais que permitem sua reutilização sobre diferentes dados.
* **Evidência Positiva:** Declaração de parâmetros no array `params` de uma função associada à passagem de argumentos nas chamadas correspondentes.
* **Estruturas AST (iVProg) e Observabilidade:** Entradas no array `params` de um objeto em `functions` → classe `ParameterNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_MOD_01` (*Função*).
* **Limitações da AST:** Declarar um parâmetro não comprova compreensão da diferença entre parâmetro formal e argumento real, nem de passagem por valor versus referência.

### 15. `KC_MOD_03` — Escopo
* **Definição Operacional:** Compreensão dos limites de visibilidade e tempo de vida de variáveis declaradas em diferentes blocos ou funções do programa.
* **Evidência Positiva:** Declaração e uso isolado de variáveis locais no dicionário `vars` de distintas funções sem dependência indevida de estado externo.
* **Estruturas AST (iVProg) e Observabilidade:** Isolamento do dicionário `vars` em múltiplos objetos de `functions` → `FunctionNode`, `VariableDeclarationNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_DE_01` (*Variável*).
* **Limitações da AST:** Como o iVProg isola automaticamente `vars` por função, a estrutura sintática sozinha não prova que o aluno compreende regras de sombreamento (*shadowing*) ou isolamento de escopo.

### 16. `KC_MOD_04` — Abstração
* **Definição Operacional:** Capacidade de decompor um problema complexo em subproblemas mais simples, ocultando detalhes internos atrás de interfaces bem definidas.
* **Evidência Positiva:** Decomposição intencional do algoritmo em funções auxiliares coesas (`isMain: false`) com responsabilidades bem delimitadas.
* **Estruturas AST (iVProg) e Observabilidade:** Múltiplos objetos em `functions` (`isMain: false`) e suas respectivas chamadas → `FunctionNode`, `FunctionCallNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `uses` → `KC_MOD_01` (*Função*).
* **Limitações da AST:** A quantidade de funções na AST não mede qualidade de coesão, baixo acoplamento ou adequação da decomposição ao problema.

---

## Área 6: Estruturas de Dados (`AREA_ED`)

### 17. `KC_ED_01` — Sequência
* **Definição Operacional:** Compreensão de uma coleção ordenada de elementos acessíveis segundo uma organização posicional (distinta de execução sequencial de instruções).
* **Evidência Positiva:** Manipulação de coleções ordenadas de valores (vetores, listas ou cadeias de caracteres) em operações de percurso ou acesso posicional.
* **Estruturas AST (iVProg) e Observabilidade:** Declarações de tipos estruturados/coleções e operações ordenadas → `VariableDeclarationNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** Conceito guarda-chuva da área (especializado por `KC_ED_02`, `KC_ED_03`, `KC_ED_04` e `KC_ED_05`).
* **Limitações da AST:** Por ser uma abstração ampla, não possui um nó único universal na AST básica de tipos primitivos do iVProg.

### 18. `KC_ED_02` — Array/Lista
* **Definição Operacional:** Capacidade de declarar e manipular coleções indexadas de elementos em memória (vetores/matrizes/listas) por meio de índices.
* **Evidência Positiva:** Declaração de variável vetorial e operações de leitura/escrita indexada em elementos da coleção.
* **Estruturas AST (iVProg) e Observabilidade:** Declaração vetorial em `vars` e acesso indexado em `exp` (extensão de vetores/matrizes do iVProg) → `VariableDeclarationNode`, `ExpressionNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `specializes` → `KC_ED_01` (*Sequência*).
* **Limitações da AST:** O uso de acesso indexado não prova compreensão de limites de índice (*bounds*), inicialização de posições nem complexidade de percurso.

### 19. `KC_ED_03` — String
* **Definição Operacional:** Compreensão e manipulação de cadeias ordenadas de caracteres como dados textuais.
* **Evidência Positiva:** Declaração de variáveis do tipo `string` e composição/comparação de literais ou operações textuais.
* **Estruturas AST (iVProg) e Observabilidade:** `type: "string"` em `vars` e literais/operações textuais em `exp` → `VariableDeclarationNode`, `ExpressionNode`. **Observabilidade:** `direta/indireta`.
* **Relações Epistemológicas (v0.4):** `specializes` → `KC_ED_01` (*Sequência*).
* **Limitações da AST:** Declarar uma variável `string` para armazenar um nome simples não comprova compreensão de manipulação posicional, concatenação ou imutabilidade de cadeias.

### 20. `KC_ED_04` — Pilha
* **Definição Operacional:** Compreensão da abstração linear de dados regida pela disciplina LIFO (*Last-In, First-Out*), com operações conceituais de empilhamento e desempilhamento.
* **Evidência Positiva:** Implementação ou uso consistente de operações que preservam a invariante LIFO sobre uma coleção ou estrutura auxiliar.
* **Estruturas AST (iVProg) e Observabilidade:** Não há nó sintático nativo no iVProg; observável apenas por padrão estrutural composto sobre coleções e funções → `VariableDeclarationNode`, `FunctionNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `specializes` → `KC_ED_01` (*Sequência*).
* **Limitações da AST:** A AST estática de linguagens introdutórias sem tipo `Stack` nativo não distingue de forma confiável uma pilha de manipulações genéricas de vetor sem contexto semântico do problema.

### 21. `KC_ED_05` — Fila
* **Definição Operacional:** Compreensão da abstração linear de dados regida pela disciplina FIFO (*First-In, First-Out*), com operações conceituais de enfileiramento e desenfileiramento.
* **Evidência Positiva:** Implementação ou uso consistente de operações que preservam a invariante FIFO sobre uma coleção ou estrutura auxiliar.
* **Estruturas AST (iVProg) e Observabilidade:** Não há nó sintático nativo no iVProg; observável apenas por padrão estrutural composto sobre coleções e funções → `VariableDeclarationNode`, `FunctionNode`. **Observabilidade:** `indireta`.
* **Relações Epistemológicas (v0.4):** `specializes` → `KC_ED_01` (*Sequência*).
* **Limitações da AST:** Assim como em `KC_ED_04`, a identificação inequívoca de disciplina FIFO exige análise do contexto do problema e comportamento dinâmico, além da AST isolada.

---

## Área 7: Recursão (`AREA_REC`)

### 22. `KC_REC_01` — Recursão
* **Definição Operacional:** Capacidade de definir uma solução em termos de instâncias menores do próprio problema por meio de auto-chamada de função com condição de parada (caso-base).
* **Evidência Positiva:** Função cujo corpo contém invocação a si mesma combinada a uma estrutura condicional de controle.
* **Estruturas AST (iVProg) e Observabilidade:** Nó `FunctionCallNode` dentro do array `nodes` de uma `FunctionNode` referenciando o próprio `name` da função → classe `FunctionCallNode`. **Observabilidade:** `direta`.
* **Relações Epistemológicas (v0.4):** `hasPrerequisite` → `KC_CF_03` (*Condicional*), `KC_MOD_01` (*Função*).
* **Limitações da AST:** Detectar auto-chamada na AST constitui evidência estrutural forte da sintaxe recursiva, mas não comprova que o caso-base é atingível nem que os argumentos convergem para a terminação.
