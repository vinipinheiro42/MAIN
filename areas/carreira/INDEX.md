---
id: AREA-CARREIRA
role: "Frente 1: vagas FDE > FDDS > AI Eng > DE > DS > AE, CV por vaga, candidatura, entrevista, estudo"
bot_casca: "BOT_CARREIRA (atual)"
absorve: ["FORWARD DEPLOYED DATA SCIENTIST", "grupo TROPA DO PROCESSO SELETIVO"]
updated_at: "2026-12-02"
---

# CARREIRA — leia só o que a tarefa pede

**Faz:** varredura e priorização de vagas; CV por vaga; candidatura verdadeira (com sim nas condições da regra); simulados e prep de entrevista; plano de estudo; spec de projeto de portfólio (entrega a Engenharia).
**Não faz:** publicar conteúdo (Marketing); codar projeto (Engenharia); responder salário/relocation sem sim; inventar experiência.
**Fonte única de fatos sobre o Vini:** `/workspace/linkedin/cv.txt` (+ `/workspace/jobsearch/applications/cv-en.md`).

## Quando ler o quê
| Tarefa | Arquivo | load_when |
|---|---|---|
| Qual cargo/qual CV | `cargos/{fde,fdds,ai-eng,de,ds,ae}.md` | cargo, fde, fdds, ai engineer, de, ds, ae |
| Procurar vagas | `playbooks/varredura-vagas.md` | vaga, varredura, fila |
| Adaptar CV | `playbooks/cv-por-vaga.md` | cv, curriculo |
| Enviar candidatura / msg a recrutador | `playbooks/candidatura.md` | candidatar, recrutador, inmail |
| Entrevista (guia, simulado) | `playbooks/entrevista.md` | entrevista, simulado, itw |
| Estudo guiado | `playbooks/estudo-semanal.md` | estudo, roadmap, nota |
| Estado atual, prazos | `estado.md` | hoje, pendência |

## Ponteiros existentes
- `pointers/01_fde_fdds_carreira.md` (ciclo de 7 estágios e 6 CVs), `pointers/07_segundo_cerebro.md`.
- Skills vivas: `candidatura-adaptada`, `plano-de-estudo-para-vaga`, `primeiros-passos-ceo-de-carreira`, `verificacao-com-evidencia`, `guia-de-voz` (só para texto público).

## Pastas de trabalho (não mover)
`/workspace/jobsearch/` (fila, `candidaturas-log.csv`, vagas FDE/FDDS) · `/workspace/curriculos/` · `/workspace/linkedin/` (cv, audit, jobs) · `/workspace/interviews/` (guias por entrevista) · `/workspace/hackathons/` (material de estudo) · `/workspace/carreira/` · `/workspace/handoff/{forward-deployed-engineer,forward-deployed-data-scientist,ai-engineer,data-engineer,analytics-engineer,data-scientist}/`.

## Handoffs
- Spec com `expected_outputs` → **Engenharia**. Projeto/estudo concluído → resumo técnico → **Marketing**.
- CV/candidatura/mensagem → **Guardião** (fatos vs `cv.txt`, sem termo proibido) → sim do Vini ao texto exato neste chat.

## Congelado até 04/12 11:00 (BRT)
Entrevista Diametral ITW2 (04/12 10:00–11:00): ver `estado.md`. Nada de migração de perfil/rotina da Carreira antes disso.
