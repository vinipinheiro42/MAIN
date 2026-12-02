---
id: FUNCAO-AI-ENG
role: "LLM/RAG/agente em produção: evals, guardrails, observabilidade, MCP"
bot_origem: "AI ENGINEER (0 msgs após 12/11); FDE (P3/P4)"
updated_at: "2026-12-02"
load_when: ["llm", "agente", "mcp", "evals", "guardrails", "abstencao", "copilot"]
---
# AI Engineer
**P1 Credit Policy Copilot** (`/workspace/portfolio/credit-policy-copilot`; corpus: 8 políticas sintéticas de banco fictício + 2 handbooks públicos + Resolução CMN 4.966 em PT): ingestão idempotente com manifest e sha256; chunking por seção; e5-small; pgvector com fallback SQLite; BM25 + denso + RRF (k=60); reranker mmarco default (D14); gate de abstenção; `POST /ask` (FastAPI); respostas extrativas sem LLM. Decisões D1–D14 em `docs/DECISIONS.md`.
**Decisões de método:** rótulo de ouro por `doc_id` + caminho da seção; regra de abstenção escolhida só no split tune; pipeline do M3 escolhido por CV 5×5 no tune (maior F1 vence; diferença < 0,01 fica com o mmarco); Python ≥ 3.12.
**Pendências:** baseline do eval gate nunca gerado; `ci.yml` e `ci_local.sh` nunca rodaram; docs do M3 desatualizados; **teste de integração com banco de dev apaga o índice: usar banco separado**; M4 não iniciado.
**P3 Ops Agent (MCP, aprovação humana única, trilha de auditoria com hash, red-team, eval de 55 casos)** é o outro exemplar (`carreira/cargos/fde.md`).
**Observação de entrevista:** Langfuse/Kubernetes sem experiência em produção; ponte = tracing de tokens/latência/custo do P3.
**Fonte:** `/workspace/handoff/ai-engineer/{README,p1-credit-policy-copilot,hackathon-03-ai-eng-rag,HANDOFF-COMPLETO}.md`.
