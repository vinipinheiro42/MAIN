---
id: FUNCAO-DE
role: "Engenharia de dados: gerador sintético, bronze/silver dbt, qualidade, modelo e API"
bot_origem: "DATA ENGINEER (61 msgs, tudo ≤ 10/11)"
updated_at: "2026-12-02"
load_when: ["dbt", "bronze", "silver", "qualidade", "pipeline", "duckdb", "mlflow"]
---
# Data Engineer
**Entrega do bot:** Projeto 2 (cliente fictício de crédito): `scripts/generate_data.py` (seed 42), `load_bronze.py`, `quality_report.py`, `monitor_drift.py`; dbt-duckdb medallion; LightGBM/XGBoost com calibração isotônica + SHAP + MLflow local; FastAPI + Pydantic v2; Dockerfile; ruff + pytest. Lotes sujos em `data/raw/batch_00{1,2,3}/` (o `batch_002` tem `;`, ISO-8859-1 e coluna renomeada) + `_injected_issues.csv`.
**Verificado em 10/11:** `make dbt` (13 models + 73 testes PASS), `make check` (ruff ok, 29 pytest PASS).
**Padrões:** defeitos injetados catalogados; testes por camada; resultados sempre rotulados "dados sintéticos"; arquivos de outro papel (AE) não se editam sem combinar.
**Não iniciado:** M5 (PoV, README final, runbook).
**Fontes:** `/workspace/handoff/data-engineer/{README,HANDOFF-COMPLETO,p2-messy-client-decisioning,prompt-continuacao}.md`.
**Alvo de vaga/B2B:** dbt, governança, Airflow, Terraform, Databricks/Azure (`carreira/cargos/de.md`).
