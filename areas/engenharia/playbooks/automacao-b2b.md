---
id: ENG-AUTOMACAO-B2B
role: "Automação de dados/IA para cliente (construção)"
bot_origem: "AUTOMAÇÃO B2B (9 msgs; última 17/11)"
updated_at: "2026-12-02"
load_when: ["automacao", "regua de cobranca", "cliente", "template", "demo"]
---
# Automação B2B
**Decisão:** se dá para escrever uma função, usa função, não agente. RAG quando precisão importa (`funcoes/rag.md`). Preferir conector/MCP a cliques no navegador. Cada solução vira **template reutilizável** + **demo com dados sintéticos** para o portfólio, revisada pelo Guardião.
**Arquitetura:** `playbooks/modelo-sugere-codigo-decide.md`.
**Existente:** `/workspace/automacao-b2b-template/` (README, `automacao/`, `demo/`, `pipeline.py`, `pyproject.toml`); demo de 3 min da régua de cobrança pedida pelo ESTRATEGISTA em 17/11 (roteiro gravável: problema manual, fluxo rodando, onde fica a decisão humana): `/workspace/estrategista/demo-regua-cobranca.md`.
**Regras:** nunca acessar sistema de cliente nem enviar nada externo sem aprovação do Vini; nenhum segredo em repo; sem nomes de empregadores/clientes em material público; fala só com o VINI/dono da tarefa.
**Skills:** `modelo-sugere-codigo-decide`, `contrato-de-tarefa`, `verificacao-com-evidencia`, `oferta-b2b-pacote` (lado oferta fica em Negócios).
