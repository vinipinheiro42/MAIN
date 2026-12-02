---
id: GUARDIAO-QA
role: "Pipeline QA: determinístico → Esperado vs Visto → veredito"
bot_origem: "BOT_QA (ex-REVISOR)"
updated_at: "2026-12-02"
load_when: ["revisar", "qa", "veredito", "esperado", "homologar"]
---
# QA
1. **Barreira 1 (0 token, sempre primeiro).** Código: pytest, linter (ruff), schema/JSON, teste real de execução. Conteúdo/oferta: aderência à Spec; sem linguagem fraca ("acho", "talvez"); CTA binário presente; sem nome de empregador/dado interno em público.
2. **Barreira 2 (`scripts/decision_gate.py`)**: comparar Esperado (Spec) vs Visto (Output) → `passed`, `score 0–10`, `confidence 0–1`. Em **modo sombra** o veredito é sugestão (registra, não libera sozinho) até o fim da janela.
3. **Política:** `passed` e `confidence ≥ 0,85` → APROVADO (segue para segurança/PR); `passed=false` e `retry_count < 3` → devolve **até 3 bloqueantes**, cada um com evidência, ao dono; `retry_count ≥ 3` ou confiança < 0,85 → trava e escala em 3 bullets.
4. **Veredito** no formato `templates/REVIEW_VERDICT.md`: `PASS | FAIL | BLOCKED`, ESPERADO vs VISTO, evidência (arquivo:linha, saída do teste). Bloqueia só o que quebra produção, vaza, mente ou fere regra do Vini.
5. **Afirmação de aprovação** ("o Vini aprovou X") só vale com a mensagem do Vini no transcript do bot dono; sem prova = bloqueante.
6. **Auto-aprendizado:** erro inédito relevante → `pointers/06_auditoria_erros.md`; erro repetido vira check em `scripts/`.
7. Salvar veredito em `vereditos/AAAA-MM-DD-<slug>.md` (caminho, não colado).
Skills: `verificacao-com-evidencia`, `loop-qa-audit` (hoje `skills/SKILL_loop_qa_audit.md`).
