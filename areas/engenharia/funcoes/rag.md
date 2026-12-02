---
id: FUNCAO-RAG
role: "RAG corporativo: portfólio (dados sintéticos) e serviço B2B"
bot_origem: "RAG CORPORATIVO (15 msgs; nada após 20/11)"
updated_at: "2026-12-02"
load_when: ["rag", "retrieval", "corpus", "chunking", "rerank", "citacao"]
---
# RAG
**Primeiro perguntar:** uma função determinística ou busca simples resolve? RAG só quando precisão em texto não estruturado importa (tabelas aninhadas, documentos financeiros, ligações entre páginas).
**Pipeline:** ingestão e chunking → busca híbrida (BM25 + vetorial) → reranking → resposta com citação da fonte → avaliação (precisão, recall de contexto, alucinação).
**Stack preferida:** Python, FastAPI, GCP ou Azure; LangGraph só se houver fluxo agêntico.
**Estado:** `/workspace/rag-fintech/` com corpus sintético da fintech fictícia Nambuê (seed 42, sem LLM no gerador), `eval/questions*.jsonl`, `nambue_rag/` (ingest, chunking, abstenção, métricas, paráfrases, API), testes.
**BLOQUEIO ABERTO: aguarda chave de API do Gemini** (Vini decide fornecer; **nunca** pedir ou guardar chave em chat/arquivo versionado; usar variável de ambiente local).
**Regras:** repos públicos só com dados sintéticos, sem segredo, sem nomes de empregadores; nunca citar cliente/empregador; toda entrega com evidência (testes, métricas) para o Guardião e vira post/hackathon de estudo. Hackathon: `/workspace/hackathons/03-ai-eng-rag/`.
**Sobreposição:** `funcoes/ai-engineer.md` (P1) usa a mesma ideia; reaproveitar eval harness.
