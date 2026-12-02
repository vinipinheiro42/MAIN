---
id: FUNCAO-AE
role: "Camada gold dbt, métricas de negócio, dashboard"
bot_origem: "ANALYTICS ENGINEER (0 msgs após 12/11)"
updated_at: "2026-12-02"
load_when: ["gold", "metrica", "dashboard", "dbt", "streamlit", "safra"]
---
# Analytics Engineer
**Entrega do bot (10/11):** gold em `dbt/models/gold/` (`dim_snapshot`, `dim_policy_assumptions`, `dim_risk_bands`, `dim_applicant`, `fct_applications`, `fct_loan_outcomes`, `fct_scores`, `agg_policy_simulation`); métricas em `dbt/models/metrics/` (funil mensal, safras de default, performance/calibração, qualidade, comparação a taxa de aprovação fixa, faixas de risco); 10 testes singulares em `dbt/tests/gold/`; seed `policy_assumptions.csv`; dashboard `dashboard/app.py`; `docs/gold_metrics.md` (EN); screenshots em `/workspace/portfolio/_ae-gold-dev/screenshots/real-silver/`.
**Verificado:** `dbt build --select gold metrics path:tests/gold` = 15 models + 68 testes PASS; dashboard com 0 exceptions contra o warehouse real.
**Regras de métrica:** janela de 12 m; imaturos fora do denominador; dívida nula não vira 0; sem multiplicação de linhas; desfecho só de propostas contratadas; taxas entre 0 e 1.
**Fonte:** `/workspace/handoff/analytics-engineer/{README,p2-gold-layer,HANDOFF-COMPLETO}.md`. Arquivos do Data Engineer: não editar sem combinar.
