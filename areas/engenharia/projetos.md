---
id: ENG-PROJETOS
role: "Índice dos projetos de portfólio e B2B com estado e próximo marco (02/12/2026)"
updated_at: "2026-12-02"
load_when: ["projeto", "estado", "milestone", "proximo"]
---
# Projetos
Estados vêm dos handoffs de 10/11 (e m3 de 02/12). **Não reverificado hoje**: antes de agir, rodar `git log` e `make check` no projeto.

| Projeto | Local | Estado | Próximo marco | Publicação |
|---|---|---|---|---|
| P3 Ops Agent with MCP | `/workspace/portfolio/ops-agent-mcp` | M1–M5 prontos; HEAD `19ba2e4` | manter; não alterar a partir de outros projetos | **público** (github.com/vinipinheiro42/ops-agent-mcp) |
| P2 Messy Client → Decisioning | `/workspace/portfolio/messy-client-decisioning` | M1–M4 prontos (bronze/silver 13 models+73 testes; gold 15 models+68 testes; 29 pytest) | M5: PoV, README final, runbook (`docs/runbook.md` não existe); commitar ou não `review/fdds-review.md` e PoV rascunho (decisão do Vini) | local, sem remote |
| P1 Credit Policy Copilot | `/workspace/portfolio/credit-policy-copilot` | M1, M2 ok; M3 parcial (golden set 197 itens; 104 testes) | baseline do eval gate (`scripts/eval_gate.py --update-baseline`), atualizar `EVALS.md`/`DECISIONS.md`, M4 (Terraform/Cloud Run, README EN, vídeo 3 min) | local; commit `406e472`; trocar autor antes de push |
| P4 Agent POC-to-Prod | `/workspace/portfolio/agent-poc-to-prod` | M1 feito; M2 parcial/pausado; branch `wip/m2-agent` não passa nos checks | merge da WIP só com checks verdes | local, **nunca push** |
| RAG fintech (corpus Nambuê, sintético) | `/workspace/rag-fintech` | gerador determinístico (seed 42), eval, `nambue_rag/` (ingest, chunking, abstenção, API) | **bloqueado: chave Gemini** | destinado a repo público de portfólio; remote não verificado |
| Automação B2B (régua de cobrança) | `/workspace/automacao-b2b-template` | template + demo sintética | demo de 3 min pedida em 17/11 | não publicado |
| Diagnóstico "Agente, script ou não automatizar?" | `/workspace/estrategista/diagnostico` | 4 commits locais; `fdbd3e0` | **aguarda PASS do QA**; só depois decidir Pages | sem publicar |
| CRM/ERP fictício (cliente) | ver `/workspace/portfolio/` | parou na 2ª etapa, testes falhando (21/11) | — | — |
| os-factory | `/workspace/os-factory/escopo-detalhado.md` | escopo de continuidade escrito em 02/12 | decisão do Vini | — |

Regras comuns: dados sintéticos; nenhum dado/nome de empregador; domínios `.example`; ruff + mypy `--strict` + pytest; rótulo "portfólio" sempre; push só com sim.
