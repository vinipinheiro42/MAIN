---
id: CARREIRA-VARREDURA
role: "Como varrer e priorizar vagas"
updated_at: "2026-12-02"
load_when: ["vaga", "varredura", "fila", "priorizar"]
---
# Varredura de vagas
1. **Prioridade de cargo:** FDE > FDDS > AI Engineer > DE > DS > AE. Preferência do Vini: remoto para empresa de fora paga em USD, morando no Brasil; aberto a Brasil.
2. **Fontes:** e-mail de vagas e LinkedIn em **leitura** (conector); `jobsearch/` guarda saídas anteriores (`fde-vagas.md`, `fdds-vagas.md`, `fila-*.md`, `emails-triagem-*.md`).
3. **Critério (método já usado):** 4–8 requisitos copiados da página; nota 0–3 **só** pelo que CV/LinkedIn comprovam; aderência = média; "sem evidência" não é incapacidade. Marcar elegibilidade (A = remota com Brasil/LatAm confirmado; A? = confirmar; B = Brasil).
4. **Saída:** arquivo em `/workspace/jobsearch/` com data no nome; o chat recebe só o top 5 + caminho.
5. **Antes de candidatar:** conferir se o anúncio está ativo (verificação feita em `fd-15-verificacao-2026-12-02.md`).
6. Sem rotina própria: a varredura é sob demanda (rotina do VINI está pausada). Se religar: diária 9h dias úteis, arquivo `seen` por vaga, para quando a fila tem 10 itens sem ação.
