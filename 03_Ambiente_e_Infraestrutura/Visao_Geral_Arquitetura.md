# Visão Geral da Arquitetura: A Integração da Ontologia ASTBITS

Este documento descreve o fluxo de ponta a ponta (Pipeline) do ecossistema de avaliação, evidenciando como a Ontologia ASTBITS (referenciada como o "Bloco Verde" do metamodelo) interage com as demais camadas de software, como o iVProg, o Moodle e o Parser/Extrator de dados.

---

## O Pipeline de Integração (Passo a Passo)

### 1. O Frontend (iVProg e Moodle)
O fluxo se inicia quando o aluno interage com o ambiente visual iVProg dentro do Moodle (via módulo iAssign). O estudante constrói a resolução de um problema manipulando blocos lógicos. Ao submeter a resposta, o iVProg serializa a estrutura em um arquivo JSON (que representa a Árvore de Sintaxe Abstrata - AST) e a salva no banco de dados do Moodle.

### 2. A Ingestão de Dados (O Parser / Extrator)
A ponte técnica entre o banco de dados do Moodle e a Ontologia é realizada por um script de *Parser* externo (desenvolvido em Python ou Java, no contexto do projeto Rubio). 
O papel desta aplicação é duplo:
1. Extrair o JSON gerado pelo iVProg.
2. Utilizar uma API semântica (como `Owlready2` ou `Apache Jena`) para instanciar, dinamicamente, os elementos do JSON como **Indivíduos** dentro do arquivo `.owl` da Ontologia ASTBITS. 

### 3. O Raciocínio Lógico (A Atuação da Ontologia ASTBITS)
Com a ontologia povoada pelos dados estruturais do código do aluno, entra em cena o motor de inferência (Reasoner, como o Drools ou Pellet). 
É nesta etapa que o modelo semântico desempenha o seu papel arquitetural: **ele atua como o repositório formal de regras lógicas**. 
Através das regras **SWRL** pré-definidas na ontologia, o Reasoner cruza as instâncias sintáticas e deduz relações lógicas independentes. Por exemplo, ao identificar um indivíduo do tipo `IfNode` que avalia uma condição imutável, o motor infere autonomamente a propriedade `demonstratesMisconception`.

### 4. Consultas SPARQL (Tratamento de Omissões)
Para cenários que dependem da identificação de "ausência" de estruturas algorítmicas (exemplo: um laço *while* no qual o aluno esqueceu de incluir a atualização da variável, gerando um Loop Infinito), a limitação da Hipótese do Mundo Aberto (OWA) da sintaxe SWRL impede a dedução direta. 
Nestas situações, a infraestrutura contorna a limitação consultando a ontologia por meio de **SPARQL**. O script externo realiza consultas estruturadas para encontrar anomalias por omissão (*Negation As Failure*), operando de forma complementar à ontologia.

### 5. Retorno Pedagógico (Feedback no Moodle)
Após a inferência das regras SWRL e as consultas SPARQL, o *Parser* consolida a lista de erros conceituais (*misconceptions*) devidamente comprovados pela estrutura da ontologia. O sistema backend então traduz essas ocorrências em mensagens de *feedback* pedagógico, devolvendo-as ao Moodle/iAssign para exibição visual ao aluno.

---

## Considerações sobre a Arquitetura e Manutenibilidade

O principal benefício estrutural desta arquitetura é a **Separação de Responsabilidades (Separation of Concerns)**. 

Sem o uso de um Grafo de Conhecimento, toda a lógica de diagnóstico pedagógico precisaria ser codificada de forma imperativa (através de extensas cadeias de condicionais em código-fonte) diretamente no script do Parser, criando um acoplamento indesejado e dificultando a manutenção em longo prazo.

Ao centralizar as definições de domínio na Ontologia ASTBITS (o "Bloco Verde"), o ecossistema garante que a abstração teórica sobre "o que constitui um erro conceitual de programação" seja operada de forma declarativa e independente da infraestrutura de transporte de dados. O Parser foca unicamente na orquestração dos dados, enquanto a Ontologia encapsula o modelo pedagógico e estrutural de avaliação.
