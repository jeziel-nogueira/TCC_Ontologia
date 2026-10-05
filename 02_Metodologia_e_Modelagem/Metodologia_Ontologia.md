# Metodologia de Construção da Ontologia (Ontology Development 101)

---

## 1. Definição Formal: O Mnemônico CRIA

O acrônimo **CRIA** é um mnemônico clássico e didático utilizado na Engenharia de Ontologias para representar a definição matemática formal de uma ontologia.

Na literatura científica (especialmente a partir de *Studer et al., 1998* e do livro *Ontologia na Prática* do Prof. Maurício B. Almeida), define-se formalmente que uma ontologia é uma 4-tupla:

$$\mathcal{O} = \langle C, R, I, A \rangle$$

No contexto do nosso projeto com o **iVProg** e o **Moodle**, esses quatro conjuntos significam:

| Conjunto | Significado Teórico | Aplicação Prática no Projeto | Equivalente no Protégé / OWL |
| :---: | :--- | :--- | :--- |
| **C** | **Classes** | Conceitos do domínio de programação introdutória e do processo pedagógico (ex.: `Variavel`, `LacoDeRepeticao`, `ExpressaoLogica`, `Estudante`, `ErroConceitual`). | `owl:Class` |
| **R** | **Relações** | Como as classes se conectam sintática e pedagogicamente (ex.: `isPrerequisiteOf`, `correspondsToASTNode`, `hasMisconception`). | `owl:ObjectProperty` |
| **I** | **Instâncias** | Indivíduos concretos do mundo real (ex.: o aluno `Estudante_01`, a variável `contador`, a submissão `Submissao_Exercicio_02`). | `owl:NamedIndividual` |
| **A** | **Axiomas** | Regras lógicas e restrições inegociáveis do domínio (ex.: "Laço `While` é disjunto de `If`", "A relação `isPrerequisiteOf` é transitiva"). | Restrições, `owl:disjointWith`, Regras SWRL |

---

## 2. Roteiro Metodológico: Ontology Development 101

Baseado na metodologia consolidada de **Natalya F. Noy e Deborah L. McGuinness** (Universidade de Stanford, 2001), adaptada para o domínio de **Ensino de Programação Básica com iVProg e ASTs**.

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Determinar Domínio, Escopo e Questões de Competência     │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Considerar a Reutilização de Ontologias Existentes       │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. Enumerar os Termos Importantes do Domínio                │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Definir as Classes e a Hierarquia Taxonômica             │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Definir as Propriedades (Objeto e Dados)                 │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. Definir as Restrições, Axiomas e Regras de Inferência    │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. Instanciar Indivíduos e Validar com o Reasoner           │
└─────────────────────────────────────────────────────────────┘
```

---

### Passo 1: Determinar o Domínio e o Escopo

* **Qual é o domínio coberto pela ontologia?**
  * O ensino e aprendizagem de conceitos introdutórios de algoritmos e programação de computadores (CS1) por meio do ambiente visual **iVProg** (LInE - USP).
* **Para que a ontologia será usada?**
  * Para fornecer uma camada semântica e pedagógica capaz de interpretar as **Árvores de Sintaxe Abstrata (AST)** extraídas dos códigos dos estudantes no iVProg, diagnosticando equívocos conceituais (*misconceptions*) e identificando defasagens em pré-requisitos.
* **Quem utilizará a ontologia?**
  * O módulo inteligente de avaliação automática (integrado ao Moodle / iTarefa) e os professores/pesquisadores que analisarão relatórios de proficiência dos discentes.

#### Questões de Competência (Competency Questions - CQs)
As CQs são as perguntas essenciais em linguagem natural que a ontologia deve ser capaz de responder formalmente quando submetida a um motor de raciocínio (*Reasoner*) ou consultas SPARQL:

1. **CQ01:** Quais são os conceitos de programação pré-requisitos para que um aluno compreenda um determinado exercício com `Laço de Repetição`?
2. **CQ02:** A qual conceito ontológico um nó específico da AST do iVProg (ex.: `WhileStatementNode`) está semanticamente vinculado?
3. **CQ03:** Se a AST do aluno não contém a atualização da variável de controle do laço, qual **erro conceitual** (*misconception*) isso evidencia?
4. **CQ04:** Sabendo que o aluno falhou no conceito $C_2$, e que $C_1$ é pré-requisito de $C_2$, quais tópicos anteriores devem ser recomendados para revisão pedagógica?
5. **CQ05:** Quais variáveis utilizadas no programa foram declaradas mas nunca inicializadas ou lidas?

---

### Passo 2: Considerar a Reutilização de Ontologias Existentes

* Investigar vocabulários consolidados no W3C e ontologias educacionais:
  * **Dublin Core (DC)**: Para metadados bibliográficos e educacionais básicos.
  * **IEEE LOM (Learning Object Metadata)**: Para estruturação de objetos de aprendizagem.
  * **Ontologias Nacionais de Computação**: Como a modelagem de conceitos de Pensamento Computacional alinhada à BNCC-Computação (ex.: artigo da Revista Aracé, 2025).

---

### Passo 3: Enumerar os Termos Importantes do Domínio

Listagem preliminar do vocabulário que compõe o ecossistema do iVProg e a análise sintática/pedagógica:

* **Conceitos de Programação (Lógica):**
  * Algoritmo, Variável, Constante, Identificador;
  * Tipos de Dados Primitivos (Inteiro, Real, Booleano, Texto);
  * Expressões (Aritméticas, Relacionais, Lógicas);
  * Operadores (Soma, Subtração, Igualdade, Maior que, E lógico, OU lógico);
  * Estruturas de Decisão (Se, Se-Senão);
  * Estruturas de Repetição (Enquanto, Para, Repita-Até);
  * Estruturas de Dados Homogêneas (Vetores / Matrizes);
  * Comandos de Entrada/Saída (Leia, Escreva);
  * Funções / Sub-rotinas (Parâmetros, Retorno).

* **Conceitos Sintáticos (Estrutura da AST):**
  * `ProgramNode`, `BlockNode`, `VariableDeclarationNode`, `AssignmentNode`;
  * `BinaryExpressionNode`, `UnaryExpressionNode`, `LiteralNode`;
  * `IfStatementNode`, `WhileStatementNode`, `ForStatementNode`.

* **Conceitos Pedagógicos e Diagnósticos:**
  * `Estudante`, `Exercicio`, `Submissao`, `Gabarito`;
  * `PreRequisito`, `NivelDeDificuldade`;
  * `ErroConceitual` (*Misconception*):
    * Loop Infinito (falha de atualização da variável de controle);
    * Variável Não Inicializada;
    * Condição com Operador Invertido;
    * Desvio Condicional Vazio.

---

### Passo 4: Definir as Classes e a Hierarquia Taxonômica

Adotaremos uma abordagem mista (*middle-out*), organizando os conceitos em grandes eixos:

```text
owl:Thing
├── ConceitoPedagogico
│   ├── PreRequisito
│   ├── ObjetivoDeAprendizagem
│   └── ErroConceitual (Misconception)
│       ├── ErroDeControleDeFluxo
│       └── ErroDeManipulacaoDeVariavel
├── ConceitoDeProgramacao
│   ├── ElementoDeDado
│   │   ├── Variavel
│   │   ├── Constante
│   │   └── TipoDeDado
│   │       ├── TipoPrimitivo (Inteiro, Real, Booleano, Texto)
│   │       └── TipoEstruturado (Vetor, Matriz)
│   ├── Expressao
│   │   ├── ExpressaoAritmetica
│   │   ├── ExpressaoRelacional
│   │   └── ExpressaoLogica
│   └── EstruturaDeControle
│       ├── EstruturaCondicional (Se, Se-Senao)
│       └── EstruturaDeRepeticao (Enquanto, Para)
├── EstruturaSintatica (ASTNode)
│   ├── NoDeDeclaracao
│   ├── NoDeComando
│   └── NoDeExpressao
└── EntidadeDoAmbiente
    ├── Estudante
    ├── Exercicio
    └── Submissao
```

---

### Passo 5: Definir as Propriedades (Relações e Atributos)

#### 5.1. Propriedades de Objeto (Object Properties - Relações)
Conectam instâncias de classes entre si:

* `isPrerequisiteOf` (Domínio: `ConceitoDeProgramacao`, Imagem: `ConceitoDeProgramacao`) — **Transitiva**.
* `correspondsToASTNode` (Domínio: `ConceitoDeProgramacao`, Imagem: `EstruturaSintatica`).
* `hasPart` / `isPartOf` (Composição de blocos de código).
* `demonstratesMisconception` (Domínio: `Submissao`, Imagem: `ErroConceitual`).
* `hasAssociatedConcept` (Domínio: `Exercicio`, Imagem: `ConceitoDeProgramacao`).

#### 5.2. Propriedades de Dados (Data Properties - Atributos)
Associam indivíduos a valores literais primitivos:

* `hasIdentifierName` (String: nome da variável ou função).
* `hasLineNumber` (Integer: linha do código no iVProg).
* `difficultyLevel` (Integer ou Enum: 1 a 5).
* `expectedTestCasesCount` (Integer: total de casos de teste no gabarito).

---

### Passo 6: Definir as Restrições, Axiomas e Regras de Inferência

* **Disjunção (`owl:disjointWith`):**
  * `EstruturaCondicional` é disjunta de `EstruturaDeRepeticao` (um comando de controle não pode ser ambos ao mesmo tempo).
* **Restrições de Cardinalidade:**
  * Toda `Variavel` tem exatamente 1 `TipoDeDado` (`exactly 1 TipoDeDado`).
* **Transitividade:**
  * Se $A \xrightarrow{\text{isPrerequisiteOf}} B$ e $B \xrightarrow{\text{isPrerequisiteOf}} C$, o *Reasoner* infere automaticamente que $A \xrightarrow{\text{isPrerequisiteOf}} C$.
* **Regra de Inferência (Exemplo em SWRL):**
  * Se uma submissão apresenta erro no laço e não atualizou o contador, diagnosticar defasagem na variável de controle:
    $$\text{Submissao}(?s) \land \text{falhaNoNo}(?s, ?n) \land \text{WhileNode}(?n) \land \text{semAtualizacao}(?n) \implies \text{demonstratesMisconception}(?s, \text{LoopInfinitoPorFaltaDeIncremento})$$

---

### Passo 7: Criar Instâncias e Validar com o Reasoner

* **Cenário de Teste / Instanciação:**
  * Criar instâncias correspondentes a um exercício clássico do iVProg: **"Calcular a média de N notas"**.
  * Criar os indivíduos do gabarito (nós esperados da AST).
  * Criar os indivíduos de uma submissão com erro comum de estudante (ex.: esqueceu de ler a nota dentro do laço `enquanto`).
* **Validação:**
  * Executar o raciocinador lógico (**HermiT** ou **Pellet** no Protégé) para garantir que:
    1. A ontologia é logicamente consistente (sem contradições);
    2. A hierarquia inferida reflete as regras estabelecidas;
    3. As Questões de Competência (CQs) são respondidas satisfatoriamente.