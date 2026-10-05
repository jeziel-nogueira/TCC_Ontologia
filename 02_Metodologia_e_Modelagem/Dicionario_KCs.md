#  Dicionário de Componentes de Conhecimento (KCs) - ASTBITS

Este documento detalha operacionalmente os KCs da ontologia ASTBITS, servindo de ponte entre a teoria (ontologia) e a extração de dados do código (AST). 
*O objetivo aqui é responder de forma rigorosa as perguntas da especificação (Pág. 15) antes de implementar em OWL.*

---

## 1. KC_DE_01: Variável
* **Área:** Dados e Expressões
* **Definição Operacional:** Capacidade de declarar, nomear e referenciar um espaço de memória na execução do programa para armazenar dados.
* **O que caracteriza evidência positiva:** A presença de um identificador (nome) válido utilizado corretamente no código para guardar ou recuperar um valor ao longo do algoritmo.
* **Estruturas AST (Evidência Direta):** Nós estruturais do tipo `VariableDeclaration`, `Identifier` / `Name` (quando usados como referência a um valor armazenado).
* **Pré-requisitos Pedagógicos:** Nenhum (É um conceito atômico/base).
* **Limitações (O que a AST NÃO prova):** A presença de um nome na AST demonstra que o aluno usou o recurso da linguagem, mas não prova que ele compreende o "escopo" daquela variável (se ela é global ou local) ou se o nome escolhido faz sentido semântico para o problema.

---

## 2. KC_DE_03: Expressão
* **Área:** Dados e Expressões
* **Definição Operacional:** Capacidade de combinar valores literais, variáveis e operadores para produzir e retornar um novo valor resultante.
* **O que caracteriza evidência positiva:** A presença de operações matemáticas, lógicas ou relacionais estruturalmente corretas (bem formadas).
* **Estruturas AST (Evidência Direta):** Nós do tipo `BinaryExpression` (ex: `a + b`), `UnaryExpression`, `BooleanExpression`.
* **Pré-requisitos Pedagógicos:** Nenhum pré-requisito forte, mas frequentemente depende de `Tipo de Dado` (KC_DE_02).
* **Limitações (O que a AST NÃO prova):** O simples uso de uma expressão trivial (ex: `1 + 1`) gera o mesmo tipo de nó AST de uma equação complexa necessária para o exercício. Portanto, a AST atesta a sintaxe, mas não avalia o nível de adequação matemática.

---

## 3. KC_CF_03: Condicional
* **Área:** Controle de Fluxo
* **Definição Operacional:** Capacidade de ramificar (desviar) o fluxo de execução do programa com base na avaliação de uma expressão lógica (Verdadeiro/Falso).
* **O que caracteriza evidência positiva:** O encapsulamento correto de um ou mais blocos de código (consequentes) dentro de uma estrutura de decisão dependente de uma guarda lógica.
* **Estruturas AST (Evidência Direta):** Nós do tipo `IfStatement` e `ElseStatement`.
* **Pré-requisitos Pedagógicos:** Exige a compreensão de `Fluxo de controle` (KC_CF_02) e a formulação de uma `Expressão` lógica (KC_DE_03).
* **Limitações (O que a AST NÃO prova):** O aluno pode escrever um bloco `If` perfeitamente estruturado na AST, mas com a lógica da condição invertida (ex: usar `>` no lugar de `<`). A AST aponta a presença da habilidade de criar a estrutura (Evidence), mas comprovar que está correta exige testes de unidade (Student Model).
