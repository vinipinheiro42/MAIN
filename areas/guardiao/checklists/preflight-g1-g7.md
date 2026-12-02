---
id: GUARDIAO-PREFLIGHT
role: "Pre-flight binário e fail-closed antes de ação externa"
updated_at: "2026-12-02"
load_when: ["preflight", "pre-flight", "publicar", "enviar", "candidatura", "formulario"]
---
# Pre-flight G1–G7
Rodar `python scripts/preflight.py` **no momento da ação**. Binário; erro ou timeout = NÃO. Rejeições ficam em `state/preflight_log.jsonl`.
| Gate | Pergunta |
|---|---|
| G1 | Aprovação do Vini ao texto exato no chat certo (do bot dono do canal)? |
| G2 | Destino e conta ativa conferidos (um perfil de navegador por conta)? |
| G3 | Sem termos confidenciais (lista local)? |
| G4 | Sem CPF, senha, token ou cartão? |
| G5 | Números checados na fonte? |
| G6 | Salário, proposta ou relocation só com sim explícito? |
| G7 | Fail-closed: qualquer dúvida/erro = não envia |
Texto mudou depois do sim → novo sim. Se algo falhar (login cai, mídia recusada, novo "espere"), não publica e pergunta.
Skill/checklist: `skills/SKILL_preflight_externo.md`, `templates/PREFLIGHT.md`.
