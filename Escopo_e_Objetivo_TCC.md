# Escopo e Objetivo do TCC (A Estrela-Guia Anti-TDAH)

> *"Socorro, o TCC tá ficando gigante e eu quero programar tudo!"*
> Calma. Respire. Este documento é o seu freio de mão. Sempre que bater a vontade de abraçar o mundo, programar o Moodle inteiro ou fazer o trabalho do resto da equipe, volte aqui e leia isso.

---

## 1. O Grande Objetivo (O que eu *realmente* entrego no final?)

O seu único trabalho neste TCC é **projetar, modelar e validar o "Cérebro" da operação (O Grafo de Conhecimento / Ontologia ASTBITS)**. Você vai cruzar a teoria de ensino de programação com a sintaxe crua que os alunos desenham.

**O Produto Final:**
1. O arquivo **`.owl`** validado e consistente (sem explodir o motor de inferência).
2. A **Monografia** contando a história técnica de como você usou Engenharia de Ontologias para criar isso.

Acabou. Nada a mais.

---

## 2. O Seu Papel no Metamodelo (O Famoso Bloco Verde)

O projeto inteiro é uma engrenagem enorme (tem parser, tem iVProg, tem servidor Moodle). Mas adivinha? **Você só cuida do Bloco Verde (O Grafo de Conhecimento)**.

Você é o legislador do sistema. Você não processa os dados ativamente, você só cria as **regras lógicas matemáticas** de como os dados devem ser interpretados.

### 2.1. O que **ESTÁ** no seu escopo (Foca aqui!):
1. **Modelagem Taxonômica:** Criar o universo de classes no Protégé (ex: `KnowledgeComponent`, `ASTNode`, `IfNode`, `Misconception`).
2. **Mapeamento Sintático:** Dizer exatamente qual pedaço de código gerado no iVProg prova que o aluno aprendeu algo (a famosa propriedade `isEvidencedBy`).
3. **Regras de Diagnóstico (Inferência):** Criar as armadilhas lógicas. Exemplo: *Definir via SWRL que se existe um `While` sem uma atualização de variável dentro, o aluno criou um "Loop Infinito".*
4. **Validação do Modelo:** Apertar o botão do *Reasoner* (HermiT/Drools) e provar que a sua lógica é imbatível e não tem furos.

### 2.2. O que **NÃO ESTÁ** no seu escopo (Não é problema seu!):
1. **O Parser de Extração (O trabalho do Rubio):** Você não vai escrever o script em Python/JS que lê o JSON e converte em instâncias OWL. Você define a forma do molde; o Rubio que se encarregue de despejar o gesso dentro.
2. **O Frontend do Moodle:** Desenhar a interface bonitinha com balão de feedback para o aluno? Não é com você.
3. **O iVProg:** O ambiente de blocos visuais já existe. Você apenas analisa a estrutura estática que sai dele.
4. **O Compilador (Certo vs. Errado):** Você não quer saber se o código executou e calculou a média certa. O seu negócio é a **Análise Estrutural**. Você avalia *como* ele pensou, não se a saída no terminal deu erro.

---

## 3. Resumo da Ópera

*"O seu papel não é construir a esteira da fábrica que processa as tarefas. O seu papel é escrever o **Livro de Feitiços Inteligente** (A Ontologia ASTBITS) que a esteira vai consultar magicamente quando precisar saber qual erro conceitual bizarro o aluno acabou de cometer."*
