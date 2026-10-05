# Estrutura e Serialização da AST do iVProg no iAssign

Este documento descreve detalhadamente como o sistema iVProg (HTML5) constrói, estrutura e persiste a Árvore de Sintaxe Abstrata (AST) do código visual criado pelos estudantes, bem como sua integração com o módulo iAssign do Moodle.

## 1. Caminho dos Arquivos Críticos

*   **Construção e Serialização da AST**:
    *   **Arquivo Local**: `js/controllers.js`
    *   **Detalhes**: A estrutura completa do código do estudante reside no objeto global angular `$scope.program`. O método `$rootScope.getSource()` e a função de salvamento convertem esta AST usando `JSON.stringify($scope.program)`. Os nós específicos e comandos são adicionados à árvore através do método `$scope.add` neste mesmo arquivo.
*   **Rotas de Envio (Payload)**:
    *   O envio das submissões dos iLM (Interactive Learning Modules) para o Moodle ocorre via requisição HTTP POST. Os parâmetros (especialmente o campo `answer`) são recebidos e tratados pelo backend em PHP do plugin Moodle iAssign (arquivos `mod/iassign/locallib.php` ou manipulação de salvamento em `mod/iassign/ilm_manager.php`).

## 2. Local de Armazenamento no Banco de Dados (Moodle / MariaDB)

A persistência da string JSON (payload serializado do iVProg) ocorre na base de dados do ecossistema do iAssign:
*   **Tabela**: `mdl_iassign_submission` (prefixo `mdl_` padrão do Moodle).
*   **Coluna**: `answer` (tipo `TEXT`, length `big`).
*   **Contexto**: A coluna armazena o *payload* JSON exato retornado pelo iVProg através da chamada global, representando a submissão final do estudante e permitindo reavaliação, avaliação automática ou exibição posterior.

## 3. Amostra do JSON / Schema Real

Exemplo base de uma árvore sintática serializada a partir do objeto principal:

```json
{
  "programName": "firstProgram",
  "functions": [
    {
      "isMain": true,
      "name": "Principal",
      "type": "main",
      "vars": {
        "var0": { "id": "var0", "name": "nota", "type": "float", "initialValue": 0.0 }
      },
      "params": [],
      "nodes": [
        {
          "id": "read_1",
          "type": "read",
          "message": "Por favor digite um valor:",
          "variable": "var0"
        },
        {
          "id": "if_2",
          "type": "if",
          "exp": [
            { "t": "var", "v": "var0" },
            { "t": "opB", "v": ">" },
            { "t": "val", "v": 7 }
          ],
          "nodes1": [ 
             { "id": "write_3", "type": "write", "variable": "var0" } 
          ],
          "nodes2": []
        }
      ]
    }
  ]
}
```

> **Impacto na Ontologia (Escopo de Variáveis):** Para identificar se o aluno declarou uma variável (`KC_DE_01`), a ontologia não busca um nó solto de declaração no fluxo, mas sim no dicionário `vars`. O restante do código não usa o nome da variável ("nota"), mas faz referência ao seu `id` interno ("var0").

## 4. Tabela / Dicionário de Nós da AST

Relação das propriedades principais que compõem o esquema JSON gerado para cada tipo de bloco no código do `controllers.js`.

| Bloco Visual / Conceito | Chave no JSON (`type`) | Propriedades Principais (*Schema do Nó*) |
| :--- | :--- | :--- |
| **Programa Base / Raiz** | *(Não se aplica, raiz)* | `programName` (string), `functions` (array de nós de função). |
| **Função / Escopo** | *(Objeto em functions)* | `isMain` (booleano), `name` (string), `type` (retorno: `main`, `int`, `float`, `void`), `vars` (Dicionário de Variáveis), `nodes` (Array de comandos internos). |
| **Variável (Declaração)**| *(Objeto em vars)* | `id` (ex: `var0`), `name` (string visível), `type` (`int`, `float`, `string`, `boolean`), `initialValue`. |
| **Entrada (Ler)** | `read` | `variable` (id da variável de destino), `message` (texto de prompt). |
| **Saída (Escrever)** | `write` | `variable` (id da variável a ser impressa/escrita). |
| **Atribuição** | `attr` | `variable` (id da variável destino), `exp` (Array representando a expressão matemática/lógica a ser avaliada). |
| **Condicional (Se/Senão)**| `if` | `exp` (Array da condição avaliada), `nodes1` (Bloco de comandos "Se Verdadeiro"), `nodes2` (Bloco de comandos "Senão Falso"). |
| **Laço Condicional (While)**| `while` | `exp` (Array da condição de parada), `nodes` (Bloco de comandos dentro do loop). |
| **Laço Finito (For)** | `for` | `forType` (1=Simples, 2=+-Variável, 3=Completo), `initial`, `initialType` (`val` ou `var`), `limit`, `limitType`, `step`, `stepType`, `using` (id da variável contadora iterada), `nodes` (Array de comandos internos). |

### 4.1 Estrutura Interna de Expressões (`exp`)

As expressões matemáticas ou lógicas formam sub-árvores aninhadas através de arrays. A chave `t` denota o "tipo" do nó de expressão e `v` contém o "valor":

*   `t: "val"` -> Valor constante/literal (Ex: `10`, `"texto"`).
*   `t: "var"` -> Referência ao ID de uma variável existente (Ex: `var0`).
*   `t: "op"` -> Operador matemático/aritmético (Ex: `+`, `-`, `*`, `/`).
*   `t: "opB"` -> Operador lógico/relacional (Ex: `>`, `<`, `==`, `!=`, `&&`, `||`).
*   `t: "exp"` / `"expB"` -> Representa uma sub-expressão agrupada entre parênteses. O atributo `v` conterá um novo array com os nós da expressão interna.

> **Impacto na Ontologia (Avaliação Lógica):** Avaliar KCs abstratos como Expressão Lógica exigirá a criação de regras (axiomas) que consigam iterar dentro deste array `exp` e identificar a presença de objetos com `t: "op"` ou `t: "opB"`.
