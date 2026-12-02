---
id: CANAL-LINKEDIN
role: "Regras do canal LinkedIn (pessoal do Vini + B2B)"
bot_origem: "BOT_COPY (ex-LINKEDIN)"
updated_at: "2026-12-02"
load_when: ["linkedin", "inmail", "post linkedin", "salesnav"]
---
# LinkedIn
- **Formato:** posts curtos; alvo atual **600–900 caracteres** (estudo de 16/11 em `/workspace/social/linkedin/modelo-posts.md`); parágrafos de 2–3 linhas; CTA binário fechado no fim; ≥ 1 fato técnico real (código, erro vivido, métrica).
- **Pipeline 1→3:** da mesma fonte derivar LinkedIn + thread X + roteiro curto (60–75 s).
- **Acesso:** sem conector de publicação; navegador só se necessário (um perfil de navegador por conta; conferir a conta ativa antes de agir).
- **Aprovação:** texto exato + horário aprovados neste chat; rotina de disparo único pode publicar depois do `preflight.py` GO; se login cair, mídia for recusada ou o texto mudar, **não publica e pergunta**.
- **Proibido:** nome de empregador/cliente, dado interno, promessa de renda, escassez falsa. Frente de carreira (vagas) não usa Sales Navigator pago: ele é só da frente B2B.
- **Arquivos:** `/workspace/social/linkedin/{perfil,modelo-posts,rascunhos,comentarios,ideias}`.
