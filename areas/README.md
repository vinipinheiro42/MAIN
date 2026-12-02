---
id: AREAS-README
role: "Mapa das 6 áreas + VINI. Entrada única do conhecimento por área."
updated_at: "2026-12-02"
status: "RASCUNHO em branch areas-consolidacao (Fase 1 do plano). Nada aplicado em perfil, rotina, conector ou skill."
---

# areas/ — conhecimento por área (progressive disclosure)

Regra: o bot lê o `INDEX.md` da **sua** área, escolhe 1–2 arquivos pelo `load_when` e para. Nunca lê a pasta inteira.
Este diretório **aponta** para o que já existe (`pointers/`, `skills/`, `/workspace/...`); nada foi movido nem apagado.

| Área | Bot-casca (hoje) | Absorve (quando Vini aprovar a aposentadoria) | Entrada |
|---|---|---|---|
| Carreira | BOT_CARREIRA | FORWARD DEPLOYED DATA SCIENTIST; grupo TROPA | `carreira/INDEX.md` |
| Marketing Digital | BOT_COPY | TWITTER, CONTEÚDO EM VÍDEO, TRÁFEGO PAGO, SEO LOCAL | `marketing/INDEX.md` |
| Negócios / B2B | ESTRATEGISTA | BOT_GROWTH_FUNIL, QUICK WIN, CAÇADOR DE MONETIZAÇÃO, NEGÓCIO AUTOMATIZADO | `negocios/INDEX.md` |
| Engenharia | BOT_DEV | DATA ENGINEER, ANALYTICS ENGINEER, DATA SCIENTIST, AI ENGINEER, RAG CORPORATIVO, AUTOMAÇÃO B2B | `engenharia/INDEX.md` |
| V42 Store | BOT_V42_STORE | — | `v42/INDEX.md` |
| Guardião | BOT_QA | BOT_SEC, DECISOR | `guardiao/INDEX.md` |
| Orquestrador | VINI | — | `pointers/09_time_de_bots_protocolo.md` |

Comum a todos: `_comum/REGRAS-DO-VINI.md`, `_comum/FORMATO-HANDOFF.md`, `_comum/ROTINAS.md`.

## Equivalência de nomes (docs antigos usam o nome velho)
LINKEDIN = BOT_COPY · FDE / FORWARD DEPLOYED ENGINEER = BOT_CARREIRA · DEV DE BOTS = BOT_DEV · REVISOR = BOT_QA · MONETIZAÇÃO = BOT_GROWTH_FUNIL · VINI = BOT_MAIN (repo).

## Fontes usadas para montar as áreas
Perfis atuais (backup): `/workspace/consolidacao-bots/perfis-atuais-2026-12-02/` · Rotinas (M3, 02/12): `/workspace/consolidacao-bots/m3-respostas.md` · Handoffs de 10–13/11: `/workspace/handoff/*` · Plano: `/workspace/consolidacao-bots/plano.md`.

## Segurança do conteúdo
Nenhum secret, senha, CPF, chave de API ou termo da lista proibida foi copiado para cá. Nomes de empregadores/clientes reais **não** aparecem: a lista literal fica só em `state/forbidden_terms.local.txt` (gitignored).
