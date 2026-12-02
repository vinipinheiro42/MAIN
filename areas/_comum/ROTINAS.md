---
id: AREAS-COMUM-ROTINAS
role: "Política de rotinas + inventário confirmado em 02/12/2026 (M3)"
updated_at: "2026-12-02"
source: "pointers/08_grokbot_uso_economia.md §3, /workspace/consolidacao-bots/m3-respostas.md"
load_when: ["rotina", "gatilho", "agenda", "seen", "uso", "pausar"]
---

# Política de rotinas

1. **Gatilho estreito > agenda.** Evento com filtro estreito antes de relógio.
2. **Agenda larga por padrão** (diário ou dias úteis, máx. 3 execuções/dia). "A cada hora" exige justificativa escrita em `state/routines.json`.
3. **Silêncio por padrão:** só fala se há novidade ou ação. "Nada novo" não vira mensagem.
4. **Arquivo `seen`** por rotina (`scripts/seen.py`, `state/seen/`, poda de 30 dias) e **condição de parada** escrita.
5. **Saída que ninguém lê → pausar** (rotina pausada custa zero).
6. Botão "Test" faz trabalho real: testar com 1 item.
7. Rotina nova ou movida entra em `state/routines.json` com dono, fonte, cadência, seen e parada.
8. Rotina que publica: texto exato e horário aprovados **no chat do bot dono do canal** + `preflight.py` GO; texto mudou = novo sim. Mover a rotina de bot **invalida** a aprovação.
9. Uma rotina não deve carregar um chat longo: preferir chat novo para a rotina ou rotina que só lê arquivo.
10. Rotinas ficam na área dona. Não criar bot "ROTINAS" (decisão do plano). O VINI roda `scripts/usage_audit.py` no dia do reset.

# Inventário M3 (02/12/2026; 23 bots perguntados; TROPA é grupo)

| Bot (área-alvo) | Rotina | Estado | Observação |
|---|---|---|---|
| BOT_COPY (Marketing) | Respostas B2B LinkedIn | **ativa**, dias úteis 9h, encerra após 22/12, em uso | mover = ✋ Vini |
| BOT_COPY (Marketing) | Métricas semanais Sales Navigator | **ativa**, seg 9h; recomendação final em 22/12 e se apaga | rodou 30/11 sem abrir a caixa (falta de uso); rever cadência |
| BOT_V42_STORE (V42) | Checagem semanal do Gate 1 | **ativa**, seg ~9h, silenciosa; se exclui quando o Gate 1 fechar | manter onde está |
| VINI | Lembrete cancelar Sales Navigator | **ativa**, única em 22/12 9h (trial acaba 24/12; cobrança mensal depois) | vale; não mexer |
| VINI | Pipeline de projetos e busca de vagas | pausada, dias úteis 9h, nunca rodou | decisão do Vini |
| TWITTER (Marketing) | Aprendizados B2B (úteis 18h) | pausada, nunca rodou | virar playbook |
| TWITTER (Marketing) | Brief e listas de engajamento (8h/12h/18h) | pausada, última 18/11, hoje sob demanda | virar playbook `engajamento-diario` |
| TWITTER (Marketing) | Relatório semanal (seg 9h) | pausada, última 23/11 | virar playbook |
| TWITTER (Marketing) | Divulgação artigo EN e PT (únicas, 24/11) | pausadas, obsoletas | candidatas a apagar (✋) |
| ESTRATEGISTA (Negócios) | Escolha do produto B2B 24/11 | pausada, única, já usada, obsoleta | candidata a apagar (✋) |
| 17 demais | — | 0 rotinas | SEO LOCAL aguarda 1º cliente/cidade; BOT_DEV aguarda PASS do QA no commit fdbd3e0; RAG aguarda chave Gemini |

Pendência herdada (VINI, 30/11): relatório do modo sombra do DECISOR, disparo único; não consta no M3 (estado não verificado).
