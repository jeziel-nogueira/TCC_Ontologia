# Proposta de Estrutura do Documento do TCC (Foco em Ontologias)

Abaixo apresento uma proposta de sumário enxuta, focada quase integralmente na área de **Engenharia de Ontologias**, tirando um pouco o foco do ecossistema de software (Moodle/Parser) e focando na modelagem, construção e validação do Grafo de Conhecimento ASTBITS.

---

## 1. Introdução

A programação introdutória é historicamente um dos maiores desafios no ensino de Computação, apresentando altas taxas de reprovação. Os alunos frequentemente lutam para traduzir abstrações mentais em instruções algorítmicas rigorosas. Ferramentas de programação visual, como o iVProg, buscam mitigar a barreira sintática, mas a correção de exercícios ainda esbarra em um problema estrutural: o *gap* semântico.

O *gap* semântico ocorre porque o código fonte (ou sua representação em Árvore de Sintaxe Abstrata - AST) descreve apenas o "como" o programa foi escrito, mas não o "o quê" o aluno compreendeu ou deixou de compreender. Corretores automáticos tradicionais avaliam a saída do código (casos de teste), mas são incapazes de diagnosticar a raiz conceitual (*misconception*) que originou o erro, impossibilitando a geração de feedbacks pedagógicos precisos.

Para solucionar esse problema, o objetivo principal deste trabalho é construir e validar a Ontologia ASTBITS, um Grafo de Conhecimento formal baseado em Web Semântica. Este artefato tem como objetivos específicos: (1) mapear Componentes de Conhecimento (KCs) de programação introdutória, (2) criar uma taxonomia que relacione a estrutura da AST com a semântica do código e (3) modelar lógicas de diagnóstico (via regras SWRL) capazes de inferir automaticamente defasagens de aprendizagem com o uso de um motor de inferência (Reasoner).

O trabalho está estruturado da seguinte forma: o Capítulo 2 fundamenta a Representação de Conhecimento; o Capítulo 3 descreve a metodologia *Ontology Development 101*; o Capítulo 4 apresenta a Engenharia da Ontologia e a modelagem de *misconceptions*; e o Capítulo 5 valida a Prova de Conceito (PoC).

## 2. Fundamentação Teórica (Representação do Conhecimento)

### 2.1. Web Semântica e Grafos de Conhecimento
A Web Semântica surge como uma extensão da Web na qual as informações recebem significado formal bem definido, melhorando a cooperação automatizada entre sistemas computacionais. Diferente de bancos de dados relacionais tradicionais, os Grafos de Conhecimento conectam informações dispersas através de triplas (sujeito-predicado-objeto), permitindo que máquinas não apenas armazenem, mas processem o "sentido" dos dados e realizem deduções complexas sobre o domínio mapeado.

### 2.2. O Padrão OWL e a Lógica de Descrição (DL)
Para viabilizar essa representação de forma rigorosa, a *Web Ontology Language* (OWL) é utilizada em conjunto com a Lógica de Descrição (DL). Enquanto o padrão OWL fornece a infraestrutura sintática (baseada em XML e RDF), a DL oferece a estrutura matemática decidível necessária para o raciocínio automatizado. Os construtos fundamentais dessa modelagem incluem as Classes (organização taxonômica de conceitos), as Propriedades (relações formais entre as entidades) e as Instâncias ou Indivíduos (os dados e fatos concretos observados).

### 2.3. Modelagem Pedagógica Computacional
No contexto do ensino introdutório de programação, o conhecimento é decomposto e mapeado através de Componentes de Conhecimento (KCs), que definem as unidades atômicas de habilidade que o aprendiz deve adquirir. Para que um sistema autônomo possa validar se um aluno assimilou determinado KC, é necessário que haja uma correlação direta com a estrutura do código escrito. Nesse cenário, a Árvore de Sintaxe Abstrata (AST) do programa atua como a evidência estrutural do modelo mental subjacente, servindo como uma ponte palpável entre o conceito teórico abordado e a sintaxe algorítmica digitada.

## 3. Metodologia de Construção

### 3.1. O Método *Ontology Development 101*
A engenharia da Ontologia ASTBITS fundamentou-se no rigoroso roteiro metodológico do *Ontology Development 101* proposto por Noy e McGuinness. A abordagem iterativa compreende etapas fundamentais: o estabelecimento do domínio de aplicação e do escopo do artefato, a elicitação dos termos de referência, a construção progressiva da hierarquia de classes, a definição topológica das propriedades epistemológicas e, por fim, o povoamento experimental do modelo com instâncias de teste.

### 3.2. Questões de Competência (CQs)
A delimitação funcional do grafo foi embasada na definição de Questões de Competência (CQs). Elas assumem o papel de requisitos de sistema, representando as perguntas pragmáticas que a base de conhecimento precisa responder matematicamente após sua conclusão. Foram estipuladas perguntas de domínio pedagógico, tais como: "Quais são os pré-requisitos lógicos para assimilar o uso de uma estrutura de repetição?" ou "Dado um nó específico na AST, qual erro teórico de programação o estudante cometeu?".

### 3.3. Ferramental Utilizado
O processo prático de concepção ocorreu no software Protégé Desktop. Apesar da disponibilidade contemporânea de editores em nuvem, como o WebProtégé, a alternativa desktop demonstrou-se arquiteturalmente necessária. O Protégé Desktop garante controle total sobre a geração determinística dos Identificadores de Recurso (URIs), evitando a poluição semântica por UUIDs, e fornece suporte direto ao plugin *SWRLTab*. Dessa forma, a validação de regras de inferência e testes práticos com motores de raciocínio, como o Drools, tornam-se nativos ao fluxo de desenvolvimento.

## 4. Engenharia da Ontologia ASTBITS (O Núcleo do Trabalho)

### 4.1. Definição do Escopo e Domínio
A Ontologia ASTBITS foi concebida com um escopo delimitado à programação introdutória (também conhecida na literatura como currículo CS1). Com foco primordial na redução de atrito sintático de alunos iniciantes, o domínio foi ancorado nos padrões operacionais gerados pelo ambiente visual de programação iVProg, de onde as árvores sintáticas são extraídas.

### 4.2. Taxonomia e Classes
A hierarquia topológica da ontologia divide-se em quatro superclasses disjuntas principais, organizando formalmente as abstrações do ecossistema computacional: `KnowledgeComponent` (mapeando habilidades atômicas mentais), `ASTNode` (mapeando a sintaxe estrita da linguagem visual), `KnowledgeArea` (unidades globais de aprendizado) e `Misconception` (erros clássicos de concepção algorítmica).

### 4.3. Propriedades e Relações Epistemológicas
As pontes conceituais (*Object Properties*) compõem a espinha dorsal lógica do modelo. Entre os KCs, propriedades como `hasPrerequisite`, `uses` e `specializes` permitem ao sistema deduzir trilhas de aprendizado e progressões ideais. No entanto, a conexão fundamental se dá através da propriedade `isEvidencedBy`, a qual transcende camadas do modelo ao ligar um conceito inteiramente pedagógico a um nó abstrato da AST.

### 4.4. O Dicionário de KCs e o Casamento Sintático
Para fornecer base teórica ao artefato, foi desenvolvido um Dicionário de KCs detalhado. Este processo resultou no mapeamento estrito de 22 Componentes de Conhecimento estruturais de programação básica e no alinhamento de cada um com suas respectivas assinaturas lógicas (*patterns*) no esquema JSON retornado em tempo real pelo sistema iVProg, eliminando ambiguidades entre teoria de ensino e infraestrutura de TI.

### 4.5. Modelagem de Erros (*Misconceptions*)
A capacidade de diagnóstico cirúrgico provém do mapeamento de um catálogo estruturado contendo os 12 erros mais comumente observados em alunos de programação introdutória. A ontologia associa a disfunção do modelo mental do estudante (por exemplo, a crença na magia de uma "Condição Estática") a um rastro tangível e matemático encontrado na árvore sintática, criando uma correlação direta entre ignorância conceitual e anomalia de código.

## 5. Avaliação e Validação da Ontologia

### 5.1. Validação de Consistência
Visando garantir a solidez da base matemática projetada, iterativas avaliações de sanidade foram conduzidas utilizando *Reasoners* padrão de mercado, notadamente o motor HermiT. Os testes de consistência atestaram a viabilidade formal da taxonomia proposta, assegurando a absoluta ausência de paradoxos semânticos e de classes insatisfatíveis ao longo do ciclo de modelagem.

### 5.2. Prova de Conceito (PoC) com Regras SWRL
A eficácia do diagnóstico automatizado de *misconceptions* foi integralmente validada por meio de uma Prova de Conceito prática. Codificaram-se sete regras rigorosas de detecção, utilizando a sintaxe *Semantic Web Rule Language* (SWRL). Durante os testes, instanciou-se artificialmente um indivíduo do tipo `IfNode` contendo uma expressão configurada estaticamente como verdadeira (`isConstant = true`). Ao se invocar a rotina de raciocínio lógico pelo motor Drools, o sistema ativou a cadeia de regras de maneira totalmente independente, inserindo dinamicamente no grafo a relação `demonstratesMisconception` associada ao `Erro_CondicaoEstatica`. Este feito provou empiricamente a aderência da premissa central do trabalho na inferência correta da defasagem a partir da morfologia do código estudantil.

### 5.3. Justificativa de Arquitetura (OWA)
O processo de validação descortinou um fator arquitetural primordial decorrente da fundamentação do OWL: a Hipótese do Mundo Aberto (OWA). Descobriu-se que diagnósticos conceituais baseados em omissão de blocos (como o esquecimento de atualizar uma variável num loop, tipificando o "Loop Infinito") não poderiam ser logicamente testados com *Negation As Failure* (NAF) puramente via SWRL no ecossistema Protégé. A pesquisa determinou que embutir axiomas de fechamento restritivo (*Closure Axioms*) para emular a Hipótese do Mundo Fechado (CWA) descaracterizaria a filosofia inerente às Ontologias de alto nível, culminando em um antipadrão de projeto. Como resultado, documentou-se a decisão técnica de tratar as regressões negativas através de consultas estritas usando a linguagem SPARQL nas futuras implementações operacionais do framework.

## 6. Considerações Finais

### 6.1. Contribuições do Modelo ASTBITS
As contribuições consolidadas na monografia corroboram a hipótese da viabilidade plena do uso de Grafos de Conhecimento para suporte educacional focado na programação básica. Ao transpor o paradigma limitante de validadores focados apenas na aferição de saídas do terminal (correto ou errado), o artefato gerado investe na raiz ontológica do processo cognitivo humano, abrindo flanco metodológico tangível para que sistemas inteligentes no ensino gerem tutoria e intervenções *just-in-time* precisas, assertivas e adaptadas ao deslize real do raciocínio lógico de cada aluno.

### 6.2. Limitações Ontológicas
Ao se demarcar firmemente os contornos do trabalho, torna-se necessário explicitar restrições ao escopo prático atingido: a modelagem não cobre, de forma intencional, os chamados comportamentos emergentes executados no paradigma dinâmico e em tempo de execução (testes baseados no estado da memória em *runtime*). O Grafo ASTBITS foca-se estrita e assertivamente na morfologia tática da sintaxe – o comportamento estático e apriorístico da arborescência do algoritmo submetido.

### 6.3. Trabalhos Futuros
A projeção imediata derivada desta modelagem base impulsiona o desenvolvimento de uma esteira analítica em ambiente conteudista (LMS), materializada em *Parsers* (aplicações desenvolvidas em Python ou Java, a exemplo do vindouro projeto Rubio). Esses artefatos de infraestrutura backend serão incubidos de interceptar submissões do estudante no Moodle, varrer a JSON resultante, converter ativamente esta em instâncias autênticas a serem assimiladas pelo Grafo ASTBITS, triggar a validação Drools ou rotinas em SPARQL e, finalmente, repassar ao *frontend* as exortações e sugestões reparadoras na língua de origem do discente.

## Referências
*(Tese do Prof. Hagstrom, Maurício B. Almeida, Noy & McGuinness, W3C, etc.)*
