---
id: FUNCAO-DS
role: "Ciência de dados: modelo, validação, política de decisão, PoV"
bot_origem: "DATA SCIENTIST (0 msgs após 12/11; função de estudo vive em carreira/cargos/ds.md)"
updated_at: "2026-12-02"
load_when: ["modelo", "validacao", "vazamento", "calibracao", "proof of value", "politica"]
---
# Data Scientist (lado de código)
**No P2:** modelos de PD com calibração, model card, política de crédito por faixa e simulação por taxa de aprovação; Proof of Value (modelo vs política atual `bureau_score`) com rascunho em `docs/proof-of-value.md` (não commitado). Revisão FDDS: `review/fdds-review.md`.
**Cuidados metodológicos (viraram teste):** rótulo observável só quando `disbursed_at + 12 m + 90 d` ≤ snapshot; default = 90+ dias de atraso em 12 m; split e escolha de regra **só no tune**; held-out reportado uma vez por marco.
**O lado entrevista/estudo** (rubrica, roadmap) está em `carreira/cargos/ds.md`.
**Fonte:** `/workspace/handoff/data-scientist/`, `/workspace/handoff/forward-deployed-data-scientist/p2-messy-client-decisioning.md`.
