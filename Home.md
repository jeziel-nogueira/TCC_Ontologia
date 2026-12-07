# TCC: Engenharia da Ontologia ASTBITS (v1.0)

Dashboard de navegação do vault Obsidian. Para a apresentação completa do projeto no GitHub, consulte o **[README.md](README.md)**.

---

## Documentos Principais
* **[Monografia Oficial](Monografia.md):** Texto integral ilustrado (Resumo, Abstract, Lista de Abreviaturas e Siglas, Capítulos 1 a 6 com Figuras 4.1–5.3, Referências ABNT e Glossário).
* **[Pôster Oficial (`Banner_TCC_ASTBITS_90x120_Grafica.pdf`)](Banner_TCC_ASTBITS_90x120_Grafica.pdf):** Banner 90 × 120 cm pronto para impressão no padrão institucional da Católica SC (fonte editável em [`Banner_TCC_ASTBITS_90x120_v3_CatolicaSC.pptx`](Banner_TCC_ASTBITS_90x120_v3_CatolicaSC.pptx)).

---

## Apêndices Técnicos e Especificação
* **[Especificação Formal ASTBITS v1 (PDF)](02_Metodologia_e_Modelagem/ASTBITS_v1_Especificacao_Ontologia_Grafo_Conhecimento.pdf):** Documento de referência arquitetural e escopo.
* **[Apêndice A — Dicionário Operacional dos 22 KCs](02_Metodologia_e_Modelagem/Dicionario_KCs.md):** Definições operacionais, evidências positivas, mapeamento iVProg, relações v0.4 e limitações da AST.
* **[Apêndice B — Validação e Consultas (CQ01–CQ06)](02_Metodologia_e_Modelagem/Validacao_e_Consultas_CQs.md):** Métricas do Protégé 5.6.9 / HermiT 1.4.3.456 (543 ms), auditoria estrutural e consultas DL Query / SPARQL.
* **[Esquema AST do iVProg](02_Metodologia_e_Modelagem/ivprog_ast_schema.md):** Serialização JSON real das submissões no iVProg/iAssign.

---

## Ontologias OWL e Figuras
* **[Ontologia ASTBITS v1.0 (Artefato Oficial)](04_Imagens_e_Anexos/ASTBITS_KG_v1_0.owl):** 455 axiomas assertados (495 com inferências), 18 classes, 15 *object properties*, 6 *data properties*, 44 indivíduos.
* **[Base Semântica v0.4 (Original Revisado)](04_Imagens_e_Anexos/ASTBITS_KG_v0_4_revisado.owl):** Núcleo original congelado da Camada 1 (22 KCs, 7 áreas e 48 arestas).
* **[Figuras Oficiais](04_Imagens_e_Anexos/figuras/):** `fig_4_1_arquitetura_camadas.png`, `fig_4_2_grafo_kcs.png`, `fig_5_1_metricas_hermit.png`, `fig_5_2_inferencias_kc_rec_01.png`, `fig_5_3_dl_query_cq01.png`.

---

> **Nota:** PDFs de artigos de terceiros permanecem mantidos apenas localmente em `01_Fundamentacao_Teorica/Artigos/` (ignorados no `.gitignore`), e artefatos de iterações anteriores permanecem preservados no histórico do Git (`commit 1f05f60`).
