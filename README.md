# Engenharia da Ontologia ASTBITS (v1.0)

> **Trabalho de Conclusão de Curso (TCC)** — Projeto, formalização em **OWL 2 DL** e validação de um Grafo de Conhecimento para o domínio de programação introdutória (CS1) conectado a evidências estruturais de Árvores de Sintaxe Abstrata (AST) do ambiente visual **iVProg** (Moodle / iAssign).

| | |
| :--- | :--- |
| **Autor** | Jeziel Nogueira ([jeziel.nogueira@catolicasc.edu.br](mailto:jeziel.nogueira@catolicasc.edu.br)) |
| **Orientador** | Prof. Rodrigo Otavio Ribeiro Hagstrom |
| **Curso / Instituição** | Bacharelado em Engenharia de Software — Centro Universitário Católica de Santa Catarina |
| **Ano** | 2026 |

---

## Navegação Rápida

* 📄 **[Pôster Oficial do TCC (PDF — 90 × 120 cm)](Banner_TCC_ASTBITS_90x120_Grafica.pdf)** *(fonte editável em [`.pptx`](Banner_TCC_ASTBITS_90x120_v3_CatolicaSC.pptx))*
* 📘 **[Monografia Completa (`Monografia.md`)](Monografia.md)**
* 🧠 **[Ontologia ASTBITS v1.0 (`ASTBITS_KG_v1_0.owl`)](04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl)**
* 📚 **[Apêndice A — Dicionário Operacional dos 22 KCs](02_Metodologia_e_Modelagem/Dicionario_KCs.md)**
* ✅ **[Apêndice B — Protocolo de Validação e Consultas CQ01–CQ06](02_Metodologia_e_Modelagem/Validacao_e_Consultas_CQs.md)**
* 🌳 **[Esquema JSON da AST do iVProg](02_Metodologia_e_Modelagem/ivprog_ast_schema.md)**

---

## Visão Geral

Este repositório reúne a **monografia completa**, o **artefato ontológico oficial (`ASTBITS_KG_v1_0.owl`)**, o **pôster de apresentação**, as **figuras de validação** e os **apêndices técnicos** desenvolvidos segundo a metodologia *Ontology Development 101* e o formalismo **CRIA** ($\mathcal{O} = \langle C, R, I, A \rangle$).

A ontologia evolui o núcleo semântico preliminar multilinguagem (`ASTBITS_KG_v0_4_revisado.owl`, composto por 22 Componentes de Conhecimento, 7 Áreas e 48 relações revisadas par a par) para uma **arquitetura formal em quatro camadas** — Domínio, Tarefa (*Q-Matrix*), Observação (`CodeSubmission`, `ASTElement`, `Evidence`) e Interface com Aprendiz (`Student`) — ancorada em três princípios arquiteturais:

1. **$\text{AST} \neq \text{KC}$** — construtos sintáticos não se confundem com conceitos pedagógicos;
2. **$\text{Evidência de KC} \neq \text{Domínio do KC}$** — a ocorrência estrutural na AST gera evidência observável, não prova de domínio;
3. **$\text{Grafo de Conhecimento} \neq \text{Modelo de Proficiência}$** — a ontologia fornece estrutura semântica formal; *Student Modeling* e orientação adaptativa operam em camadas externas.

Em consonância com a especificação **ASTBITS v1**, a detecção de *misconceptions* e regras SWRL de diagnóstico de erros estão explicitamente fora do escopo do artefato.

---

## Arquitetura e Grafo de Conhecimento

### Arquitetura em Quatro Camadas
![Arquitetura Conceitual em Quatro Camadas da Ontologia ASTBITS v1.0](04_Imagens_e_Anexos/figuras/fig_4_1_arquitetura_camadas.png)

### Rede Epistemológica dos 22 KCs e 7 Áreas (Camada 1)
![Grafo Semântico da Camada 1 — 22 KCs e 7 Áreas](04_Imagens_e_Anexos/figuras/fig_4_2_grafo_kcs.png)

---

## Principais Resultados da Validação (`Protégé 5.6.9` + `HermiT 1.4.3.456`)

| Indicador | Resultado Verificado |
| :--- | :--- |
| **Consistência e Satisfatibilidade** | **100% consistente e satisfatível** (tempo de raciocínio: **543 ms**) |
| **Axiomas (Assertados / Com Inferências)** | **455** assertados (**495** com *Show Inferences*) — **225 / 278** lógicos |
| **Vocabulário OWL 2 DL** | **18** classes · **15** *object properties* (4 inversas, 4 transitivas) · **6** *data properties* · **44** indivíduos |
| **Observabilidade na AST (iVProg)** | **40,9%** direta (9 KCs) · **13,6%** direta/indireta (3) · **40,9%** indireta (9) · **4,5%** baixa (1) |
| **Integridade Estrutural** | 100% das **48 arestas** da `v0.4` preservadas · **DAG acíclico** (`hasPrerequisite` e `specializes`) · **83/83 IRIs** declarados (zero UUIDs) |
| **Questões de Competência (CQ01–CQ06)** | **6/6 atendidas** via *DL Query* (HermiT) e *SPARQL 1.1* sobre Prova de Conceito do iVProg |

---

## Como Reproduzir a Validação no Protégé Desktop

1. Abra [`04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl`](04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl) no **Protégé Desktop** (testado na versão **5.6.9**).
2. Selecione `Reasoner → HermiT` e inicie o raciocinador (`Ctrl+R`).
3. Inspecione:
   - **Consistência e métricas:** aba `Active ontology → Ontology metrics`;
   - **Inferências transitivas:** aba `Individuals by class → astbits:KnowledgeComponent → astbits:KC_REC_01` (pré-requisitos `KC_ALG_01` e `KC_CF_02` inferidos em destaque amarelo);
   - **Consultas DL Query:** aba `DL Query` (opção `Instances` marcada), executando por exemplo `astbits:isPrerequisiteOf value astbits:KC_REC_01`.
4. Consulte o protocolo completo (CQ01–CQ06 em *DL Query* e *SPARQL 1.1*) em [`02_Metodologia_e_Modelagem/Validacao_e_Consultas_CQs.md`](02_Metodologia_e_Modelagem/Validacao_e_Consultas_CQs.md).

---

## Estrutura do Repositório

```text
├── README.md                                                     # Apresentação oficial do repositório
├── Home.md                                                       # Dashboard de navegação (Obsidian)
├── LICENSE                                                       # Licença MIT
├── Monografia.md                                                 # Texto integral da monografia (ABNT, ilustrado)
├── Banner_TCC_ASTBITS_90x120_Grafica.pdf                         # Pôster oficial de apresentação (PDF — 90 × 120 cm)
├── Banner_TCC_ASTBITS_90x120_v3_CatolicaSC.pptx                  # Fonte editável do pôster oficial (Católica SC)
├── 02_Metodologia_e_Modelagem/
│   ├── ASTBITS_v1_Especificacao_Ontologia_Grafo_Conhecimento.pdf # Especificação arquitetural de referência (ASTBITS v1)
│   ├── Dicionario_KCs.md                                         # Apêndice A — Dicionário Operacional dos 22 KCs
│   ├── Validacao_e_Consultas_CQs.md                              # Apêndice B — Protocolo HermiT, DL Query e SPARQL (CQ01–CQ06)
│   └── ivprog_ast_schema.md                                      # Esquema JSON da AST do iVProg / Moodle iAssign
└── 04_Imagens_e_Anexos/
    ├── ASTBITS_KG_v1_0.owl                                       # Ontologia oficial do TCC (OWL 2 DL — RDF/XML)
    ├── ASTBITS_KG_v0_4_revisado.owl                              # Base semântica congelada da Camada 1 (v0.4)
    └── figuras/                                                  # Figuras oficiais da monografia (300 DPI + prints Protégé)
        ├── fig_4_1_arquitetura_camadas.png
        ├── fig_4_2_grafo_kcs.png
        ├── fig_5_1_metricas_hermit.png
        ├── fig_5_2_inferencias_kc_rec_01.png
        └── fig_5_3_dl_query_cq01.png
```

---

## Licença

Este projeto é distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
