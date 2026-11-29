# Modelagem de Erros Conceituais (Misconceptions)

Este documento descreve como a ontologia ASTBITS detecta e diagnostica erros conceituais (*misconceptions*) e defasagens de aprendizagem a partir da análise da árvore abstrata do iVProg.

A capacidade de inferir o que o aluno "não sabe" ou "entendeu errado" baseando-se em evidências estruturais é o principal valor do nosso Grafo de Conhecimento.

---

## 1. Estrutura na Ontologia (A Adicionar no Protégé)

Para comportar os diagnósticos, as seguintes entidades deverão existir na ontologia v0.5:

*   **Classe Base:** `ErroConceitual` (ou `Misconception`), no mesmo nível hierárquico (irmã) de `KnowledgeComponent` e `ASTNode`.
*   **Propriedade de Diagnóstico (Object Property):** `demonstratesMisconception` (Domínio: `ASTSubmission`, Range: `Misconception`).
*   **Propriedades Estruturais Auxiliares:** `containsNode`, `evaluatesVariable`, `assignsVariable`, `immediatelyPrecedes`.

---

## 2. Catálogo Padronizado de Erros e Lógica Diagnóstica (Regras)

Abaixo mapeamos os erros mais comuns no aprendizado inicial (CS1), padronizados com o modelo mental, assinatura em AST e código de inferência (SWRL e SPARQL).

### [Código do Erro: MISC_01] - Loop Infinito (Falta de Atualização de Estado)

* **Componente de Conhecimento (KC) Alvo:** Iteração (`KC_CF_04`) e Atribuição (`KC_DE_05`).
* **Modelo Mental / Misconception Subjacente:** O aluno compreende a necessidade de um laço para repetir instruções, mas não assimila que a variável de controle que sustenta a condição do laço deve ser alterada dinamicamente *dentro* do bloco. Ele encara a condição de parada como uma propriedade que se resolverá magicamente ou externamente.
* **Padrão Estrutural na AST do iVProg:** 
  - A AST possui um nó `type: "while"`.
  - A variável testada na sua propriedade `exp` (condição) não aparece como alvo de nenhuma atribuição (`type: "attr"`) dentro da propriedade `nodes` (bloco interno).
* **Regra SWRL de Inferência:**
  ```swrl
  WhileNode(?w) ^ hasConditionVariable(?w, ?v) ^ notHasAssignmentNodeInside(?w, ?v) ^ ASTSubmission(?sub) ^ containsNode(?sub, ?w) -> demonstratesMisconception(?sub, Erro_LoopInfinito)
  ```
* **Consulta SPARQL:**
  ```sparql
  PREFIX astbits: <http://www.semanticweb.org/astbits/ontologies/2026#>
  SELECT ?sub ?whileNode
  WHERE {
    ?sub a astbits:ASTSubmission ;
         astbits:containsNode ?whileNode .
    ?whileNode a astbits:WhileNode ;
               astbits:evaluatesVariable ?var .
    FILTER NOT EXISTS {
      ?whileNode astbits:containsNode ?attrNode .
      ?attrNode a astbits:AttrNode ;
                astbits:assignsVariable ?var .
    }
  }
  ```
* **Dica Contextual Adaptativa:**
  - *Nível 1 (Reflexão):* O seu laço de repetição está verificando uma variável para saber quando parar. Mas, dentro do laço, o valor dessa variável muda alguma vez? Como o programa vai saber que é hora de parar se o valor for sempre o mesmo?
  - *Nível 2 (Orientação à AST):* Adicione um bloco de Atribuição dentro do seu laço "Enquanto" para atualizar o valor da variável de controle a cada rodada.

### [Código do Erro: MISC_02] - Condicional Vazia (Estrutura Sem Efeito)

* **Componente de Conhecimento (KC) Alvo:** Desvio Condicional (`KC_CF_03`).
* **Modelo Mental / Misconception Subjacente:** O estudante entende a sintaxe de criar um bloco, mas falha na compreensão semântica de que o desvio serve para encapsular ações específicas. O bloco atua apenas como "decoração" do código.
* **Padrão Estrutural na AST do iVProg:** 
  - A AST possui um nó `type: "if"`.
  - Os arrays internos `nodes1` (Verdadeiro) e `nodes2` (Falso) estão totalmente vazios.
* **Regra SWRL de Inferência:**
  ```swrl
  IfNode(?if) ^ hasEmptyTrueBranch(?if, true) ^ hasEmptyFalseBranch(?if, true) ^ ASTSubmission(?sub) ^ containsNode(?sub, ?if) -> demonstratesMisconception(?sub, Erro_DesvioVazio)
  ```
* **Consulta SPARQL:**
  ```sparql
  PREFIX astbits: <http://www.semanticweb.org/astbits/ontologies/2026#>
  SELECT ?sub ?ifNode
  WHERE {
    ?sub a astbits:ASTSubmission ;
         astbits:containsNode ?ifNode .
    ?ifNode a astbits:IfNode ;
            astbits:hasEmptyTrueBranch true ;
            astbits:hasEmptyFalseBranch true .
  }
  ```
* **Dica Contextual Adaptativa:**
  - *Nível 1 (Reflexão):* Você criou uma pergunta para o computador (Se X acontecer...), mas não disse a ele o que fazer nem se a resposta for Sim, nem se for Não. 
  - *Nível 2 (Orientação à AST):* Arraste comandos para dentro do bloco "Se" ou "Senão". Se nenhuma ação é necessária, você pode remover o bloco condicional inteiro.

### [Código do Erro: MISC_03] - Variável de Acumulador Não Inicializada

* **Componente de Conhecimento (KC) Alvo:** Estado do programa (`KC_CF_01`), Atribuição (`KC_DE_05`).
* **Modelo Mental / Misconception Subjacente:** Confusão entre a matemática clássica (onde uma incógnita pode ser trabalhada conceitualmente) e a memória de computador. O aluno tenta ler ou somar um valor a uma variável que o computador ainda desconhece, esperando que o sistema assuma "zero" automaticamente.
* **Padrão Estrutural na AST do iVProg:** 
  - Em um `type: "attr"`, a variável destino aparece dentro do seu próprio array `exp`.
  - O dicionário `vars` não possui `initialValue` para esse ID.
* **Regra SWRL de Inferência:**
  ```swrl
  AttrNode(?attr) ^ assignsVariable(?attr, ?var) ^ evaluatesVariable(?attr, ?var) ^ hasInitialValue(?var, false) -> demonstratesMisconception(?attr, Erro_VariavelNaoInicializada)
  ```
* **Consulta SPARQL:**
  ```sparql
  PREFIX astbits: <http://www.semanticweb.org/astbits/ontologies/2026#>
  SELECT ?sub ?attrNode ?var
  WHERE {
    ?sub a astbits:ASTSubmission ;
         astbits:containsNode ?attrNode .
    ?attrNode a astbits:AttrNode ;
              astbits:assignsVariable ?var ;
              astbits:evaluatesVariable ?var .
    ?var astbits:hasInitialValue false .
  }
  ```
* **Dica Contextual Adaptativa:**
  - *Nível 1 (Reflexão):* Você mandou o computador calcular "valor + 1", mas qual é o valor original antes dessa conta começar? O computador não sabe inventar um número inicial.
  - *Nível 2 (Orientação à AST):* Antes de usar essa variável na conta matemática, você precisa criar uma Atribuição (ex: = 0) no início do programa para inicializá-la.

### [Código do Erro: MISC_04] - Inicialização de Acumulador no Laço

* **Componente de Conhecimento (KC) Alvo:** Iteração (`KC_CF_04`) e Atribuição (`KC_DE_05`).
* **Modelo Mental / Misconception Subjacente:** Dificuldade com escopo. O aluno sabe que o acumulador precisa ser inicializado (ex: soma = 0), mas coloca essa instrução *dentro* do laço de repetição, fazendo com que o histórico seja perdido a cada iteração.
* **Padrão Estrutural na AST do iVProg:** 
  - Dentro do `nodes` de um `type: "while"`, há um `attr` que atribui uma constante a uma variável, e outro `attr` que acumula valor nela.
* **Regra SWRL de Inferência:**
  ```swrl
  WhileNode(?w) ^ containsNode(?w, ?init) ^ AttrNode(?init) ^ evaluatesToConstant(?init, true) ^ containsNode(?w, ?acum) ^ AttrNode(?acum) ^ evaluatesVariable(?acum, ?var) ^ assignsVariable(?init, ?var) -> demonstratesMisconception(?w, Erro_InicializacaoAcumuladorNoLaco)
  ```
* **Consulta SPARQL:**
  *(Omitida por brevidade, estruturalmente similar à regra SWRL validando nós irmãos no laço).*
* **Dica Contextual Adaptativa:**
  - *Nível 1 (Reflexão):* Todo mês você guarda dinheiro num cofrinho. Se a primeira coisa que você fizer todo mês for esvaziar o cofrinho (soma = 0), quanto você vai ter no final do ano?
  - *Nível 2 (Orientação à AST):* Mova o bloco de Atribuição que zera a variável para **fora e antes** do bloco de repetição (Enquanto).

### [Código do Erro: MISC_05] - Sobrescrita Imediata (Dead Store)

* **Componente de Conhecimento (KC) Alvo:** Atualização de Estado (`KC_DE_05`) e Execução Sequencial (`KC_CF_02`).
* **Modelo Mental / Misconception Subjacente:** Falha em entender a execução sequencial instrução-por-instrução. O aluno atribui dois valores diferentes à mesma variável de forma seguida, achando que o computador guarda um "histórico" das duas coisas, quando na verdade a primeira instrução é destruída imediatamente.
* **Padrão Estrutural na AST do iVProg:** 
  - Dois nós consecutivos no mesmo array (ex: `read` seguido de `attr`) operando sobre a mesma `variable` sem uso intermediário.
* **Regra SWRL de Inferência:**
  ```swrl
  SequentialBlock(?seq) ^ containsNode(?seq, ?n1) ^ containsNode(?seq, ?n2) ^ immediatelyPrecedes(?n1, ?n2) ^ assignsVariable(?n1, ?var) ^ assignsVariable(?n2, ?var) ^ notEvaluatesVariable(?n2, ?var) ^ ASTSubmission(?sub) -> demonstratesMisconception(?sub, Erro_SobrescritaImediata)
  ```
* **Dica Contextual Adaptativa:**
  - *Nível 1 (Reflexão):* Você guardou um papel numa gaveta e, no segundo seguinte, jogou outro papel por cima. O primeiro papel serviu para alguma coisa?
  - *Nível 2 (Orientação à AST):* Você tem dois blocos seguidos alterando a mesma variável. O computador vai ignorar completamente o primeiro bloco. Apague-o ou mude o nome da variável.

### [Código do Erro: MISC_06] - Falsa Atualização de Estado

* **Componente de Conhecimento (KC) Alvo:** Expressão (`KC_DE_03`), Atribuição (`KC_DE_05`) e Iteração (`KC_CF_04`).
* **Modelo Mental / Misconception Subjacente:** Esquecimento da auto-referência. Para incrementar um valor, o aluno reatribui um literal constante (ex: `x = 1`) ao invés de usar `x = x + 1`.
* **Regra SWRL de Inferência:**
  ```swrl
  WhileNode(?w) ^ hasConditionVariable(?w, ?var) ^ containsNode(?w, ?attr) ^ AttrNode(?attr) ^ assignsVariable(?attr, ?var) ^ notEvaluatesVariable(?attr, ?var) ^ ASTSubmission(?sub) -> demonstratesMisconception(?sub, Erro_FalsaAtualizacaoEstado)
  ```

### [Código do Erro: MISC_07] - Saída Prematura no Laço

* **Componente de Conhecimento (KC) Alvo:** Escopo e Repetição (`KC_CF_04`) e Saída de Dados (`KC_ES_02`).
* **Modelo Mental / Misconception Subjacente:** Falha no entendimento do escopo. O aluno quer imprimir o resultado final, mas insere o comando de impressão (write) dentro do laço iterativo.
* **Regra SWRL de Inferência:**
  ```swrl
  WhileNode(?w) ^ containsNode(?w, ?write) ^ WriteNode(?write) ^ evaluatesVariable(?write, ?varA) ^ isAccumulatorVariable(?varA, true) -> demonstratesMisconception(?w, Erro_SaidaPrematuraNoLaco)
  ```

### [Código do Erro: MISC_08] - Ramificações Condicionais Idênticas

* **Componente de Conhecimento (KC) Alvo:** Desvio Condicional (`KC_CF_03`) e Expressão (`KC_DE_03`).
* **Modelo Mental / Misconception Subjacente:** O aluno tenta cobrir "todos os casos possíveis" criando um IF-ELSE, mas clona exatamente os mesmos comandos para o caso verdadeiro e falso, tornando o teste irrelevante.
* **Regra SWRL de Inferência:**
  ```swrl
  IfNode(?i) ^ hasTrueBranch(?i, ?n1) ^ hasFalseBranch(?i, ?n2) ^ hasSameStructure(?n1, ?n2) -> demonstratesMisconception(?i, Erro_RamificacoesIdenticas)
  ```

### [Código do Erro: MISC_10] - Condição Estática Tautológica

* **Componente de Conhecimento (KC) Alvo:** Condicional (`KC_CF_03`) e Avaliação de expressão (`KC_DE_04`).
* **Modelo Mental / Misconception Subjacente:** O aluno cria um teste que não usa variáveis (ex: `se 1 == 1`), falhando em generalizar o fluxo dinâmico do programa.
* **Padrão Estrutural na AST do iVProg:** Um `type: "if"` cujo array `exp` contém apenas operandos do tipo constante (`t: "lit"`), sem `t: "var"`.
* **Regra SWRL de Inferência:**
  ```swrl
  IfNode(?if) ^ hasCondition(?if, ?exp) ^ isConstant(?exp, true) -> demonstratesMisconception(?if, Erro_CondicaoEstatica)
  ```
* **Dica Contextual Adaptativa:**
  - *Nível 2 (Orientação à AST):* A condição atual do bloco "Se" sempre terá o mesmo resultado. Coloque uma variável na comparação.

### [Código do Erro: MISC_11] - Hardcoding de Casos de Teste (Teste Simulado)

* **Componente de Conhecimento (KC) Alvo:** Expressão (`KC_DE_03`), Saída básica (`KC_ES_02`) e Variável (`KC_DE_01`).
* **Modelo Mental / Misconception Subjacente:** A síndrome de "programar para o caso de teste". O aluno ignora a matemática do problema e cria vários "IFs" verificando a entrada específica do professor para imprimir o gabarito.
* **Padrão Estrutural na AST do iVProg:** O `exp` de um IF testa se uma variável é igual a uma constante, e logo dentro, o comando de saída imprime outra constante literal fixa, sonegando o processamento matemático real.
* **Regra SWRL de Inferência:**
  ```swrl
  IfNode(?if) ^ hasCondition(?if, ?exp) ^ comparesWith(?exp, ?litCond) ^ hasThenBody(?if, ?then) ^ containsNode(?then, ?write) ^ WriteNode(?write) ^ isConstant(?write, true) -> demonstratesMisconception(?if, Erro_Hardcoding)
  ```

### [Código do Erro: MISC_12] - Auto-atribuição Redundante (Identidade Estática)

* **Componente de Conhecimento (KC) Alvo:** Atribuição (`KC_DE_05`) e Expressão (`KC_DE_03`).
* **Modelo Mental / Misconception Subjacente:** Confusão algébrica. O aluno atribui a variável a ela mesma (ex: `X = X`) acreditando que a declaração da identidade "lembra" o computador do dado.
* **Padrão Estrutural na AST do iVProg:** Um `type: "attr"` cuja variável alvo é estritamente igual à variável contida isoladamente no array `exp`.
* **Regra SWRL de Inferência:**
  ```swrl
  AttrNode(?attr) ^ assignsVariable(?attr, ?var) ^ evaluatesVariable(?attr, ?var) ^ isSingleOperand(?attr, true) -> demonstratesMisconception(?attr, Erro_AutoAtribuicaoRedundante)
  ```

---

## 3. Justificativa Acadêmica: Limitações do SWRL e a Hipótese do Mundo Aberto (OWA)

Embora os 11 *misconceptions* tenham sido mapeados e modelados conceitualmente neste documento, apenas um subconjunto estritamente positivo (Regras 03, 04, 07, 08, 10, 11 e 12) foi instanciado e validado como Prova de Conceito (PoC) no motor de inferência do Protégé (Drools via SWRLTab).

A exclusão prática da validação computacional direta das regras 01, 02, 05 e 06 deve-se a um pilar fundamental da Web Semântica: a **Hipótese do Mundo Aberto (Open World Assumption - OWA)**.

No paradigma OWA, a ausência de uma afirmação não implica que ela seja falsa; implica apenas que a informação é *desconhecida*. Diversos erros conceituais de programação caracterizam-se exatamente por omissões do aluno — como "o aluno NÃO inseriu uma atribuição dentro do laço" (Erro 01) ou "o bloco condicional está VAZIO" (Erro 02).

Para que o sistema conclua um diagnóstico baseado em uma ausência, ele precisa operar sob a premissa de **Negation as Failure (NAF - Negação por Falha)**. A linguagem padrão SWRL (*Semantic Web Rule Language*) foi desenhada para processar inferências monotônicas baseadas na presença de fatos (`Se A e B existem, infere-se C`), e não suporta NAF de forma trivial em sua sintaxe básica.

Contornar essa limitação dentro do Protégé exigiria a modelagem de ganchos complexos (como OWL *Disjoint Classes* ou extensões proprietárias e impuras como o `swrlb:not`), o que ultrapassa o escopo de viabilidade da PoC do trabalho. 

Sendo assim, estabelece-se que as lógicas que dependem de negação permanecerão registradas de forma teórica neste catálogo e poderão ser facilmente recuperadas numa futura camada de software externa usando a linguagem de consultas SPARQL (que, através do operador `FILTER NOT EXISTS`, opera sob a Hipótese do Mundo Fechado, lidando perfeitamente com omissões). As lógicas estritamente positivas listadas servem de atestado de viabilidade para o artefato ontológico criado.

### 3.1. Alternativas de Contorno e Inviabilidade Arquitetural

Apesar da limitação inerente da Hipótese do Mundo Aberto, forçar o fechamento do mundo (simulando a *Closed World Assumption*) dentro de uma ontologia puramente em OWL/SWRL é tecnicamente possível através de abordagens de modelagem específicas:

1. **Axiomas de Fechamento (*Closure Axioms*):** O sistema extrator precisaria injetar dinamicamente declarações universais exaustivas, garantindo matematicamente que um nó possui *apenas* os filhos explicitamente declarados (ex: `IfNode_1 type (containsNode only {Node_A, Node_B})`).
2. **Restrições de Cardinalidade Máxima:** A criação de subclasses lógicas dedutivas, como um `IfVazio` definido estruturalmente por `IfNode and (containsNode max 0 ASTNode)`.

No entanto, ambas as abordagens transferem uma carga desproporcional para o *parser* externo (que converte o código do iVProg em triplas RDF). O extrator precisaria poluir a ontologia gerando uma quantidade massiva de axiomas de restrição estrutural para cada linha de código submetida pelo aluno. 

Isso acarreta um antipadrão de Arquitetura de Software: aumenta exponencialmente a complexidade computacional do *Reasoner* (motor de inferência) e desvirtua o propósito da ontologia, transformando um modelo de representação de conhecimento semântico em um esquema rígido de banco de dados relacional. Portanto, embora possível no Protégé, justificar a delegação das regras negativas para uma linguagem de consulta apropriada (SPARQL) demonstra maior maturidade de engenharia e adequação aos padrões W3C.
