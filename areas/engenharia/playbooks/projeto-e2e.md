---
id: ENG-PROJETO-E2E
role: "Padrão de projeto PUB-JOURN/PUB-BIZ: spec → build → teste → doc → revisão"
bot_origem: "BOT_DEV, BOT_CARREIRA"
updated_at: "2026-12-02"
load_when: ["e2e", "spec", "portfolio", "projeto novo", "expected_outputs"]
---
# Projeto end-to-end
1. **Spec primeiro:** sem `expected_outputs` claros não escreve código; pede a spec a Carreira/VINI.
2. **Os 7 estágios** (`pointers/01` §1): Papers → Spec/arquitetura (`docs/02_architecture.md`) → E2E → QA/Sec → Deploy (Dockerfile + compose, rollback em 1 comando) → Observabilidade (logs JSON, latência por etapa, erro, tokens/custo, drift) → Melhoria contínua (`docs/03_postmortem.md`).
3. **Determinismo primeiro:** o que for recorrente (cron, SLA, parsing, scraping, compilar .docx, métricas) vira script Python em `scripts/` (0 token).
4. **Padrão de produção:** código em inglês, tipado, modular, pytest, ruff, `.env.example`, nenhum segredo, logs estruturados; commits pequenos em branch isolada.
5. **Limites de contexto:** `python scripts/router.py --bot BOT_DEV "<tarefa>"` + diffs curtos (< 4.000 tokens por sessão local).
6. **Circuit breaker:** máx. 3 ciclos de correção; depois escala em 3 bullets.
7. **Saída:** `git diff --stat` + lição técnica real → Guardião → Marketing.
