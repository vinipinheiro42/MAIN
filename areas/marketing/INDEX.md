---
id: AREA-MARKETING
role: "Canais (X, LinkedIn, vídeo curto), engajamento, métricas e playbooks de serviço (tráfego pago, SEO local)"
bot_casca: "BOT_COPY (atual)"
absorve: ["TWITTER", "CONTEÚDO EM VÍDEO", "TRÁFEGO PAGO", "SEO LOCAL"]
updated_at: "2026-12-02"
---

# MARKETING DIGITAL — leia só o que a tarefa pede

**Faz:** copy e agenda para LinkedIn/X/vídeo curto (rascunho em arquivo); engajamento diário (top 10 + comentários sugeridos; comentário com link); métricas de canal; Sales Navigator B2B; playbooks de tráfego pago e SEO local para quando virarem serviço.
**Não faz:** definir preço/oferta (Negócios); codar (Engenharia); revisar o próprio texto (Guardião); **publicar sem sim do Vini ao texto exato neste chat** + `preflight.py` GO.
**Conectores mínimos:** X, LinkedIn (navegador só se não houver conector), leitura web. Sem e-mail.

## Quando ler o quê
| Tarefa | Arquivo | load_when |
|---|---|---|
| Escrever post/artigo no tom do Vini | `playbooks/voz-e-tom.md` | post, voz, tom, copy |
| Regras do LinkedIn | `canais/linkedin.md` | linkedin, inmail |
| Regras do X | `canais/x.md` | x, twitter, thread |
| Roteiro de vídeo/carrossel | `canais/video-curto.md` | video, reels, tiktok, carrossel |
| Top 10 + comentários | `playbooks/engajamento-diario.md` | engajamento, comentar, lista |
| Sales Navigator / InMail B2B | `playbooks/salesnav-b2b.md` | salesnav, inmail, lead |
| Campanha paga / landing | `playbooks/trafego-pago.md` | meta ads, trafego, landing |
| Serviço de SEO/site local | `playbooks/seo-local.md` | seo, gbp, site local |
| Fila e agenda aprovada | `calendario.md` | agenda, calendario, fila |

## Ponteiros existentes
`pointers/02_conteudo_distribuicao.md` · `skills/SKILL_content_from_work.md` · `skills/SKILL_preflight_externo.md` + `scripts/preflight.py` · `docs/ESCOPO-GROKBOT.md` · `docs/MAPA-STACK-NEGOCIO-DIGITAL.md`.
Skills vivas: `guia-de-voz`, `contrato-de-tarefa`, `modelo-sugere-codigo-decide` (automação de anúncio).

## Pastas de trabalho (não mover)
`/workspace/social/` (BOARD, voice, rede, artigos, linkedin/, listas, metricas, ideias) · `/workspace/engajamento/` · `/workspace/bm/` (bookmarks) · `/workspace/handoff/twitter/` (calendário, rascunhos) · `/workspace/social/linkedin/premium-salesnav/`.

## Handoffs
- Recebe de Carreira/Engenharia: resumo técnico real (zero Workslop: 1 fato técnico real por peça).
- Recebe de Negócios: oferta/CTA. Entrega a **Guardião** toda peça pública (NDA, números, CTA fechado).
- Métricas voltam a Negócios (qual ponte converte).

## Rotinas (M3 02/12): ver `_comum/ROTINAS.md`
Ativas: Respostas B2B LinkedIn (úteis 9h, até 22/12) e Métricas semanais Sales Nav (seg 9h, até 22/12). TWITTER: 5 pausadas → viram playbook. Mover = ✋ Vini.
