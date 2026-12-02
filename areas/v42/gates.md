---
id: V42-GATES
role: "Fases da V42 Store e travas (resumo; fonte pointers/04 + state/gates.json)"
updated_at: "2026-12-02"
load_when: ["gate", "fase", "travado", "desbloqueio", "caixa"]
---
# Gates da V42 Store
| Fase | Quando | O que pode |
|---|---|---|
| Dormente | antes do Gate 1 (dias 1–30) | só observação; **não abrir operação paralela** enquanto GATE-0 e GATE-1 não fecharem |
| A: Zero-CAPEX | dias 31–60 | especificar e rodar `PUB-BIZ-PROJ-01-retail-trend-radar` (scripts locais: tendências EUA/China → Brasil, margem, concorrência) + testar **1** canal sem estoque (TikTok Shop Creator/Afiliado ou ML Afiliado) |
| B: 1 marketplace próprio | após Gate 2 com caixa positivo | validar 3–5 SKUs com fornecedor local/drop antes de importar; automatizar atendimento |
| C: multicanal | após Gate 3 | replicar SKUs de curva A; tráfego pago só com ROAS comprovado |
| D: galpão (roupas + impressão 3D) | **bloqueado até Gate 4** | caixa ≥ 6 meses de OPEX + 3 linhas com demanda e margem provadas |
Estado em 23/11/2026 (`state/gates.json`): GATE-0 IN_PROGRESS 50%; GATE-1..4 LOCKED. **Reler o arquivo vivo antes de afirmar qualquer estado.**
Caixa inicial = R$ 0; nenhum gasto sem sim do Vini.
