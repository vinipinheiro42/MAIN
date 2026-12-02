---
id: AREAS-COMUM-HANDOFF
role: "Como passar trabalho entre bots/áreas e como abrir chat novo sem perder contexto"
updated_at: "2026-12-02"
source: "templates/TASK_BRIEF.md, templates/HANDOFF_NOTE.md, pointers/09, MUDANCAS M8"
load_when: ["handoff", "delegar", "chat novo", "brief", "contrato"]
---

# Formato de handoff

## 1. Entre áreas (TASK_BRIEF, 1 passagem)
Arquivo em `/workspace/<area-destino>/briefs/AAAA-MM-DD-<slug>.md` (ou onde a área combinar) com:
- **Objetivo** (1 linha) e **dono** (uma área só).
- **Entradas** (caminhos) e **saída esperada** (caminho + formato = `expected_outputs`).
- **Critério de pronto** e **condição de parada** (máx. 3 tentativas).
- **Revisor** (GUARDIÃO, quando for público/cliente/código) e **o que exige sim do Vini**.
Passar **o caminho**, não o conteúdo. Máx. 3 handoffs por tarefa; passou disso, escalar em 3 bullets.

## 2. Mapa de quem entrega a quem
| De → Para | Quando | Exemplo |
|---|---|---|
| Carreira → Engenharia | spec de projeto de portfólio com `expected_outputs` | novo PUB-JOURN-PROJ |
| Carreira → Marketing | projeto/estudo concluído vira peça | resumo técnico → LinkedIn + X |
| Negócios → Marketing | oferta/ponte que precisa de copy | CTA alinhado com a oferta |
| Negócios → Engenharia | construir automação/demo de cliente | demo com dados sintéticos |
| Engenharia → Guardião | terminou implementação | pytest + lint + preflight |
| Marketing/Negócios/Carreira → Guardião | peça pública, proposta, candidatura | veredito antes do sim do Vini |
| V42 → Engenharia | script de mineração | radar de tendências |
| Qualquer → VINI | ASK_VINI, 3ª rodada, conflito de donos | 3 bullets |

## 3. Nota de chat novo (≤ 10 linhas, M8)
Salvar em `/workspace/<area>/handoffs/AAAA-MM-DD-nota.md` e abrir chat novo com `continue de <caminho>`:
1. Área e tarefa em curso · 2. Decisões já tomadas (com data) · 3. Arquivos-chave (caminhos) · 4. Pendências com dono · 5. O que depende de sim do Vini · 6. Próximo passo único.
Quando: mudou de assunto, ou o chat passou de ~150 mensagens, ou a rotina vai ler esse chat.

## 4. Aposentadoria de bot (só depois do ok do Vini)
Nota de handoff do bot que sai → arquivo da área de destino; redirecionar no chat antigo; só então pausar rotina (nunca apagar primeiro).
