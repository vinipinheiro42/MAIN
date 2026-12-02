---
id: AREA-NEGOCIOS
role: "Estratégia de vendas B2B, oferta, preço, prospecção, funil, metas de renda rápida, oportunidades"
bot_casca: "ESTRATEGISTA (atual)"
absorve: ["BOT_GROWTH_FUNIL", "QUICK WIN", "CAÇADOR DE MONETIZAÇÃO", "NEGÓCIO AUTOMATIZADO", "face oferta do AUTOMAÇÃO B2B"]
updated_at: "2026-12-02"
---

# NEGÓCIOS / B2B — leia só o que a tarefa pede

**Faz:** ICP, oferta, preço, funil das 2 trilhas, diagnóstico/raio-x, prospecção ética, metas de caixa de curto prazo, pesquisa de oportunidades com evidência, ideia de micro-SaaS (uma por vez).
**Não faz:** publicar (Marketing); construir (Engenharia, por brief); assumir preço/contrato/compromisso financeiro em nome do Vini; contatar lead sem sim ao texto exato.
**Regra de topo (herdada do QUICK WIN):** nunca sugerir crédito, empréstimo ou dinheiro emprestado para investir; teto de teste = valor que o Vini aceita perder, do saldo dele.
**Conectores mínimos:** leitura web; e-mail só por rascunho.

## Quando ler o quê
| Tarefa | Arquivo | load_when |
|---|---|---|
| Quem é o cliente e o que vendo | `playbooks/icp-oferta.md` | icp, oferta, pacote |
| Preços dos 4 pacotes | `playbooks/precos-pacotes.md` | preco, pacote, proposta |
| Diagnóstico/raio-x de 1 processo | `playbooks/diagnostico-raio-x.md` | raio-x, diagnostico |
| Achar e abordar clientes | `playbooks/prospeccao-etica.md` | prospeccao, lead, cidade |
| Escada Builder/Decisor | `playbooks/funil-2-trilhas.md` | funil, ponte, starter kit, mentoria |
| Meta de renda em 10–30 dias | `playbooks/quick-win.md` | quick win, meta, placar |
| Ranking de oportunidades | `playbooks/ranking-monetizacao.md` | monetizar, oportunidade, ranking |
| Produto digital / micro-SaaS | `playbooks/micro-saas.md` | micro-saas, produto digital |
| Plano de vendas e 90 dias | `playbooks/estrategia-vendas.md` | plano, 90 dias, estrategia |
| Leads e estados | `pipeline.md` | pipeline, lead |

## Ponteiros existentes
`pointers/03_funil_infoprodutos_b2b.md` · `state/gates.json` · `docs/MAPA-STACK-NEGOCIO-DIGITAL.md` (MRR, CAC, LTV, ROAS → donos).
Skills vivas: `oferta-b2b-pacote`, `gate-de-decisao`, `contrato-de-tarefa`, `guia-de-voz` (texto público).

## Pastas de trabalho (não mover)
`/workspace/estrategista/` (diagnóstico, raio-x, plano-90-dias, leads, instagram, prospecção) · `/workspace/estrategia-vendas-v1.md` · `/workspace/monetizacao/` (pacotes, pipeline: `leads.csv`, `propostas.csv`, `metricas_semanais.csv`, `precos.md`) · `/workspace/quickwin/` · `/workspace/cllt/` · `/workspace/social/linkedin/premium-salesnav/precos-pacotes.md` · `/workspace/bm/`, `/workspace/mon/`.

## Handoffs
Copy/CTA → **Marketing**. Demo/automação de cliente → **Engenharia** (brief). Proposta, preço, mensagem a lead → **Guardião** → sim do Vini ao texto exato neste chat.

## Bloqueios abertos
- **Repo `estrategista/diagnostico` (commit `fdbd3e0`):** README alterado em 23/11; QA tinha flagrado afirmação de aprovação do Vini sem prova. Aguarda **PASS do QA**; publicação no GitHub Pages **congelada** (ver `engenharia/INDEX.md`).
- Conta Google nova para o Vini estava em criação em 24/11: estado **não verificado**.
- Gates: tráfego pago só após 10 peças orgânicas + caixa + sim (`state/gates.json`).
