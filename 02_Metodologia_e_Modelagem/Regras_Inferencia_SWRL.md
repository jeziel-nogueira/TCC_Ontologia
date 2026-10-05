# Regras de Inferência e Robustez Ontológica (SWRL)

Para que a banca avaliadora considere a ontologia **robusta**, ela não pode ser apenas um desenho estático de classes. Ela precisa **raciocinar**. 

Para que o *Reasoner* (HermiT/Pellet) consiga deduzir que um aluno cometeu um "Loop Infinito", a ontologia precisa entender a relação interna do código. Não basta saber que existe um `WhileNode`, precisamos saber o que tem *dentro* dele.

---

## 1. Novas Propriedades Estruturais Necessárias

No Protégé (aba Object Properties), precisaremos criar propriedades que modelem a "anatomia" do código. Sugere-se criar:

*   **`containsNode`:** (Transitiva). Liga um nó pai aos seus nós filhos. 
    *   *Domínio:* `ASTNode`. *Range:* `ASTNode`.
    *   *Uso:* Se um `WhileNode` tem blocos dentro dele, ele `containsNode` os blocos internos.
*   **`evaluatesVariable`:** Liga um nó à variável que ele lê/testa.
    *   *Domínio:* `ASTNode`. *Range:* `VariableNode` (Precisamos criar essa classe também!).
    *   *Uso:* O `While` testa a variável `x`.
*   **`assignsVariable`:** Liga um nó de atribuição à variável que ele modifica.
    *   *Domínio:* `AttrNode`. *Range:* `VariableNode`.

---

## 2. A Lógica SWRL na Prática

O SWRL (Semantic Web Rule Language) é a linguagem de programação da ontologia. Abaixo estão as provas matemáticas que vão para o seu arquivo `.owl`.

### 2.1. O Caso do "Loop Infinito"
**Conceito em Português:** *"Se existe um nó While (?w), e ele avalia uma variável (?v), MAS não existe nenhum nó de atribuição (?a) dentro desse While que modifique a variável (?v), então o aluno demonstra a Misconception de Loop Infinito."*

**Como fica a Regra SWRL no Protégé:**
*(Nota: O SWRL puro não lida bem com negação forte "NOT EXISTS" devido à suposição de mundo aberto da Web Semântica. Para a banca, faremos a inferência do caminho positivo ou usaremos artifícios DL-Safe).*

Abordagem alternativa e robusta para SWRL (Detectar que a atualização ocorre):
```text
WhileNode(?w) ^ evaluatesVariable(?w, ?v) ^ containsNode(?w, ?a) ^ AttrNode(?a) ^ assignsVariable(?a, ?v) -> isProperlyUpdated(?w, true)
```
*Explicação para a banca:* Se o laço infinito for o oposto de `isProperlyUpdated`, a ontologia prova que o aluno domina o fluxo contínuo.

### 2.2. O Caso do "Acumulador Não Inicializado"
**Conceito em Português:** *"Se um aluno faz uma atribuição que usa uma variável (ex: x = x + 1), mas essa variável nunca sofreu uma atribuição antes nem tem valor inicial, é um erro."*

**Regra SWRL Sugerida:**
```text
AttrNode(?a) ^ assignsVariable(?a, ?v) ^ evaluatesVariable(?a, ?v) ^ hasInitialValue(?v, false) -> demonstratesMisconception(?a, VariavelNaoInicializada)
```
*(Para isso, precisaremos criar um Data Property boolean `hasInitialValue` nas variáveis).*

---

## 3. Próximo Passo Prático no Protégé

Para elevar a ontologia ao nível de banca, o passo imediato no WebProtégé é:
1. Criar a classe **`VariableNode`** (filha de `ASTNode`).
2. Criar as Object Properties: **`containsNode`**, **`evaluatesVariable`**, **`assignsVariable`**.
3. Criar uma Data Property: **`hasInitialValue`** (do tipo `boolean`).

Ao fazer isso, você arma o palco perfeito para injetar as instâncias e ver a ontologia "ganhar vida" resolvendo o código sozinha.
