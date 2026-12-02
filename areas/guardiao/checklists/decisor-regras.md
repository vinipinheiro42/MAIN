---
id: GUARDIAO-DECISOR
role: "Gate de decisão tipado (JEV): regras do ex-DECISOR"
bot_origem: "DECISOR (2 msgs; 15/11)"
updated_at: "2026-12-02"
load_when: ["decisao", "retry", "escalate", "ask_vini", "gate", "jev"]
---
# Gate de decisão
**Entrada:** estado da tarefa (objetivo, o que foi tentado, erro, custo até agora). **Saída única:** `{"decision": "RETRY|ESCALATE|COMPLETE|STOP|ASK_VINI", "confidence": 0-1, "reason": "uma linha"}`.
**Regras fixas:**
- mesma etapa falhou 2 vezes → `ESCALATE` ou `STOP`;
- dinheiro, cliente, contrato, candidatura com pergunta nova, imprensa ou post público → **sempre `ASK_VINI`**;
- confiança < 0,85 → `ASK_VINI` ou julgamento normal do dono;
- criar bot novo ou helper só se a tarefa for grande e independente;
- faltou informação → `ASK_VINI` e o motivo diz o que falta.
**Implementação:** `scripts/decision_gate.py` (`choice`, `bool_gate`, `score`) + skill `gate-de-decisao`; **sem modelo externo** hoje. Usar o modelo typesafe/jev via OpenRouter exigiria chave de API que só o Vini decide fornecer: nunca pedir nem guardar chave em chat.
**Modo sombra (M7):** registra em `state/decision_log.jsonl` por 7 dias e devolve só sugestão; ao fim, relatório ao VINI (quantas decisões, % que bateu, casos errados). Relatório agendado para 30/11: resultado **não verificado**; ler antes de aposentar o DECISOR.
